# Section 07 — CephFS / MDS Health

## Pre-requisite
```bash
TOOLBOX=$(oc get pod -n openshift-storage -l app=rook-ceph-tools \
  -o jsonpath='{.items[0].metadata.name}')
```

---

## 7.1 ceph fs status

```bash
oc exec -n openshift-storage $TOOLBOX -- ceph fs status
```

**What it shows:** Filesystem rank state, active/standby MDS, metadata/data pool usage, connected client count.

| Signal | Healthy | Warning/Critical |
|--------|---------|-----------------|
| Rank 0 | `up:active` | `up:replay`, `up:reconnect` (stuck) |
| Standby | ≥1 `standby-replay` or `standby` | 0 standbys = single point of failure |
| Client count | Expected for your workloads | Unexpectedly 0 or very high |

**If MDS is stuck in `replay`:** Check MDS pod logs and metadata pool health (Section 05/06).
**If no standby:** The active MDS has no failover target → a restart = brief CephFS unavailability.

---

## 7.2 ceph fs ls

```bash
oc exec -n openshift-storage $TOOLBOX -- ceph fs ls
```

| Signal | Healthy | Warning/Critical |
|--------|---------|-----------------|
| Filesystem list | `ocs-storagecluster-cephfilesystem` present with correct pools | Missing FS or wrong pool mapping |

**If FS is missing:**
```bash
oc get cephfilesystem -n openshift-storage
# Check the CephFilesystem CR status — Rook reconciles it
```

---

## 7.3 ceph mds stat

```bash
oc exec -n openshift-storage $TOOLBOX -- ceph mds stat
```

| Signal | Healthy | Warning/Critical |
|--------|---------|-----------------|
| Active MDS | `1 up:active` | 0 active (CephFS I/O blocked) |
| Standby | ≥1 | 0 standbys |
| MDS state | Not `laggy` | `up:active(laggy)` = overloaded or unreachable |

---

## 7.4 MDS pod health (OCP layer)

```bash
# MDS pods
oc get pods -n openshift-storage -l app=rook-ceph-mds -o wide

# MDS pod logs (active):
oc logs -n openshift-storage -l app=rook-ceph-mds --tail=100

# CephFilesystem CR:
oc get cephfilesystem -n openshift-storage
oc describe cephfilesystem -n openshift-storage
```

| Signal | Healthy | Warning/Critical |
|--------|---------|-----------------|
| MDS pods | All `Running 2/2` | `CrashLoopBackOff`, `Pending`, `OOMKilled` |
| Pod count | At least 2 (active + standby) | Only 1 (no standby) |

**If MDS is OOMKilled:** Increase MDS pod memory limits via the CephFilesystem CR. Active MDS under memory pressure is a leading cause of CephFS slowdowns.

---

## 7.5 CephFS client sessions

```bash
# List connected CephFS clients:
oc exec -n openshift-storage $TOOLBOX -- bash -c \
  "ceph tell mds.* session ls 2>/dev/null | python3 -c \
   'import sys,json; s=json.load(sys.stdin); print(f\"{len(s)} clients connected\")'  "
```

---

## Rollup Checklist

| Check | Result (PASS/FAIL) | Notes |
|-------|--------------------|-------|
| Rank 0 MDS up:active | | |
| ≥1 standby MDS present | | |
| No laggy MDS | | |
| CephFilesystem CR Ready | | |
| MDS pods on distinct nodes | | |
| No MDS OOMKilled events | | |
