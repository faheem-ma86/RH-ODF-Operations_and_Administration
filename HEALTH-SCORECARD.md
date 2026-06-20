# ODF Cluster Health Scorecard
# OCP 4.20/4.21 | platform:none | ODF Internal Mode

## Assessment Details

| Field | Value |
|-------|-------|
| Assessed by | ___________________________ |
| Date / Time | ___________________________ |
| Cluster name | ___________________________ |
| OCP version | ___________________________ |
| ODF version | ___________________________ |
| Ceph version | ___________________________ |
| OSD count | ___________________________ |
| Number of storage nodes | ___________________________ |

---

## Section Scorecard

Rate each section: **G = GREEN** | **Y = YELLOW** | **R = RED**

| # | Section | Key Signal | Status | Findings / Notes |
|---|---------|-----------|--------|-----------------|
| 1 | OCP/ODF Operator Health | StorageCluster Ready; CSVs Succeeded; CO=True/False/False | G / Y / R | |
| 2 | Ceph Cluster Health | `HEALTH_OK`; single version across all daemons | G / Y / R | |
| 3 | MON Health | 3/3 in quorum; stable leader; clock skew < 50ms | G / Y / R | |
| 4 | OSD Health | All up/in; %USE < 75%; VAR balanced; balancer on | G / Y / R | |
| 5 | PG Health | 100% `active+clean`; no stuck unclean/inactive/stale | G / Y / R | |
| 6 | Pool Health | All pools `size 3 min_size 2`; no `min_size 1`; MAX AVAIL healthy | G / Y / R | |
| 7 | CephFS / MDS | 1 active MDS + ≥1 standby; no laggy MDS | G / Y / R | |
| 8 | RGW / Object Storage | All pools present; RGW pods Running; CephObjectStore Ready | G / Y / R | |
| 9 | NooBaa / MCG | NooBaa Ready; all BackingStores/BucketClasses Ready; all OBCs Bound | G / Y / R | |
| 10 | CSI Health | Provisioner + DaemonSet pods Running; VolumeSnapshotClasses present; 1 default SC | G / Y / R | |
| 11 | PVC / PV Health | Zero non-Bound PVCs; no stale VolumeAttachments; no Released PVs | G / Y / R | |
| 12 | Capacity | Global %USED < 70%; no OSD at nearfull; balancer active | G / Y / R | |
| 13 | Slow Ops / Performance | No SLOW_OPS; OSD latencies balanced; no new crashes | G / Y / R | |
| 14 | Alerts & Events | No firing critical/warning storage alerts; no Warning events | G / Y / R | |

---

## Color Coding Rules

| Color | Criteria |
|-------|---------|
| **GREEN** | All healthy criteria met for the section |
| **YELLOW** | Degraded but data available and self-healing (e.g., recovering PGs, 1 OSD down with redundancy intact, nearfull warning with headroom, missing MDS standby) |
| **RED** | Data unavailable, redundancy lost (min_size breached), MON quorum at risk, capacity at/over full ratio, HEALTH_ERR, or any critical alert firing |

> **Rule:** Any RED in Sections 1–6 or 12 = **cluster-level RED regardless of other sections.**

---

## Capacity Summary

| Metric | Value |
|--------|-------|
| Raw capacity | _____________ TiB |
| Raw used | _____________ TiB |
| Raw available | _____________ TiB |
| Global %USED | _____________ % |
| Usable @ replica-3 | _____________ TiB |
| Hottest OSD %USE | _____________ % |
| nearfull / backfillfull / full ratios | ___ / ___ / ___ |
| Headroom to nearfull | _____________ TiB |
| Est. days to nearfull (trend) | _____________ days |

---

## Active Alerts Summary

| Alert Name | Severity | Since | Status |
|------------|----------|-------|--------|
| | | | |
| | | | |
| | | | |

---

## Overall Cluster Health Rating

```
┌──────────────────────────────────────────────────────────────┐
│                                                              │
│   OVERALL CLUSTER HEALTH:   [  GREEN / YELLOW / RED  ]      │
│                                                              │
│   RED sections (if any):  ____________________________       │
│   YELLOW sections (if any): __________________________       │
│                                                              │
│   Immediate actions required:                                │
│   1. ________________________________________________        │
│   2. ________________________________________________        │
│   3. ________________________________________________        │
│                                                              │
│   Next scheduled assessment: ___________________________     │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

## Triage Priority Reference (if multiple RED sections)

| Priority | Issue | Guide |
|----------|-------|-------|
| 1 — HIGHEST | MON quorum loss | `03-mon-health.md` |
| 2 | PG inactive / incomplete / down | `05-pg-health.md` |
| 3 | Capacity at/over full ratio | `12-capacity-analysis.md` |
| 4 | OSD down (redundancy erosion) | `04-osd-health.md` |
| 5 | MDS no-standby / RGW down | `07-cephfs-mds-health.md` / `08-rgw-object-health.md` |
| 6 | Recovering/degraded PGs | `05-pg-health.md` |
| 7 | Stale VAs / Released PVs | `11-pvc-pv-health.md` |

---

## Preventive Recommendations (standing)

1. Run this scorecard **weekly** — diff results to catch slow degradation
2. Alert at **70% global** and **75% per-OSD** (earlier than Ceph defaults)
3. Keep **capacity headroom ≥ 1 full failure domain** (enough free space to re-replicate after losing one host)
4. **Ceph balancer** must remain `active`, mode `upmap`
5. **MON and MDS pods** must be on distinct physical nodes (verify after vSphere DRS migrations)
6. **Quarterly:** test VolumeSnapshot restore for both RBD and CephFS
7. **Pre-upgrade:** confirm `HEALTH_OK`, single Ceph version, capacity < 70%, no degraded PGs before any ODF or OCP upgrade
8. **Crash archive discipline:** investigate every `ceph crash ls-new` before `archive-all`
