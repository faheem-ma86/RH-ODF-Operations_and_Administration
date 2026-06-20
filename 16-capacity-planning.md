# Section 16 — Capacity Planning Deep-Dive

## Overview

Capacity planning for ODF internal mode is about three things: knowing your **true usable** capacity (not raw), watching the **right thresholds** (Ceph goes read-only at 95% — that is an outage), and **procuring early enough** that expansion completes before you hit nearfull. This runbook gives the formulas, the threshold table, the per-OSD analysis commands, a growth-tracking method, and the expansion decision framework for a replica-3 cluster on 3 dedicated infra/storage nodes.

The single most important mental model: **a Ceph pool fills based on its most-full OSD, not the cluster average.** Imbalance kills you before global utilization looks scary. Always read `ceph osd df` per-OSD, not just `ceph df` totals.

## Prerequisites

- Ceph toolbox access (see Section 15 prerequisites).
- `cluster-admin` `oc` access.
- Prometheus access (in-cluster monitoring) for growth-rate queries.

---

## 1. Capacity Formulas (with worked examples)

| Quantity | Formula |
|----------|---------|
| Raw capacity | `N_OSDs × OSD_size` |
| Usable @ replica-3 | `raw / 3` |
| Usable @ EC 4+2 | `raw × (4/6) = raw × 0.667` |
| ODF overhead derate | multiply usable by ~`0.80` (reserve ~20% for full-ratio headroom, metadata, rebalance space) |
| Effective usable (replica-3) | `(raw / 3) × 0.80` |

### Worked example — replica-3
```
9 OSDs × 4 TB           = 36 TB raw
Usable @ replica-3      = 36 / 3        = 12 TB
Effective (×0.80)       = 12 × 0.80     = 9.6 TB practical usable
```
So a "36 TB" cluster realistically serves ~9.6 TB of replica-3 data before you should already have expanded. Treat **12 TB as the theoretical ceiling and ~8.4 TB (70% of 12) as the action line.**

### Worked example — EC 4+2 (object/RGW pools)
```
9 OSDs × 4 TB           = 36 TB raw
Usable @ EC 4+2         = 36 × 0.667    = 24 TB
Effective (×0.80)       = 24 × 0.80     = 19.2 TB practical usable
```
EC nearly doubles usable space vs replica-3 — at the cost of write amplification, CPU, and a minimum failure-domain count (see step 6).

---

## 2. Critical Thresholds Table

Ceph enforces these ratios cluster-wide. Crossing `full_ratio` makes the cluster **read-only** — that is a storage outage, recoverable only by adding capacity or deleting data.

| State | Default ratio | What happens | Our action threshold |
|-------|---------------|--------------|----------------------|
| ODF early-warning | — | Alert fires (`CephClusterNearFull` warning) | **70%** — start procurement |
| `nearfull` | 85% (Ceph default) | `HEALTH_WARN`, nearfull alerts | We pre-warn at **75%** |
| `backfillfull` | 90% | Backfill/rebalance refused (can't self-heal!) | Emergency response |
| `full` | 95% | Cluster **read-only**, writes blocked | OUTAGE — do not reach |

```bash
# Inspect the live ratios:
ceph osd dump | grep -E 'full_ratio|nearfull_ratio|backfillfull_ratio'
```
> Do **not** raise `full_ratio` to "buy time" — it only shrinks your rebalance safety margin. Add capacity or delete data instead.

| Signal | Healthy | Warning | Critical |
|--------|---------|---------|----------|
| Cluster RAW USED | < 70% | 70–85% | > 85% |
| Most-full OSD | < 75% | 75–85% | > 85% |
| Pool MAX AVAIL trend | growing/stable | shrinking | near zero |
| `backfillfull` reached | no | — | yes (self-heal blocked) |

---

## 3. Per-OSD Capacity Analysis Commands

```bash
# Per-OSD utilization, sorted by %USE descending — find the hot OSD
ceph osd df tree
ceph osd df | sort -k17 -h        # or visually scan the %USE column

# STDDEV at the bottom of `ceph osd df` tells you imbalance.
# Large MIN/MAX VAR spread => rebalance candidate.

# Detailed pool + class breakdown:
ceph df detail

# Per-pool quota and usage:
ceph osd pool autoscale-status
```

### Reading `ceph osd df`
- `%USE` — utilization of that OSD. **The fullest OSD gates the pool.**
- `VAR` — ratio vs cluster average; `> 1.20` means that OSD carries disproportionate load.
- `STDDEV` (summary line) — overall imbalance; rising STDDEV justifies a `ceph osd reweight-by-utilization` or relying on the balancer.

### Pool MAX AVAIL — the number people misread
```bash
ceph df
# Look at the POOLS section -> MAX AVAIL column
```
`MAX AVAIL` is **not** global free space. It is the amount you can still write to that pool *given replication and the most-full OSD in that pool's CRUSH set*. Because replica-3 writes 3 copies and the pool is constrained by its fullest OSD, `MAX AVAIL` is typically far smaller than `(global free / 3)`. **Plan against MAX AVAIL, not raw free.**

```bash
# Confirm the balancer is on (keeps OSDs even, raises effective MAX AVAIL):
ceph balancer status
ceph balancer mode        # 'upmap' recommended
```

---

## 4. Growth Tracking Methodology

### Weekly snapshot capture
Record these every week (automate into the reporting template in step 8):
```bash
ceph df | awk '/TOTAL/ {print strftime("%Y-%m-%d"), "RAW_USED="$3, "%USED="$5}'
ceph osd df | tail -n 3      # capture STDDEV / MIN-MAX VAR
```

### Days-to-nearfull formula
```
days_to_nearfull = (nearfull_bytes - used_bytes) / daily_growth_bytes

where:
  nearfull_bytes    = total_raw_bytes × 0.75   (our 75% pre-warn line)
  used_bytes        = current ceph_cluster_total_used_bytes
  daily_growth_bytes= average bytes/day over trailing 7d
```
**Worked example:** 36 TB raw, used 18 TB, growing 250 GB/day.
```
nearfull_bytes = 36 TB × 0.75 = 27 TB
headroom       = 27 - 18      = 9 TB
days           = 9 TB / 0.25 TB/day ≈ 36 days  → procurement is already overdue at 50% used
```

### Prometheus growth-rate queries
```promql
# Bytes/second growth averaged over 7 days:
rate(ceph_cluster_total_used_bytes[7d])

# Convert to bytes/day:
rate(ceph_cluster_total_used_bytes[7d]) * 86400

# Current % used:
(ceph_cluster_total_used_bytes / ceph_cluster_total_bytes) * 100

# Predictive: days until 75% at current 7d rate
( (ceph_cluster_total_bytes * 0.75) - ceph_cluster_total_used_bytes )
  / (rate(ceph_cluster_total_used_bytes[7d]) * 86400)
```
Run them via the OCP console (Observe → Metrics) or `oc -n openshift-monitoring`:
```bash
# Example port-forward to query Thanos/Prometheus directly is also possible;
# easiest is the Observe -> Metrics UI with the queries above.
```

---

## 5. Expansion Planning

### Procurement trigger
**Start procurement at 60% used.** Hardware lead time + change windows routinely exceed the runway between 60% and 75% (the pre-warn line). Earlier if `days_to_nearfull` < your procurement lead time.

### OSD addition (ODF-supported, high level)
ODF scales by **adding a full set of OSDs across the failure domain** (one per storage node to keep replica-3 balanced), via the StorageCluster `count`/`replica`, not by hand-crafting Ceph OSDs.
```bash
# Inspect current storageDeviceSets:
oc get storagecluster -n openshift-storage -o yaml | less
# Increase 'count' on the relevant storageDeviceSet (adds OSDs symmetrically),
# OR add capacity via the console: Storage -> Data Foundation -> Add Capacity.
```
> Always add OSDs in multiples that preserve the 3-node replica-3 symmetry (e.g. +3 OSDs, one per node). Adding to one node only creates imbalance and wasted MAX AVAIL.

### Node addition (high level)
1. Provision a new vSphere VM, RHCOS, join as a worker/infra node (UPI, `platform: none`).
2. Label and taint it to match the storage tier:
   ```bash
   oc label node <new-node> cluster.ocs.openshift.io/openshift-storage=''
   ```
3. Add its local disks (LSO `LocalVolumeSet` discovers them) and grow the StorageCluster device set.

### Impact of adding OSDs — rebalancing
⚠️ **DISRUPTIVE (performance)** — new OSDs trigger CRUSH rebalancing (backfill) that consumes disk/network I/O and can elevate client latency.
```bash
# Watch rebalance progress:
ceph status            # shows 'recovery'/'backfill' objects and %
ceph osd df            # %USE evens out as backfill completes

# Throttle if client latency suffers (lower = gentler, slower):
ceph config set osd osd_max_backfills 1
ceph config set osd osd_recovery_max_active 1
```
Schedule large expansions in a low-traffic window. Do **not** add capacity while the cluster is already `backfillfull` (90%) — backfill is blocked there; you may need to delete data first to unblock self-heal.

---

## 6. Erasure Coding vs Replica-3 Decision Matrix

| Factor | Replica-3 | EC 4+2 |
|--------|-----------|--------|
| Usable efficiency | 33% (raw/3) | 67% (raw×4/6) |
| Write performance | High (3 plain copies) | Lower (encode + write amplification) |
| Read performance | High | Good, slightly higher latency |
| Recovery cost | Cheap (copy) | Expensive (re-encode across shards) |
| Min failure domains | 3 | 6 (k+m = 4+2) |
| Best for | RBD block, RWO PVCs, latency-sensitive, DBs | RGW/object, large sequential, archival, cost-sensitive |
| ODF support | Default for block & CephFS | Supported primarily for **object (RGW)** data pools; not the default for RBD |

**Rule of thumb for this 3-node cluster:** with only 3 storage nodes, **node-level EC is impossible** (EC 4+2 needs 6 failure domains at node level). EC here would have to use OSD-level failure domain, which means a single node loss can take down multiple shards — unacceptable. **Stick with replica-3 for block/CephFS.** Only consider EC for RGW object pools if/when you reach ≥6 storage nodes. For now, replica-3 everywhere is the supported, safe choice.

---

## 7. Pool-Level Capacity Management

### Ceph pool quotas
```bash
# Set a hard cap on a pool (bytes and/or object count):
ceph osd pool set-quota <pool-name> max_bytes 5T
ceph osd pool set-quota <pool-name> max_objects 0      # 0 = unlimited
ceph osd pool get-quota <pool-name>
# Remove a quota:
ceph osd pool set-quota <pool-name> max_bytes 0
```
List pools first:
```bash
ceph osd pool ls detail
```

### RGW bucket quotas (CephObjectStore)
```bash
# Via radosgw-admin from the toolbox:
radosgw-admin quota set   --quota-scope=bucket --uid=<user> --max-size=2T --max-objects=1000000
radosgw-admin quota enable --quota-scope=bucket --uid=<user>
radosgw-admin user info --uid=<user>      # verify
```

### NooBaa / MCG quota management
NooBaa quotas are managed per bucket/OBC. Set on the bucket class or via the NooBaa CLI:
```bash
# Using the noobaa CLI (or the OBC spec):
noobaa bucket create mybucket --max-size 1Ti --max-objects 1000000 -n openshift-storage
noobaa status -n openshift-storage         # overall MCG health
oc get obc -A                              # all ObjectBucketClaims and their state
```
> NooBaa backing-store capacity is itself backed by the Ceph RGW/RBD pools, so NooBaa quotas are a *logical* cap above the physical Ceph capacity you're tracking in steps 1–4.

---

## 8. Capacity Reporting Template (fill weekly)

```markdown
## ODF Capacity Report — Week of <YYYY-MM-DD>

### Cluster Totals
| Metric | Value | Threshold | Status |
|--------|-------|-----------|--------|
| RAW capacity (TB)        |        | —     |        |
| RAW used (TB)            |        | —     |        |
| RAW used %               |        | <70%  | 🟢/🟡/🔴 |
| Most-full OSD %USE       |        | <75%  | 🟢/🟡/🔴 |
| OSD %USE STDDEV          |        | low   |        |
| Daily growth (GB/day, 7d)|        | —     |        |
| Days to 75% (projected)  |        | >lead time |    |

### Per-Pool
| Pool | Stored | MAX AVAIL | %USED | Quota | Notes |
|------|--------|-----------|-------|-------|-------|
| ocs-storagecluster-cephblockpool      |  |  |  |  |  |
| ocs-storagecluster-cephfilesystem-data0 |  |  |  |  |  |
| .rgw / object data pool               |  |  |  |  |  |

### Object Storage
| System | Used | Quota | Status |
|--------|------|-------|--------|
| RGW buckets   |  |  |  |
| NooBaa/MCG    |  |  |  |

### Actions
- [ ] Procurement status (trigger at 60% used):
- [ ] Rebalance / balancer health:
- [ ] Expansion scheduled? (date / window):
```

---

## Rollup Checklist

- [ ] Recorded RAW used % and most-full OSD %USE this week
- [ ] Confirmed balancer is `upmap` and active (`ceph balancer status`)
- [ ] Checked OSD STDDEV / VAR for imbalance
- [ ] Captured 7d growth rate from Prometheus
- [ ] Computed days-to-75% vs procurement lead time
- [ ] Verified pool MAX AVAIL trend (not global free) per critical pool
- [ ] Procurement triggered if used ≥ 60% or runway < lead time
- [ ] Pool/RGW/NooBaa quotas reviewed and still appropriate
- [ ] No pool at backfillfull (90%); no OSD > 85%
- [ ] Weekly report template filled and filed
