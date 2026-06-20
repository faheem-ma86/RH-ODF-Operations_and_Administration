# Section 05 — Placement Group (PG) Health

## Pre-requisite
```bash
TOOLBOX=$(oc get pod -n openshift-storage -l app=rook-ceph-tools \
  -o jsonpath='{.items[0].metadata.name}')
```

> **`inactive` or `incomplete` PGs = data is unreadable — this is an availability incident.**
> **`degraded` or `undersized` PGs = redundancy lost but data is still readable.**

---

## 5.1 ceph pg stat

```bash
oc exec -n openshift-storage $TOOLBOX -- ceph pg stat
```

| Signal | Healthy | Warning/Critical |
|--------|---------|-----------------|
| PG states | `N pgs: N active+clean` | Any `degraded`, `undersized`, `inactive`, `incomplete`, `stale`, `down`, `backfill_toofull`, `peering` |

---

## 5.2 ceph pg dump_stuck

```bash
# Stuck unclean (redundancy degraded)
oc exec -n openshift-storage $TOOLBOX -- ceph pg dump_stuck unclean

# Stuck inactive (I/O blocked — URGENT)
oc exec -n openshift-storage $TOOLBOX -- ceph pg dump_stuck inactive

# Stuck stale (OSD owning PG is down/unreporting)
oc exec -n openshift-storage $TOOLBOX -- ceph pg dump_stuck stale
```

| State | Meaning | Priority |
|-------|---------|---------|
| `stale` | Primary OSD for this PG is down/not reporting | HIGH — find the OSD |
| `inactive` | I/O to this PG is **blocked** | CRITICAL — data unreachable |
| `incomplete` | PG cannot reconstruct the authoritative log | CRITICAL — possible data loss risk |
| `unclean` | PG has degraded redundancy | MEDIUM (if recovering) |

**If `inactive` PGs exist:**
```bash
# Identify which OSDs own the stuck PG:
oc exec -n openshift-storage $TOOLBOX -- ceph pg <pg-id> query | grep -E 'acting|up'
# Then check those OSD pods in OCP (Section 04)
```

**If `incomplete` PGs exist:** Do NOT proceed without Red Hat support. This indicates potential data loss and requires careful recovery sequencing.

---

## 5.3 PG state histogram

```bash
oc exec -n openshift-storage $TOOLBOX -- bash -c \
  "ceph pg dump pgs_brief 2>/dev/null | awk 'NR>1{print \$2}' | sort | uniq -c | sort -rn"
```

**What it shows:** Count of PGs in each state — quantifies blast radius.

| Signal | Healthy | Warning/Critical |
|--------|---------|-----------------|
| State distribution | Single line: all PGs `active+clean` | Multiple state lines; any non-clean state |

A handful of `degraded` PGs mid-recovery is routine. Hundreds of `inactive` PGs is a storage incident.

---

## 5.4 Monitor recovery progress

```bash
# Live cluster watch (shows recovery throughput):
oc exec -n openshift-storage $TOOLBOX -- ceph -w

# Recovery stats snapshot:
oc exec -n openshift-storage $TOOLBOX -- ceph status | grep -A5 recovery
```

---

## 5.5 PG autoscale status

```bash
oc exec -n openshift-storage $TOOLBOX -- ceph osd pool autoscale-status
```

| Signal | Healthy | Warning/Critical |
|--------|---------|-----------------|
| PG_NUM vs NEW_PG_NUM | Close / equal | Large divergence → PG splits/merges pending (can increase backfill) |

**Note:** Large PG splits generate backfill I/O. If the autoscaler suggests a big change, schedule it during a low-traffic window.

---

## Rollup Checklist

| Check | Result (PASS/FAIL) | Notes |
|-------|--------------------|-------|
| All PGs active+clean | | |
| No stuck unclean PGs | | |
| No inactive PGs | | |
| No stale PGs | | |
| No incomplete PGs | | |
| Recovery % (if active) | | % complete |
