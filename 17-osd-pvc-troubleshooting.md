# Section 17 — OSD & PVC Troubleshooting Playbook

## Overview

Six self-contained scenarios for the most common ODF block/file storage incidents on an internal-mode cluster (replica-3, RGW + NooBaa, 3 dedicated infra/storage nodes). Each scenario follows **Hypothesis → Commands → Analysis → Remediation → Validation**. The discipline throughout: **diagnose the Ceph layer before touching the OCP layer**, and **never force-delete a Ceph object until every safety check passes** — orphaning an in-use RBD image or yanking a finalizer on a still-mounted volume causes silent data loss.

## Prerequisites

- Ceph toolbox access (Section 15 prerequisites).
- `cluster-admin` `oc`.
- Know your StorageClasses and pool names:
  ```bash
  oc get sc
  # typical: ocs-storagecluster-ceph-rbd (block/RWO),
  #          ocs-storagecluster-cephfs (file/RWX),
  #          openshift-storage.noobaa.io (object/OBC)
  ceph osd pool ls
  ```

---

## SCENARIO 1: OSD Down / CrashLoopBackOff

**Hypothesis:** One OSD daemon is down — disk failure, node issue, or a transient crash. Replica-3 means one OSD down is survivable, but redundancy is reduced; a second loss in the same PG set risks data.

### Commands
```bash
# Ceph view:
ceph status
ceph osd tree                 # which OSD is 'down'/'out'
ceph health detail            # OSD_DOWN details, affected PGs
ceph osd df                   # is the OSD near-full (a cause of flapping)?

# OCP view — map OSD to pod and node:
oc get pods -n openshift-storage -l app=rook-ceph-osd -o wide | grep -i -E 'CrashLoop|Error|0/'
oc describe pod <rook-ceph-osd-N-...> -n openshift-storage
oc logs <rook-ceph-osd-N-...> -n openshift-storage --previous

# Node / disk health for the OSD's node:
oc debug node/<node> -- chroot /host dmesg -T | grep -i -E 'error|sd[a-z]|nvme|i/o'
oc debug node/<node> -- chroot /host smartctl -H /dev/<device>   # if smartctl present
```

### Analysis — decision tree
| Signal | Diagnosis | Path |
|--------|-----------|------|
| Pod log shows OOMKill / transient assert, disk healthy | Transient | Safe restart |
| `dmesg` shows I/O errors, SMART failed, device gone | Permanent disk failure | OSD replacement |
| OSD near-full and flapping | Capacity/full-ratio | Free space / expand (Section 16) |
| Node NotReady | Node-level, not disk | Fix node first; OSD recovers |

### Remediation

**Transient — safe OSD restart:**
```bash
# Restarting the pod re-runs the OSD; Rook respects PG availability.
oc delete pod <rook-ceph-osd-N-...> -n openshift-storage
# Watch it come back 'up'/'in':
watch -n5 'ceph osd tree | grep -A1 osd.N; oc get pod -n openshift-storage | grep osd-N'
```

**Permanent — OSD replacement (disk dead):**
🔴 **DESTRUCTIVE to that OSD's data shard** (other replicas keep data safe). Follow ODF's supported flow:
```bash
# 1. Identify failed OSD id, e.g. osd.3
FAILED_OSD_ID=3

# 2. Scale down the OSD deployment and mark out:
oc scale deployment rook-ceph-osd-${FAILED_OSD_ID} -n openshift-storage --replicas=0
ceph osd out osd.${FAILED_OSD_ID}

# 3. Run the ODF OSD-removal job (purges the OSD from the CRUSH map safely):
oc process -n openshift-storage ocs-osd-removal \
  -p FAILED_OSD_IDS=${FAILED_OSD_ID} -p FORCE_OSD_REMOVAL=false \
  -o yaml | oc create -f -
oc logs -n openshift-storage job/ocs-osd-removal-job -f   # wait for 'completed'

# 4. Replace the physical disk in vSphere (attach new VMDK / passthrough),
#    let LSO LocalVolumeSet rediscover it; a new OSD is provisioned automatically.
oc get pods -n openshift-storage -l app=rook-ceph-osd-prepare
```

### Validation
```bash
ceph status            # HEALTH_OK after backfill completes
ceph osd tree          # all OSDs up/in, new OSD present for a replacement
ceph pg stat           # 100% active+clean
```

---

## SCENARIO 2: PVC stuck in Pending

**Hypothesis:** Provisioner can't bind — could be StorageClass, CSI provisioner, full pool, Ceph health, or topology/node-selector mismatch.

### Commands
```bash
oc describe pvc <pvc> -n <ns>                       # READ THE EVENTS FIRST
oc get sc <storageclass> -o yaml                    # provisioner, params, reclaim
# CSI provisioner logs (RBD example; use cephfs for filesystem PVCs):
oc logs -n openshift-storage -l app=csi-rbdplugin-provisioner -c csi-provisioner --tail=100
oc logs -n openshift-storage -l app=csi-cephfsplugin-provisioner -c csi-provisioner --tail=100
# Capacity / health:
ceph df                                             # pool MAX AVAIL near zero?
ceph status                                         # HEALTH_ERR / PGs not clean?
```

### Analysis
| Event / signal | Root cause |
|----------------|-----------|
| `failed to provision volume ... no such pool` / SC wrong params | StorageClass misconfig |
| Provisioner log: `connection refused` / cluster unreachable | CSI/Ceph connectivity |
| `ceph df` MAX AVAIL ~0, or HEALTH_WARN nearfull | Pool full |
| HEALTH_ERR, PGs inactive | Ceph unhealthy — blocks provisioning |
| `waiting for first consumer` | `volumeBindingMode: WaitForFirstConsumer` — needs a schedulable pod |
| Topology / node-selector unsatisfiable | Pod can't land where volume is allowed |

### Remediation (per cause)
```bash
# Wrong SC: recreate PVC with correct storageClassName (PVCs are immutable on SC).
# CSI down: restart provisioner
oc rollout restart deploy/csi-rbdplugin-provisioner -n openshift-storage
# Pool full: free space or expand (Section 16). Ceph unhealthy: fix per Scenario 1 / health detail.
# WaitForFirstConsumer: create/schedule the consuming pod; binding follows scheduling.
```

### Validation
```bash
oc get pvc <pvc> -n <ns>      # STATUS=Bound, VOLUME populated
```

---

## SCENARIO 3: PVC stuck in Terminating

**Hypothesis:** PVC deletion is blocked by a finalizer because something still references the volume, or the CSI delete is failing. **Never strip a finalizer until you've proven nothing consumes the volume.**

### Full safe cleanup workflow
```bash
# 1. Map PVC -> PV -> CSI volumeHandle -> RBD image
PVC=<pvc>; NS=<ns>
PV=$(oc get pvc $PVC -n $NS -o jsonpath='{.spec.volumeName}')
oc get pv $PV -o yaml | grep -E 'volumeHandle|imageName|pool|driver'
# volumeHandle ends in the RBD image, e.g. csi-vol-<uuid>; imageName is csi-vol-<uuid>

# 2. Prove NO active consumer:
oc describe pvc $PVC -n $NS | grep -i 'Used By'        # should be <none>
oc get pods -A -o json | jq -r --arg p "$PVC" \
  '.items[] | select(.spec.volumes[]?.persistentVolumeClaim.claimName==$p) | .metadata.namespace+"/"+.metadata.name'
oc get volumeattachment -o json | jq -r --arg pv "$PV" \
  '.items[] | select(.spec.source.persistentVolumeName==$pv) | .metadata.name'
# All three should be empty.

# 3. Check finalizers blocking deletion:
oc get pvc $PVC -n $NS -o jsonpath='{.metadata.finalizers}'

# 4. Verify the RBD image has NO snapshots/clones (toolbox):
RBD_IMAGE=csi-vol-<uuid>; POOL=ocs-storagecluster-cephblockpool
rbd status  ${POOL}/${RBD_IMAGE}      # 'Watchers: none' => not mapped/in-use
rbd snap ls ${POOL}/${RBD_IMAGE}      # must be empty
rbd children ${POOL}/${RBD_IMAGE}     # must be empty (no clones)
```

### Remediation
🔴 **DESTRUCTIVE** — only after steps 2 and 4 above are all empty:
```bash
# Safe finalizer removal (PVC first, then PV if it also hangs):
oc patch pvc $PVC -n $NS -p '{"metadata":{"finalizers":null}}' --type=merge
# If PV remains Terminating and you've confirmed reclaim is done:
oc patch pv $PV -p '{"metadata":{"finalizers":null}}' --type=merge

# RBD image cleanup ONLY if it was left orphaned (reclaimPolicy=Retain or CSI delete failed):
rbd rm ${POOL}/${RBD_IMAGE}            # irreversible
```

### Validation
```bash
oc get pvc $PVC -n $NS         # NotFound
oc get pv $PV                  # NotFound (or Available if Retain & you keep it)
rbd ls $POOL | grep $RBD_IMAGE # no output
ceph df                        # pool 'stored' decreased
```

---

## SCENARIO 4: Multi-Attach Error (RWO volume)

**Hypothesis:** An RWO RBD volume is still attached to a dead/unreachable node, so the rescheduled pod on a new node can't attach. Classic after a node hard-crash.

### Commands
```bash
oc describe pod <pod> -n <ns>         # 'Multi-Attach error for volume ...'
PV=$(oc get pvc <pvc> -n <ns> -o jsonpath='{.spec.volumeName}')
oc get volumeattachment -o wide | grep $PV     # note the attached node + VA name
oc get node <old-node>                # confirm it is NotReady / gone
```

### Analysis
| Signal | Diagnosis |
|--------|-----------|
| Old node `NotReady`/deleted, VA still points to it | Stale VolumeAttachment — safe to clear once node confirmed dead |
| Old node actually `Ready` | Do NOT delete VA — volume is legitimately mounted; investigate split scheduling |

### Remediation
⚠️ **DISRUPTIVE** — only after confirming the old node is truly offline (powered off in vSphere / fenced):
```bash
# 1. Confirm old node is gone (not just slow). Verify in vSphere it is powered off.
# 2. Ensure the pod has rescheduled (or delete the stuck pod to force reschedule):
oc delete pod <pod> -n <ns>
# 3. Delete the stale VolumeAttachment:
oc delete volumeattachment <va-name>
# If node object lingers and won't drain, and is confirmed dead:
oc delete node <old-node>
```

### Validation
```bash
oc get volumeattachment | grep $PV     # new VA to the new node, old one gone
oc get pod <pod> -n <ns>               # Running, volume mounted
rbd status <pool>/<image>              # watcher now the new node
```

---

## SCENARIO 5: PV Released / Orphaned RBD Image

**Hypothesis:** A PV is `Released` (PVC gone, `reclaimPolicy: Retain`) leaving an orphaned RBD image consuming pool space.

### Commands
```bash
# Find Released PVs:
oc get pv | awk '$5=="Released"{print}'
# Extract the RBD image from a Released PV:
oc get pv <pv> -o jsonpath='{.spec.csi.volumeAttributes.imageName}{"\n"}'
oc get pv <pv> -o jsonpath='{.spec.csi.volumeAttributes.pool}{"\n"}'
```

### Analysis — verify before deletion (toolbox)
```bash
POOL=ocs-storagecluster-cephblockpool; IMG=csi-vol-<uuid>
rbd status ${POOL}/${IMG}     # Watchers: none  => not mapped anywhere
rbd snap ls ${POOL}/${IMG}    # empty => no snapshots
rbd children ${POOL}/${IMG}   # empty => no clones depend on it
```
All three must be clean. A watcher present means it is still mapped — STOP.

### Remediation
🔴 **DESTRUCTIVE / irreversible:**
```bash
# Remove the orphaned image, then the Released PV object:
rbd rm ${POOL}/${IMG}
oc delete pv <pv>
```

### Validation
```bash
rbd ls $POOL | grep $IMG       # gone
oc get pv <pv>                 # NotFound
ceph df                        # pool 'stored' / 'used' dropped
```

---

## SCENARIO 6: CephFS Mount Failure (ReadWriteMany PVC)

**Hypothesis:** An RWX CephFS PVC won't mount — MDS unhealthy, the node's cephfs CSI plugin is broken, kernel client incompatibility, or the node can't reach the MONs.

### Commands
```bash
# MDS / filesystem health:
ceph status                          # look for 'mds:' line, must be active
ceph fs status                       # MDS active, standby present, no laggy
ceph health detail | grep -i mds

# CSI cephfs plugin pod on the AFFECTED node:
NODE=<node>
oc get pods -n openshift-storage -l app=csi-cephfsplugin -o wide | grep $NODE
oc logs -n openshift-storage <csi-cephfsplugin-pod-on-node> -c csi-cephfsplugin --tail=100

# Pod mount error:
oc describe pod <pod> -n <ns> | grep -iA3 'mount'

# Kernel / client version on node:
oc debug node/$NODE -- chroot /host uname -r
oc debug node/$NODE -- chroot /host dmesg -T | grep -i ceph

# Network to MONs from the node (MON IPs from):
ceph mon dump
oc debug node/$NODE -- chroot /host bash -c 'for m in <mon-ip-1> <mon-ip-2> <mon-ip-3>; do nc -vz -w3 $m 3300; nc -vz -w3 $m 6789; done'
```

### Analysis
| Signal | Root cause |
|--------|-----------|
| `ceph fs status` no active MDS / all laggy | MDS down — restart MDS pods |
| CSI plugin pod CrashLoop on that node | Per-node CSI failure |
| `dmesg` cephfs client errors / old kernel | Kernel client incompatibility |
| `nc` to 3300/6789 fails | Network/firewall to MONs (F5/L4 path or node firewall) |

### Remediation
```bash
# MDS unhealthy:
oc delete pod -n openshift-storage -l app=rook-ceph-mds      # rolls MDS, standby takes over
# CSI plugin broken on node:
oc delete pod <csi-cephfsplugin-pod-on-node> -n openshift-storage
# Network to MONs blocked: open MON ports 3300/6789 from node subnet
#   (platform:none — verify node host firewall + any L4 path; F5 fronts only api/apps, NOT MON traffic, which is east-west).
# Kernel incompatibility: ensure node is at the RHCOS version matching the OCP/ODF release (Section 15 MCP handling).
```

### Validation
```bash
ceph fs status                 # one active MDS + standby, no laggy
oc get pod <pod> -n <ns>       # Running, RWX volume mounted
oc exec <pod> -n <ns> -- df -h | grep ceph   # mount present and writable
```

---

## Rollup Checklist

- [ ] **S1 OSD down:** classified transient vs permanent; restarted or replaced via `ocs-osd-removal`; `ceph status` HEALTH_OK
- [ ] **S2 PVC Pending:** read events; identified SC/CSI/capacity/health/topology cause; PVC Bound
- [ ] **S3 PVC Terminating:** proved no pod/VA/finalizer/snapshot/clone before removing finalizer or RBD image
- [ ] **S4 Multi-Attach:** confirmed old node truly offline before deleting VolumeAttachment; pod Running on new node
- [ ] **S5 Released PV:** rbd status/snap/children all clean before `rbd rm`; pool space reclaimed
- [ ] **S6 CephFS mount:** checked MDS, per-node CSI plugin, kernel, MON connectivity; RWX mount restored
- [ ] No Ceph object force-deleted without all safety checks empty
- [ ] Final `ceph status` HEALTH_OK and `ceph pg stat` 100% active+clean
