# Section 12 — Capacity Analysis

## Pre-requisite
```bash
TOOLBOX=$(oc get pod -n openshift-storage -l app=rook-ceph-tools \
  -o jsonpath='{.items[0].metadata.name}')
```

---

## 12.1 Global capacity snapshot

```bash
# Full df detail (global + per-pool)
oc exec -n openshift-storage $TOOLBOX -- ceph df detail

# One-liner global summary:
oc exec -n openshift-storage $TOOLBOX -- bash -c \
  "ceph df | awk '/TOTAL/{print \"RAW total=\"\$2\" used=\"\$3\" avail=\"\$4\" %used=\"\$5}'"
```

---

## 12.2 Full / nearfull / backfillfull ratios

```bash
# Verify the ACTUAL configured thresholds (do not assume defaults):
oc exec -n openshift-storage $TOOLBOX -- ceph osd dump \
  | grep -E 'full_ratio|nearfull_ratio|backfillfull_ratio'
```

**Default Ceph thresholds (verify against your cluster):**

| Threshold | Default | Effect |
|-----------|---------|--------|
| `nearfull_ratio` | 0.85 | HEALTH_WARN `OSD_NEARFULL` |
| `backfillfull_ratio` | 0.90 | Prevents backfill to near-full OSDs |
| `full_ratio` | 0.95 | **Cluster goes READ-ONLY** — all writes blocked |

> **ODF often configures lower thresholds than upstream Ceph defaults.** Always check your actual values.

---

## 12.3 Per-OSD utilization (hottest first)

```bash
oc exec -n openshift-storage $TOOLBOX -- bash -c \
  "ceph osd df | sort -k7 -rn | head -20"
```

---

## 12.4 Capacity headroom table

Fill in from the commands above:

| Metric | Value | Source Command |
|--------|-------|---------------|
| Raw capacity (TiB) | ___________ | `ceph df` → TOTAL SIZE |
| Raw used (TiB) | ___________ | `ceph df` → TOTAL USED |
| Raw available (TiB) | ___________ | `ceph df` → TOTAL AVAIL |
| Global %USED | __________% | `ceph df` → %USED |
| Usable capacity @ replica-3 (TiB) | RAW ÷ 3 | derived |
| Largest pool MAX AVAIL (TiB) | ___________ | `ceph df detail` |
| Hottest OSD %USE | __________% | `ceph osd df` |
| nearfull ratio | __________ | `ceph osd dump` |
| backfillfull ratio | __________ | `ceph osd dump` |
| full ratio | __________ | `ceph osd dump` |
| Headroom to nearfull (TiB) | ___________ | (nearfull_ratio × RAW) − USED |
| Est. days to nearfull | ___________ | from monitoring trend |

---

## 12.5 Capacity risk thresholds

| %USED | Status | Action |
|-------|--------|--------|
| < 60% | GREEN | Normal operations |
| 60–70% | YELLOW | Begin capacity planning / procurement |
| 70–75% | YELLOW-RED | Accelerate procurement; freeze large datasets |
| 75–85% | ORANGE | `OSD_NEARFULL` warning; rebalance; emergency expansion |
| 85–95% | RED | `backfillfull` / approaching `full`; recovery I/O restricted |
| > 95% | CRITICAL | **Cluster read-only**. Immediate data deletion or OSD addition required |

---

## 12.6 Ceph balancer status

```bash
oc exec -n openshift-storage $TOOLBOX -- ceph balancer status
oc exec -n openshift-storage $TOOLBOX -- ceph balancer mode
```

| Signal | Healthy | Warning/Critical |
|--------|---------|-----------------|
| Balancer | `active = True`, mode `upmap` | `active = False` → imbalance can grow silently |

**Enable balancer if off:**
```bash
oc exec -n openshift-storage $TOOLBOX -- ceph balancer on
oc exec -n openshift-storage $TOOLBOX -- ceph balancer mode upmap
```

---

## 12.7 Capacity expansion guidance

When global %USED reaches 60%, initiate expansion planning. ODF expansion requires:
1. New disks on existing storage nodes (local volume discovery), OR
2. New storage nodes added and labelled

```bash
# Verify current OSD count and size:
oc exec -n openshift-storage $TOOLBOX -- ceph osd df | tail -3

# Capacity after adding N OSDs of size S (TiB):
# New raw = current_raw + (N × S)
# New usable @ replica-3 = new_raw / 3
```

**Do NOT expand storage while:**
- Cluster is in `HEALTH_ERR`
- PGs are degraded or recovery is active
- A node/OSD is down

---

## Rollup Checklist

| Check | Result (PASS/FAIL) | Notes |
|-------|--------------------|-------|
| Global %USED < 70% | | |
| No OSD at nearfull | | |
| No OSD at backfillfull | | |
| Balancer active (upmap) | | |
| Capacity trend tracked | | |
| Headroom documented | | |
