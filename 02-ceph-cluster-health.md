# Section 02 — Ceph Cluster Health

## Pre-requisite
```bash
TOOLBOX=$(oc get pod -n openshift-storage -l app=rook-ceph-tools \
  -o jsonpath='{.items[0].metadata.name}')
```

---

## 2.1 ceph status

```bash
oc exec -n openshift-storage $TOOLBOX -- ceph status
```

**What it shows:** Overall cluster snapshot — health, MON quorum, MGR active, MDS, OSD up/in counts, PG states, capacity, client I/O rates.

| Component | Healthy | Warning/Critical |
|-----------|---------|-----------------|
| `health:` | `HEALTH_OK` | `HEALTH_WARN`, `HEALTH_ERR` |
| `mon:` | `3 daemons, quorum a,b,c` | Fewer than 3 in quorum |
| `mgr:` | `...(active)` | `no daemons active` |
| `osd:` | `N up, N in` (all equal) | Any `down` or `out` |
| `pgs:` | All `active+clean` | Any non-`active+clean` |

**If unhealthy:** Run 2.2 for itemized causes.

---

## 2.2 ceph health detail

```bash
oc exec -n openshift-storage $TOOLBOX -- ceph health detail
```

**What it shows:** Specific health check codes behind a WARN/ERR — the root-cause index.

| Common Code | Meaning | Section to Consult |
|-------------|---------|-------------------|
| `OSD_NEARFULL` | OSD approaching nearfull ratio | Section 12 |
| `OSD_FULL` | OSD at full ratio — I/O may be blocked | Section 12 (URGENT) |
| `PG_DEGRADED` | PGs have lost redundancy | Section 05 |
| `PG_AVAILABILITY` | Some PGs not active (I/O blocked) | Section 05 (URGENT) |
| `MON_CLOCK_SKEW` | NTP drift between MON hosts | Section 03 |
| `POOL_NEAR_FULL` | Pool approaching full | Section 12 |
| `MDS_SLOW_METADATA_IO` | CephFS metadata I/O slow | Section 07 |
| `SLOW_OPS` | OSDs reporting slow requests | Section 13 |
| `RECENT_CRASH` | A daemon crashed recently | Section 13 (`ceph crash ls`) |
| `LARGE_OMAP_OBJECTS` | Bucket index not resharded | Section 08 |

**If unhealthy:** Each code maps to a dedicated section. Address `RECENT_CRASH` early — it is a leading indicator of disk or memory failure.

---

## 2.3 ceph versions

```bash
oc exec -n openshift-storage $TOOLBOX -- ceph versions
```

**What it shows:** Daemon version spread (mon/mgr/osd/mds/rgw/overall).

| Signal | Healthy | Warning/Critical |
|--------|---------|-----------------|
| Version spread | Single identical version across all daemons | Multiple versions outside an active upgrade window |

**If unhealthy:** Mixed versions after an ODF upgrade = stalled/partial upgrade. Identify the lagging daemon type; check the rook-ceph-operator log for a stuck upgrade reconcile. Do NOT start unrelated maintenance until version-converged.

```bash
# Identify which daemon type is lagging:
oc exec -n openshift-storage $TOOLBOX -- ceph versions | grep -v '"0"'
```

---

## 2.4 Recent Ceph log and crash archive

```bash
# Last 200 log entries
oc exec -n openshift-storage $TOOLBOX -- ceph log last 200

# Crash list (drives RECENT_CRASH HEALTH_WARN)
oc exec -n openshift-storage $TOOLBOX -- ceph crash ls
oc exec -n openshift-storage $TOOLBOX -- ceph crash ls-new

# Inspect a specific crash:
# oc exec -n openshift-storage $TOOLBOX -- ceph crash info <crash-id>

# Archive all crashes (ONLY after you have investigated and understood each one):
# oc exec -n openshift-storage $TOOLBOX -- ceph crash archive-all
```

**WARNING:** Do NOT run `ceph crash archive-all` blindly. A recurring crash signature (same daemon, same stack trace repeating) is an early disk or memory failure signal. Investigate each crash before archiving.

---

## Rollup Checklist

| Check | Result (PASS/FAIL) | Notes |
|-------|--------------------|-------|
| ceph status = HEALTH_OK | | |
| ceph health detail — no codes | | |
| All daemons on same version | | |
| No new crashes (crash ls-new empty) | | |
