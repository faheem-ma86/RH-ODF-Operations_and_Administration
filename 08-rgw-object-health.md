# Section 08 — RGW / Object Storage Health

## Pre-requisite
```bash
TOOLBOX=$(oc get pod -n openshift-storage -l app=rook-ceph-tools \
  -o jsonpath='{.items[0].metadata.name}')
```

---

## 8.1 RGW pool presence

```bash
oc exec -n openshift-storage $TOOLBOX -- bash -c "ceph osd pool ls | grep -i rgw"
```

**Expected pools:**
```
.rgw.root
ocs-storagecluster.rgw.control
ocs-storagecluster.rgw.meta
ocs-storagecluster.rgw.log
ocs-storagecluster.rgw.buckets.index
ocs-storagecluster.rgw.buckets.data
ocs-storagecluster.rgw.buckets.non-ec
```

| Signal | Healthy | Warning/Critical |
|--------|---------|-----------------|
| Pool presence | All expected pools present | Any missing (esp. index/data) |

**If pools are missing:**
```bash
oc get cephobjectstore -n openshift-storage
oc describe cephobjectstore -n openshift-storage
```
A missing CephObjectStore reconcile → check Rook operator logs.

---

## 8.2 RGW pod health

```bash
oc get pods -n openshift-storage -l app=rook-ceph-rgw -o wide
oc get cephobjectstore -n openshift-storage
oc logs -n openshift-storage -l app=rook-ceph-rgw --tail=50
```

| Signal | Healthy | Warning/Critical |
|--------|---------|-----------------|
| RGW pods | All `Running` | `CrashLoopBackOff`, `Pending` |
| CephObjectStore | `Connected` / `Ready` | `Failure`, `Progressing` |

---

## 8.3 RGW user audit

```bash
# List all RGW users
oc exec -n openshift-storage $TOOLBOX -- radosgw-admin user list

# Detail a specific user (replace <uid>):
oc exec -n openshift-storage $TOOLBOX -- radosgw-admin user info --uid=<uid>
```

| Signal | Healthy | Warning/Critical |
|--------|---------|-----------------|
| Expected users | Present, not suspended | Missing user; `suspended: true` |
| Quota status | Under quota | Quota exceeded → uploads blocked |

---

## 8.4 Bucket stats and large-omap check

```bash
# List buckets
oc exec -n openshift-storage $TOOLBOX -- radosgw-admin bucket list

# Stats for a specific bucket:
oc exec -n openshift-storage $TOOLBOX -- radosgw-admin bucket stats --bucket=<bucket-name>

# Check for large omap objects (LARGE_OMAP_OBJECTS health code):
oc exec -n openshift-storage $TOOLBOX -- ceph health detail | grep -i omap
```

| Signal | Healthy | Warning/Critical |
|--------|---------|-----------------|
| `LARGE_OMAP_OBJECTS` | Absent | Present → bucket index pool performance degraded |

**If `LARGE_OMAP_OBJECTS` present:** Dynamic resharding should resolve it. Verify:
```bash
oc exec -n openshift-storage $TOOLBOX -- radosgw-admin reshard list
oc exec -n openshift-storage $TOOLBOX -- radosgw-admin reshard status --bucket=<bucket-name>
```

---

## 8.5 CephObjectStoreUser and OBC health

```bash
oc get cephobjectstoreuser -n openshift-storage
oc get obc --all-namespaces | grep -v Bound
```

| Signal | Healthy | Warning/Critical |
|--------|---------|-----------------|
| CephObjectStoreUser | All `Ready` | Any `Failed` |
| OBCs | All `Bound` | Any `Pending` |

---

## Rollup Checklist

| Check | Result (PASS/FAIL) | Notes |
|-------|--------------------|-------|
| All RGW pools present | | |
| RGW pods Running | | |
| CephObjectStore Ready | | |
| No suspended users | | |
| No quota-exceeded users | | |
| No LARGE_OMAP_OBJECTS | | |
| All OBCs Bound | | |
