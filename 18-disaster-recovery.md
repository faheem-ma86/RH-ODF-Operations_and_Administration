# Section 18 — Disaster Recovery Design & Procedures

## Overview

Disaster recovery for ODF spans three architectures with very different RPO/RTO/cost profiles: **Metro-DR** (synchronous stretch cluster, 0 RPO), **Regional-DR** (asynchronous RBD mirroring, non-zero RPO), and **Backup-based DR** (OADP/Velero, larger RPO/RTO but simplest and lowest cost). This runbook covers the design trade-offs, architecture requirements, exact OADP manifests, pre-DR validation, the Regional-DR failover/failback flow, and the always-required etcd backup.

This is a `platform: none` UPI bare-metal cluster with an external F5 L4 LB. Note that Metro/Regional-DR require **RHACM** (multi-cluster) and additional ODF DR components — they are multi-cluster designs. For a single cluster, **OADP backup-based DR is the realistic, immediately-actionable option**; Metro/Regional-DR are documented here for design completeness and future multi-cluster build-out.

## Prerequisites

- `cluster-admin` `oc` on each participating cluster.
- For Metro/Regional-DR: a **hub** cluster running RHACM, ODF MultiCluster Orchestrator, and (Metro) Submariner.
- For OADP: an S3-compatible object store for backups. On this cluster, NooBaa/MCG can provide an in-cluster bucket, **but for true DR the BackupStorageLocation must be OFF-cluster** (a remote S3/RGW) — backups stored on the cluster you're protecting are not DR.
- Ceph toolbox access.

---

## 1. DR Options Comparison

| Option | Replication | RPO | RTO | Cost | Complexity | Min clusters |
|--------|-------------|-----|-----|------|------------|--------------|
| **Metro-DR** | Synchronous (stretch) | **0** | Minutes (automatic-ish) | High (3 sites, <2ms link) | High | 2 data + 1 arbiter |
| **Regional-DR** | Async (RBD mirror) | Minutes (= schedule) | Minutes–tens of min | Medium-High | High | 2 (+ RHACM hub) |
| **Backup-based (OADP)** | Async (scheduled backup) | Hours (= backup interval) | Hours (restore time) | Low | Low-Medium | 1+ |

**Decision guidance:** zero-data-loss + low-latency dual site → Metro-DR. Geographically separate sites, some data loss tolerable → Regional-DR. Single cluster or simplest/cheapest, larger RPO acceptable → OADP.

---

## 2. Metro-DR Architecture

Synchronous **stretch cluster**: a single ODF/Ceph cluster spanning two data sites with replicas placed in both, plus an arbiter for quorum.

**Requirements:**
- **< 2 ms** round-trip latency between the two data sites (synchronous writes block on both — latency directly hits write performance).
- **3 sites:** 2 data sites (each holds a full replica set) + **1 arbiter** site (tiebreaker MON only, no OSD data).
- **ODF 4.12+** for the stretch-cluster topology.
- Stretch **CRUSH topology**: failure domain = `zone`/`datacenter`; replica-4 across the two zones (2 copies per data site) so a full site loss still leaves 2 copies.

**Arbiter role:** runs a single MON to maintain Ceph MON quorum when one data site is lost. It holds no OSDs and serves no client data — purely the quorum tiebreaker that prevents split-brain.

**Key components:** ODF (stretch mode), OCP, **RHACM** (workload placement/failover across the two OCP clusters), **Submariner** (cross-cluster pod/service networking).

**Network requirements:** the <2ms low-latency L2/L3 link between data sites; arbiter reachable from both; Submariner gateway connectivity. On `platform: none` the F5 fronts only api/apps — cross-site Ceph/MON and Submariner traffic is east-west and must be permitted by the inter-site network, not the F5.

---

## 3. Regional-DR Architecture

Two independent ODF clusters with **asynchronous RBD mirroring** between their block pools; an RHACM hub orchestrates failover.

**Requirements:**
- **Any latency** (async — sites can be geographically distant).
- **RBD mirroring** enabled on the protected pool(s); a mirroring **schedule** sets the RPO (e.g. 5m schedule ≈ 5m RPO).
- **ODF MultiCluster Orchestrator** operator on the RHACM hub.
- **RHACM** managing both clusters as managed clusters.
- DR CRs: **DRPolicy** (defines the cluster pair + replication interval) and **DRPlacementControl** (binds a workload's placement to the DRPolicy).

**RPO configuration** = the RBD mirror snapshot schedule, e.g. `5m`. Smaller interval → smaller RPO → more replication traffic.

```bash
# On the hub, the DRPolicy carries the schedulingInterval (RPO):
oc get drpolicy <name> -o jsonpath='{.spec.schedulingInterval}{"\n"}'
```

---

## 4. Backup-based DR with OADP (Velero)

The actionable option for this single cluster. OADP packages Velero + restic/Kopya + CSI snapshot support.

### 4a. Install the OADP operator
```yaml
# oadp-subscription.yaml
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: redhat-oadp-operator
  namespace: openshift-adp
spec:
  channel: stable
  name: redhat-oadp-operator
  source: redhat-operators
  sourceNamespace: openshift-marketplace
  installPlanApproval: Automatic
```
```bash
oc create namespace openshift-adp
oc apply -f oadp-subscription.yaml
oc get csv -n openshift-adp        # wait for Succeeded
```

### 4b. DataProtectionApplication (BackupStorageLocation + VolumeSnapshotLocation)
```yaml
# dpa.yaml — credentials secret 'cloud-credentials' must exist in openshift-adp
apiVersion: oadp.openshift.io/v1alpha1
kind: DataProtectionApplication
metadata:
  name: dpa-odf
  namespace: openshift-adp
spec:
  configuration:
    velero:
      defaultPlugins:
        - openshift
        - aws          # S3-compatible API plugin (works with RGW/NooBaa/remote S3)
        - csi
    nodeAgent:
      enable: true
      uploaderType: kopia
  backupLocations:
    - velero:
        provider: aws
        default: true
        objectStorage:
          bucket: odf-dr-backups
          prefix: cluster1
        config:
          region: us-east-1
          s3Url: https://<REMOTE-S3-OR-RGW-ENDPOINT>   # OFF-cluster for real DR
          s3ForcePathStyle: "true"
          insecureSkipTLSVerify: "false"
        credential:
          name: cloud-credentials
          key: cloud
  snapshotLocations:
    - velero:
        provider: aws
        config:
          region: us-east-1
```
```bash
# Create the S3 credential secret first:
oc create secret generic cloud-credentials -n openshift-adp \
  --from-file=cloud=<path-to-aws-credentials-file>
oc apply -f dpa.yaml
oc get backupstoragelocation -n openshift-adp     # PHASE=Available
```

### 4c. Backup CR
```yaml
# backup.yaml
apiVersion: velero.io/v1
kind: Backup
metadata:
  name: app-backup-2026-06-20
  namespace: openshift-adp
spec:
  includedNamespaces:
    - my-app
  snapshotVolumes: true
  defaultVolumesToFsBackup: false   # true to force file-level (restic/kopia) for all volumes
  storageLocation: dpa-odf-1
  ttl: 720h0m0s
```
```bash
oc apply -f backup.yaml
oc get backup app-backup-2026-06-20 -n openshift-adp -o jsonpath='{.status.phase}{"\n"}'
velero backup describe app-backup-2026-06-20 -n openshift-adp   # if velero CLI installed
```

### 4d. Restore CR
```yaml
# restore.yaml
apiVersion: velero.io/v1
kind: Restore
metadata:
  name: app-restore-2026-06-20
  namespace: openshift-adp
spec:
  backupName: app-backup-2026-06-20
  restorePVs: true
```
```bash
oc apply -f restore.yaml
oc get restore app-restore-2026-06-20 -n openshift-adp -o jsonpath='{.status.phase}{"\n"}'
```

### 4e. Schedule CR (automated backups)
```yaml
# schedule.yaml — daily at 01:00
apiVersion: velero.io/v1
kind: Schedule
metadata:
  name: daily-app-backup
  namespace: openshift-adp
spec:
  schedule: "0 1 * * *"
  template:
    includedNamespaces:
      - my-app
    snapshotVolumes: true
    storageLocation: dpa-odf-1
    ttl: 720h0m0s
```
```bash
oc apply -f schedule.yaml
oc get schedule -n openshift-adp
```

---

## 5. Pre-DR Validation Checks

```bash
# Regional-DR — RBD mirroring health (toolbox):
rbd mirror pool status ocs-storagecluster-cephblockpool --verbose
ceph status | grep -iA2 mirror

# DR CRs on the RHACM hub:
oc get drpolicy
oc get drplacementcontrol -A
oc get drcluster

# OADP / backup health:
oc get backupstoragelocation -n openshift-adp     # Available
oc get backup -n openshift-adp                     # recent Completed
oc get schedule -n openshift-adp                   # Enabled, lastBackup recent
```

| Signal | Healthy | Warning | Critical |
|--------|---------|---------|----------|
| `rbd mirror pool status` | `health: OK`, images `up+replaying` | `up+syncing` lagging | `error` / `down` |
| Mirror RPO (last sync) | ≤ schedulingInterval | slightly over | far over interval |
| DRPolicy / DRPlacementControl | `Validated`/`Deployed` | `Progressing` | `Error` |
| BackupStorageLocation | `Available` | — | `Unavailable` |
| Last Backup | `Completed` recently | `PartiallyFailed` | `Failed` / stale |

---

## 6. Failover Procedure (Regional-DR)

⚠️ **DISRUPTIVE** / 🕐 **MAINTENANCE-WINDOW or true-DR event only.** Failover promotes the secondary and stops the primary's claim — do not run as a drill against production placement without intent.

```bash
# 1. Initiate failover by setting the DRPlacementControl action to Failover
#    and the target to the secondary DRCluster:
oc -n <app-ns> patch drplacementcontrol <dpc-name> --type merge -p '{
  "spec": { "action": "Failover", "failoverCluster": "<secondary-cluster-name>" }
}'

# 2. Monitor failover progress:
oc -n <app-ns> get drplacementcontrol <dpc-name> -o jsonpath='{.status.phase}{"\n"}'
#    Phases progress: FailingOver -> FailedOver
oc get managedcluster                       # secondary should host the workload

# 3. Validate workloads on the secondary:
#    (run against the secondary cluster's kubeconfig)
oc get pods -n <app-ns> --context <secondary-ctx>
oc get pvc -n <app-ns> --context <secondary-ctx>     # Bound from mirrored images
```

### Failback (after primary recovers)
```bash
# Once the primary is healthy and re-synced (mirroring re-established in reverse):
oc -n <app-ns> patch drplacementcontrol <dpc-name> --type merge -p '{
  "spec": { "action": "Relocate", "preferredCluster": "<primary-cluster-name>" }
}'
oc -n <app-ns> get drplacementcontrol <dpc-name> -o jsonpath='{.status.phase}{"\n"}'
# Validate mirroring is healthy again before declaring failback complete:
rbd mirror pool status ocs-storagecluster-cephblockpool
```

---

## 7. etcd Backup (always required pre-major-operations)

🔴 etcd backup protects **control-plane state**, not Ceph data. It is mandatory before any major operation and is your last resort for control-plane catastrophe.

```bash
# On a healthy master node:
oc get nodes -l node-role.kubernetes.io/master=
oc debug node/<master-node>
chroot /host
/usr/local/bin/cluster-backup.sh /home/core/etcd-backup
```
**Where it's stored / what it produces:**
- `/home/core/etcd-backup/snapshot_<timestamp>.db` — etcd snapshot
- `/home/core/etcd-backup/static_kuberesources_<timestamp>.tar.gz` — static pod manifests

**Verification:**
```bash
exit; exit
oc debug node/<master> -- ls -lh /host/home/core/etcd-backup
# snapshot .db must be non-zero. Copy OFF-cluster to external storage immediately.
```

**Restore (reference only — do not improvise):**
Restoring etcd is a disruptive, all-master procedure that reverts the entire control plane to the snapshot point. Follow the official runbook exactly:
- https://docs.openshift.com/container-platform/latest/backup_and_restore/control_plane_backup_and_restore/disaster_recovery/scenario-2-restoring-cluster-state.html

🔴 **DESTRUCTIVE** — etcd restore rolls back ALL cluster state to the snapshot; any objects created after the snapshot are lost, and the cluster is offline during restore. Engage Red Hat Support before executing in production.

---

## Rollup Checklist

- [ ] DR option chosen and matches RPO/RTO requirement (Metro / Regional / OADP)
- [ ] For OADP: BackupStorageLocation points OFF-cluster and is `Available`
- [ ] OADP DPA deployed; nodeAgent enabled; CSI plugin present
- [ ] Backup CR completes; Restore CR validated in a test namespace
- [ ] Schedule CR enabled with appropriate `ttl` and cron
- [ ] Regional-DR: `rbd mirror pool status` healthy; RPO within schedulingInterval
- [ ] DRPolicy / DRPlacementControl `Validated`/`Deployed` (multi-cluster)
- [ ] Failover/failback procedure rehearsed in a non-prod placement
- [ ] etcd backup taken, verified non-zero, copied off-cluster before any major op
- [ ] etcd restore runbook bookmarked; Support engagement path known
