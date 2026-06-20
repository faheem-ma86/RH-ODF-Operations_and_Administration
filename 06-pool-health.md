# Section 06 — Pool Health

## Pre-requisite
```bash
TOOLBOX=$(oc get pod -n openshift-storage -l app=rook-ceph-tools \
  -o jsonpath='{.items[0].metadata.name}')
```

---

## 6.1 ceph df detail

```bash
oc exec -n openshift-storage $TOOLBOX -- ceph df detail
```

**What it shows:** Global raw vs usable capacity; per-pool stored, used, %USED, MAX AVAIL, objects.

| Signal | Healthy | Warning/Critical |
|--------|---------|-----------------|
| `RAW USED` | Well below total | Approaching total (check full ratios in Section 12) |
| Per-pool `MAX AVAIL` | Healthy headroom | Near zero |
| Per-pool `%USED` | Reasonable | Near 100% |

> **Critical nuance:** `MAX AVAIL` reflects the *most-full OSD* in the pool's CRUSH set — NOT the global raw free space. A highly imbalanced OSD set can show low `MAX AVAIL` while global space looks fine. This is an OSD-imbalance problem (Section 04), not a raw capacity problem.

---

## 6.2 ceph osd pool ls detail

```bash
oc exec -n openshift-storage $TOOLBOX -- ceph osd pool ls detail
```

**What it shows:** Per-pool `size`/`min_size`, PG count, CRUSH rule, autoscale mode, application tag.

| Parameter | Healthy | Critical |
|-----------|---------|---------|
| `size` | `3` (replica-3) | `1` (no redundancy) |
| `min_size` | `2` | `1` ← **DATA LOSS RISK** — one OSD blip = data loss |
| `pg_autoscale_mode` | `on` | `off` with wrong pg_num |
| `application` | Correct (`rbd`/`cephfs`/`rgw`) | Missing or wrong |

**If `min_size 1` found anywhere:** This is a critical misconfiguration. Fix immediately:
```bash
oc exec -n openshift-storage $TOOLBOX -- ceph osd pool set <pool-name> min_size 2
```

---

## 6.3 Pool autoscale status

```bash
oc exec -n openshift-storage $TOOLBOX -- ceph osd pool autoscale-status
```

---

## 6.4 Default ODF pool inventory

Expected pools in a standard internal-mode ODF deployment:

| Pool Name | Type | Application | size/min_size |
|-----------|------|-------------|---------------|
| `ocs-storagecluster-cephblockpool` | replicated | rbd | 3/2 |
| `ocs-storagecluster-cephfilesystem-metadata` | replicated | cephfs | 3/2 |
| `ocs-storagecluster-cephfilesystem-data0` | replicated | cephfs | 3/2 |
| `.rgw.root` | replicated | rgw | 3/2 |
| `ocs-storagecluster.rgw.control` | replicated | rgw | 3/2 |
| `ocs-storagecluster.rgw.meta` | replicated | rgw | 3/2 |
| `ocs-storagecluster.rgw.log` | replicated | rgw | 3/2 |
| `ocs-storagecluster.rgw.buckets.index` | replicated | rgw | 3/2 |
| `ocs-storagecluster.rgw.buckets.data` | replicated | rgw | 3/2 |
| `noobaa-default-backing-store-noobaa-pvc-*` | replicated | rbd | 3/2 |

```bash
# Verify all expected pools are present:
oc exec -n openshift-storage $TOOLBOX -- ceph osd pool ls
```

---

## Rollup Checklist

| Check | Result (PASS/FAIL) | Notes |
|-------|--------------------|-------|
| No pool with `min_size 1` | | |
| All pools `size 3` | | |
| All pools have correct application tag | | |
| MAX AVAIL healthy across all pools | | |
| Autoscale mode = on | | |
| All expected pools present | | |
