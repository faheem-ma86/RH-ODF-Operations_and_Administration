# Section 04 — OSD Health

## Pre-requisite
```bash
TOOLBOX=$(oc get pod -n openshift-storage -l app=rook-ceph-tools \
  -o jsonpath='{.items[0].metadata.name}')
```

---

## 4.1 ceph osd stat

```bash
oc exec -n openshift-storage $TOOLBOX -- ceph osd stat
```

| Signal | Healthy | Warning/Critical |
|--------|---------|-----------------|
| `N osds: N up, N in` | All counts equal | `up < in` (OSD down but still mapped) |
| OSD flags | None (or only flags you intentionally set) | `noout`, `norecover`, `nobackfill` lingering after maintenance |

**Stale flags after maintenance:**
```bash
# List active flags
oc exec -n openshift-storage $TOOLBOX -- ceph osd dump | grep ^flags

# Clear a stale flag (only when maintenance is truly complete):
oc exec -n openshift-storage $TOOLBOX -- ceph osd unset noout
oc exec -n openshift-storage $TOOLBOX -- ceph osd unset norebalance
```

---

## 4.2 ceph osd tree

```bash
oc exec -n openshift-storage $TOOLBOX -- ceph osd tree
```

**What it shows:** CRUSH topology — hosts, device classes, per-OSD up/down/in/out and reweight.

| Signal | Healthy | Warning/Critical |
|--------|---------|-----------------|
| OSD state | All `up` | Any `down` |
| REWEIGHT | `1.00000` for all OSDs | `0.00000` (drained); unexpected reweight |
| Topology | OSDs spread across ≥3 distinct hosts | All OSDs on one host = no failure-domain protection |

**If an OSD is `down`:** Check the OSD pod and its underlying node/disk (Section 4.5).
**If REWEIGHT is `0.00000` unexpectedly:** Investigate why it was drained — do not `ceph osd in` without understanding the cause.

---

## 4.3 ceph osd df tree (utilization)

```bash
oc exec -n openshift-storage $TOOLBOX -- ceph osd df tree

# Highest-utilization OSDs first:
oc exec -n openshift-storage $TOOLBOX -- bash -c \
  "ceph osd df | sort -k7 -rn | head -20"
```

| Signal | Healthy | Warning/Critical |
|--------|---------|-----------------|
| %USE per OSD | All <75%, balanced within ~10% of each other | Any OSD ≥75% (nearfull) or ≥85% (full) |
| VAR (deviation) | Near 1.00 for all OSDs | Large spread → imbalance |

**WARNING:** A single OSD crossing the `full` ratio (default 0.95, but check your config) flips the entire pool **read-only**. Treat nearfull as a P2 — act before it becomes full.

**If OSD is hotspot:**
```bash
# Check balancer status
oc exec -n openshift-storage $TOOLBOX -- ceph balancer status

# If balancer is off, enable it (upmap mode is preferred in ODF):
oc exec -n openshift-storage $TOOLBOX -- ceph balancer on
oc exec -n openshift-storage $TOOLBOX -- ceph balancer mode upmap
```

---

## 4.4 Device class breakdown

```bash
# List device classes
oc exec -n openshift-storage $TOOLBOX -- ceph osd crush class ls

# Per-class utilization summary:
oc exec -n openshift-storage $TOOLBOX -- bash -c \
  "for c in \$(ceph osd crush class ls -f json | tr -d '[]\"' | tr ',' ' '); do \
     echo \"== class \$c ==\"; \
     ceph osd df class \$c | tail -3; \
   done"
```

| Signal | Healthy | Warning/Critical |
|--------|---------|-----------------|
| OSD count per class | ≥3 OSDs per class across ≥3 hosts | <3 OSDs in a class → replica-3 PGs cannot be placed |
| Utilization per class | Balanced within class | One class near full |

**If a class has <3 OSDs across <3 hosts:** Replica-3 PGs on that class cannot be placed → `PG_AVAILABILITY`. Add OSDs or correct the CRUSH rule to point at a class with enough OSDs.

---

## 4.5 OSD pod health (OCP layer)

```bash
# All OSD pods
oc get pods -n openshift-storage -l app=rook-ceph-osd -o wide

# OSD pods not in Running state
oc get pods -n openshift-storage -l app=rook-ceph-osd | grep -Ev 'Running|Completed'

# Logs for a specific OSD (replace <pod-name>):
oc logs -n openshift-storage <osd-pod-name> --tail=100
```

---

## 4.6 OSD replacement workflow (reference)

> Full OSD replacement is a multi-step procedure. Summary only — consult Red Hat documentation for the complete supported procedure.

```bash
# Step 1: Mark OSD out (starts data migration away from it)
oc exec -n openshift-storage $TOOLBOX -- ceph osd out osd.<id>

# Step 2: Wait for recovery to complete (monitor with ceph -w)
oc exec -n openshift-storage $TOOLBOX -- ceph -w

# Step 3: Remove the OSD (after recovery is 100% complete)
# --> Use the ODF console or the StorageCluster CR to initiate OSD removal
# --> Do NOT use raw ceph osd rm in ODF — let Rook manage lifecycle

# Step 4: Verify new OSD is added and IN/UP
oc exec -n openshift-storage $TOOLBOX -- ceph osd tree
```

---

## Rollup Checklist

| Check | Result (PASS/FAIL) | Notes |
|-------|--------------------|-------|
| All OSDs up and in | | |
| No stale OSD flags | | |
| OSDs spread across ≥3 hosts | | |
| No OSD %USE ≥75% | | |
| VAR balanced (~1.0) | | |
| All OSD pods Running | | |
| Balancer enabled (upmap mode) | | |
