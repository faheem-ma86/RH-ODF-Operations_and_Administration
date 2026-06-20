# Section 15 — ODF Upgrade Planning & Execution

## Overview

This runbook governs planning and executing Red Hat OpenShift Data Foundation (ODF) upgrades on a `platform: none` UPI bare-metal cluster (OCP 4.20/4.21, ODF internal mode, `openshift-storage` namespace, replica-3 pools on 3 dedicated infra/storage nodes, RGW + NooBaa/MCG).

ODF is a stack: the **ODF operator** drives the **Rook-Ceph operator**, which manages **Ceph** (MON/MGR/OSD/MDS/RGW) and **NooBaa (MCG)**. An ODF upgrade rolls every Ceph daemon. The cardinal rule: **never start an ODF upgrade against an unhealthy Ceph cluster.** A degraded cluster mid-rolling-restart can lose data redundancy or stall in a half-converged version state.

Two ordering rules apply:
- **OCP is upgraded before ODF**, and ODF must support the target OCP version.
- **ODF cannot skip minor versions.** You must step 4.x → 4.(x+1) → 4.(x+2).

## Prerequisites

- `cluster-admin` kubeconfig with `oc` access.
- A Ceph toolbox to run native `ceph` commands. If not deployed:
  ```bash
  oc patch OCSInitialization ocsinit -n openshift-storage --type json \
    --patch '[{ "op": "replace", "path": "/spec/enableCephTools", "value": true }]'
  # Then exec:
  TOOLS=$(oc -n openshift-storage get pod -l app=rook-ceph-tools -o name | head -n1)
  oc -n openshift-storage rsh $TOOLS
  ```
- A verified, recent **etcd backup** (mandatory gate — see step 1).
- A scheduled **maintenance window**. ODF rolling restarts are non-disruptive to data when healthy, but you want zero workload churn during the window.
- The Red Hat ODF/OCP interoperability matrix open: https://access.redhat.com/articles/4731161 and https://access.redhat.com/documentation/en-us/red_hat_openshift_data_foundation

---

## 1. Pre-Upgrade Health Gates (HARD STOP)

🔴 **REFUSE to start the upgrade if ANY row below is true.** Each is a redundancy or data-integrity risk during the rolling restart.

| Gate | Condition that BLOCKS upgrade | Command to verify |
|------|-------------------------------|-------------------|
| Ceph health | `HEALTH_ERR` present | `ceph health detail` |
| PG state | Any PG not `active+clean`; recovery/backfill active | `ceph pg stat` |
| Capacity | Cluster `RAW USED` > 75% (well below nearfull) | `ceph df` |
| Daemon versions | Mixed Ceph daemon versions (prior upgrade not converged) | `ceph versions` |
| ClusterOperators | Any CO `Degraded=True` or not `Available` | `oc get co` |
| CephCluster | StorageCluster/CephCluster not `Ready`/`HEALTH_OK` | `oc get storagecluster,cephcluster -n openshift-storage` |
| etcd backup | No fresh verified backup | see step 2 |

If a gate trips, remediate first (see Section 17 troubleshooting playbook) and re-run all gates. Do **not** proceed on "it's probably fine."

---

## 2. Exact Pre-Upgrade Commands

### 2a. Ceph health
```bash
# From the toolbox:
ceph status
ceph health detail
```
Healthy target: `health: HEALTH_OK`. A transient `HEALTH_WARN` for a *clock skew* or *noout flag* may be acceptable; a WARN for *degraded PGs*, *nearfull*, or *down OSDs* is a STOP.

### 2b. Ceph versions (must be uniform BEFORE you start)
```bash
ceph versions
```
Every section (`mon`, `mgr`, `osd`, `mds`, `rgw`, `overall`) must show a **single** version string. Mixed output = a prior upgrade never converged — fix that first.

### 2c. OSD and PG status
```bash
ceph osd stat          # e.g. "9 osds: 9 up, 9 in"
ceph pg stat           # all PGs must be active+clean
ceph osd tree          # confirm all OSDs 'up' and weighted correctly
```

### 2d. ClusterOperators all healthy
```bash
oc get co
# Quick fail-finder:
oc get co -o json | jq -r '.items[] | select(
  (.status.conditions[] | select(.type=="Available").status!="True") or
  (.status.conditions[] | select(.type=="Degraded").status=="True")
) | .metadata.name'
```
The second command should print nothing.

### 2e. StorageCluster / CephCluster Ready
```bash
oc get storagecluster -n openshift-storage
# PHASE should be "Ready"
oc get cephcluster -n openshift-storage
# HEALTH should be "HEALTH_OK", PHASE "Ready"
oc get pods -n openshift-storage | grep -v -E 'Running|Completed'
# should return only the header
```

### 2f. etcd backup procedure
🔴 **Mandatory before any cluster-level operation.** Run on one healthy master:
```bash
# Pick a master node:
oc get nodes -l node-role.kubernetes.io/master=

# Open a debug shell on it:
oc debug node/<master-node-name>
chroot /host
/usr/local/bin/cluster-backup.sh /home/core/etcd-backup
```
This produces:
- `snapshot_<timestamp>.db` (etcd snapshot)
- `static_kuberesources_<timestamp>.tar.gz` (static pod resources)

**Verify and move off-node:**
```bash
ls -lh /home/core/etcd-backup
# Confirm snapshot .db is non-zero size, then copy off-cluster
exit; exit
# From a workstation:
oc debug node/<master> -- ls -lh /host/home/core/etcd-backup
```
Store the backup on external storage (not on a cluster PV). Restore is documented only in step 8 / Section 18 — never restore casually.

---

## 3. ODF ↔ OCP Version Compatibility Matrix

**Golden rules:**
1. ODF minor version must be **≤** the OCP minor version it runs on, and explicitly listed as supported in the Red Hat interoperability matrix.
2. **You cannot skip ODF minor versions.** Step through each one.
3. Upgrade **OCP first to the target minor, then ODF** to match (or keep ODF one minor behind OCP only if the matrix says it's supported — generally keep them aligned).

| ODF version | Supported OCP version(s) | Notes |
|-------------|--------------------------|-------|
| 4.12 (EUS) | OCP 4.12 (EUS) | EUS anchor |
| 4.13 | OCP 4.13 | stepping stone |
| 4.14 (EUS) | OCP 4.14 (EUS) | EUS anchor; common EUS-to-EUS endpoint |
| 4.15 | OCP 4.15 | stepping stone |
| 4.16 (EUS) | OCP 4.16 (EUS) | EUS anchor |
| 4.17 | OCP 4.17 | stepping stone |
| 4.18 (EUS) | OCP 4.18 (EUS) | EUS anchor |
| 4.19 | OCP 4.19 | stepping stone |
| 4.20 | OCP 4.20 | current floor for this cluster |
| 4.21 | OCP 4.21 | current target |

> Always confirm the exact pairing against the live matrix at upgrade time: https://access.redhat.com/articles/4731161 — minor-version support windows shift.

### Cannot skip minors — worked path
To go ODF 4.14 → 4.18 you must traverse: **4.14 → 4.15 → 4.16 → 4.17 → 4.18**, each preceded by the matching OCP minor upgrade. There is no jump.

### EUS-to-EUS path notes
- EUS-to-EUS (e.g. 4.14 → 4.16) lets you minimize **worker reboots** at the OCP layer by pausing worker MCPs across the two-hop OCP jump (see step 6).
- **ODF still steps every minor** even during an EUS-to-EUS OCP jump: OCP 4.14→4.15→4.16, and ODF 4.14→4.15→4.16, in lockstep at each OCP minor. ODF does not get to skip the intermediate (4.15) the way worker reboots can be deferred.
- Sequence per hop: upgrade OCP minor → wait for OCP `co` all healthy and MCPs updated (or paused) → upgrade ODF minor → wait for `ceph versions` convergence → repeat.

---

## 4. ODF Channel Strategy

ODF subscribes to OLM channels named `stable-4.XX` (e.g. `stable-4.20`, `stable-4.21`).

### Check current channel
```bash
oc get subscription -n openshift-storage \
  -o custom-columns=NAME:.metadata.name,CHANNEL:.spec.channel,APPROVAL:.spec.installPlanApproval,CSV:.status.currentCSV
oc get csv -n openshift-storage | grep -i odf
```

### Switch channel (this triggers the upgrade once approved)
```bash
# Replace odf-operator subscription name if different in your cluster
oc patch subscription odf-operator -n openshift-storage --type merge \
  -p '{"spec":{"channel":"stable-4.21"}}'
```
> Best practice: set `installPlanApproval: Manual` so a channel bump *stages* an InstallPlan rather than auto-upgrading. You then approve deliberately inside the maintenance window.
```bash
oc patch subscription odf-operator -n openshift-storage --type merge \
  -p '{"spec":{"installPlanApproval":"Manual"}}'
```

---

## 5. Upgrade Execution (ODF Operator via OLM)

🕐 **MAINTENANCE WINDOW RECOMMENDED** — rolling restarts of all Ceph daemons occur here.

1. **Confirm subscription and target channel:**
   ```bash
   oc get subscription -n openshift-storage
   ```
2. **Bump the channel** to the next minor (step 4). Remember: one minor at a time.
3. **Find and approve the staged InstallPlan:**
   ```bash
   oc get installplan -n openshift-storage
   # Find the one with APPROVED=false for the new CSV, then:
   oc patch installplan <installplan-name> -n openshift-storage --type merge \
     -p '{"spec":{"approved":true}}'
   ```
4. **Watch the operator rollout:**
   ```bash
   watch -n10 'oc get csv -n openshift-storage; echo "---"; \
     oc get pods -n openshift-storage | grep -v -E "Running|Completed"'
   ```
   The ODF CSV should progress to `Succeeded`. Rook then rolls Ceph daemons one at a time (MON → MGR → OSD → MDS → RGW), respecting PG availability.
5. **Watch Ceph stay healthy during the roll:**
   ```bash
   # In toolbox:
   watch -n10 ceph status
   ```
   Expect brief `HEALTH_WARN` (e.g. a daemon restarting) that self-clears. A persistent `HEALTH_ERR` or stuck-degraded PGs means **pause and investigate** — do not force.
6. **Confirm Ceph version convergence:**
   ```bash
   ceph versions
   ```
   Wait until every daemon class reports the new single version. This is the true "ODF upgrade done" signal — not the CSV alone.

---

## 6. MachineConfigPool (MCP) Considerations

This matters at the **OCP** upgrade layer that precedes ODF, but it directly protects your storage nodes.

⚠️ **DISRUPTIVE** — any MachineConfig change triggers a rolling cordon/drain/reboot of nodes in the affected pool.

### If storage/ODF nodes are *workers* (label `node-role.kubernetes.io/worker`)
During an OCP minor (or EUS two-hop) upgrade, the worker MCP wants to reboot every worker — including OSD-hosting nodes — which forces sequential OSD restarts and rebalancing churn on top of the ODF operator's own rolling restart.

**Pause the worker MCP before the OCP upgrade** so MCO doesn't reboot storage workers mid-flight; resume after ODF is converged and healthy:
```bash
# Pause
oc patch mcp worker --type merge -p '{"spec":{"paused":true}}'
# ... perform OCP control-plane upgrade + ODF upgrade ...
# Resume (workers will now drain/reboot to pick up queued MachineConfig)
oc patch mcp worker --type merge -p '{"spec":{"paused":false}}'
```
For **EUS-to-EUS**, keeping the worker MCP paused across *both* OCP minor hops means workers reboot only **once** at the end instead of twice.

### If storage nodes are in a *dedicated infra MCP* (recommended for this cluster)
This cluster uses 3 dedicated infra/storage nodes. If they belong to a custom MCP (e.g. `infra`):
```bash
oc get mcp
oc patch mcp infra --type merge -p '{"spec":{"paused":true}}'   # pause storage-node reboots during the window
# ...upgrade...
oc patch mcp infra --type merge -p '{"spec":{"paused":false}}'  # resume one node at a time
```
> **Never** resume two storage-node pools simultaneously. Resume, let one node drain/reboot, confirm `ceph status` returns to `HEALTH_OK` and all OSDs `up/in`, *then* let the next proceed. ODF/Rook honors PodDisruptionBudgets, but pausing/resuming deliberately gives you control.

### Verify MCP state before resuming workloads
```bash
oc get mcp
# UPDATED=True, UPDATING=False, DEGRADED=False for every pool
```

---

## 7. Post-Upgrade Validation

Run the full sequence and confirm every line:
```bash
# Ceph layer
ceph status                 # HEALTH_OK
ceph versions               # single converged version everywhere
ceph osd stat               # all OSDs up/in
ceph pg stat                # 100% active+clean
ceph df                     # capacity sane, no nearfull

# ODF / OCP layer
oc get storagecluster -n openshift-storage     # PHASE=Ready
oc get cephcluster -n openshift-storage         # HEALTH_OK, Ready
oc get csv -n openshift-storage                 # ODF CSVs Succeeded, new version
oc get pods -n openshift-storage | grep -v -E 'Running|Completed'   # empty
oc get co                                        # all Available, none Degraded
oc get mcp                                       # all Updated, none Degraded

# Object storage sanity
oc get noobaa -n openshift-storage              # PHASE=Ready
oc get cephobjectstore -n openshift-storage     # PHASE=Ready (RGW)
```

| Signal | Healthy | Warning | Critical |
|--------|---------|---------|----------|
| `ceph status` | `HEALTH_OK` | transient `HEALTH_WARN` clearing | `HEALTH_ERR` or persistent WARN |
| `ceph versions` | one version per class | — | mixed versions (stuck mid-upgrade) |
| StorageCluster PHASE | `Ready` | `Progressing` | `Error`/`Degraded` |
| Pods in `openshift-storage` | all Running/Completed | one restarting | CrashLoopBackOff / Pending |
| `oc get co` | all Available | one Progressing | any Degraded |
| NooBaa PHASE | `Ready` | `Configuring` | `Rejected`/`Error` |

---

## 8. Rollback Considerations

🔴 **ODF/Ceph upgrades are effectively one-way at the data layer.**

| Component | Rollback possible? | Notes |
|-----------|--------------------|-------|
| Ceph on-disk format / OSD version | **No** | OSD/MON stores are upgraded in place; downgrade is unsupported and risks corruption. |
| ODF operator CSV | Not supported as a downgrade | OLM does not support clean operator downgrade for ODF. |
| OCP cluster version | Limited | Only within the same minor via supported reverts; cross-minor OCP downgrade is unsupported. |
| etcd | Yes (restore from backup) | Restores **cluster control-plane state**, not Ceph data. Use only for catastrophic control-plane loss. See Section 18. |

**Practical implication:** there is no "undo." Your safety net is (a) the pre-upgrade health gates, (b) the etcd backup for control-plane catastrophe, and (c) an application-level / OADP backup for workload data. If an ODF upgrade stalls, the path forward is **fix and complete the upgrade**, not roll back. Engage Red Hat Support with a `must-gather` and ODF `must-gather`:
```bash
oc adm must-gather
oc adm must-gather --image=registry.redhat.io/odf4/odf-must-gather-rhel9:v4.21
```

---

## Rollup Checklist

- [ ] etcd backup taken, verified non-zero, copied off-cluster
- [ ] `ceph status` = `HEALTH_OK`
- [ ] `ceph pg stat` = 100% active+clean, no recovery/backfill
- [ ] `ceph df` RAW USED < 75%
- [ ] `ceph versions` uniform (no mixed versions pre-upgrade)
- [ ] `oc get co` all Available, none Degraded
- [ ] StorageCluster & CephCluster Ready / HEALTH_OK
- [ ] OCP already at the matrix-supported target minor
- [ ] ODF channel bumped exactly one minor (`stable-4.XX`)
- [ ] Worker/infra MCP pause decision made and applied
- [ ] Maintenance window active
- [ ] InstallPlan approved; CSV → Succeeded
- [ ] `ceph versions` converged post-upgrade
- [ ] Full post-upgrade validation table green
- [ ] MCPs resumed one pool at a time; `ceph status` healthy between each
- [ ] NooBaa + RGW (CephObjectStore) Ready
