# Section 01 — OCP/ODF Operator Health

## 1.1 StorageCluster CR Status

```bash
oc get storagecluster -n openshift-storage -o wide

oc get storagecluster ocs-storagecluster -n openshift-storage \
  -o jsonpath='{.status.phase}{"\n"}'

oc describe storagecluster ocs-storagecluster -n openshift-storage \
  | sed -n '/Conditions/,/Events/p'
```

| Signal | Healthy | Warning/Critical |
|--------|---------|-----------------|
| `.status.phase` | `Ready` | `Progressing` (sustained), `Error` |
| Conditions | `Available=True`, `Progressing=False`, `Degraded=False`, `ReconcileComplete=True` | `Degraded=True` |

**If unhealthy:** Drill into CephCluster CR (Section 1.4) and operator logs (Section 1.2).
Do NOT manually edit the StorageCluster CR to force `Ready` — it is operator-managed.

---

## 1.2 ODF Operator Pod Health

```bash
# Check installed CSVs (ClusterServiceVersions)
oc get csv -n openshift-storage | grep -Ei 'odf|ocs|rook|mcg|noobaa'

# Show any pods NOT in Running or Completed state
oc get pods -n openshift-storage -o wide | grep -Ev 'Running|Completed'

# Check the Rook-Ceph operator pod specifically
oc get pods -n openshift-storage -l app=rook-ceph-operator -o wide

# Tail operator logs for reconcile errors
oc logs -n openshift-storage -l app=rook-ceph-operator --tail=100
```

| Signal | Healthy | Warning/Critical |
|--------|---------|-----------------|
| CSV state | All `Succeeded` | `Installing`, `Failed` |
| Pod states | All `Running` or `Completed` | `CrashLoopBackOff`, `Pending`, `ImagePullBackOff`, `Init:Error` |

**If unhealthy:**
- `oc describe pod <pod-name> -n openshift-storage` → check Events section
- `Pending` on infra nodes → verify taints/tolerations and node `Ready` status
- `CrashLoopBackOff` → check logs and the rook-ceph-operator log for reconcile errors

---

## 1.3 Cluster Operator (CO) Status

```bash
# Storage CO specifically
oc get co storage

# All COs — highlight any that are not True/False/False
oc get co | grep -Ev 'True\s+False\s+False'
```

| Signal | Healthy | Warning/Critical |
|--------|---------|-----------------|
| `storage` CO | `AVAILABLE=True PROGRESSING=False DEGRADED=False` | `DEGRADED=True`, stuck `PROGRESSING=True` |

**If unhealthy:** `oc describe co storage` → read the `Message` field; correlate with CSI pods (Section 10).

---

## 1.4 CephCluster CR Conditions

```bash
# Phase and rolled-up Ceph health
oc get cephcluster -n openshift-storage

oc get cephcluster ocs-storagecluster-cephcluster -n openshift-storage \
  -o jsonpath='{.status.phase}{" | health="}{.status.ceph.health}{"\n"}'

# Conditions detail
oc describe cephcluster -n openshift-storage | sed -n '/Conditions/,/Events/p'
```

| Signal | Healthy | Warning/Critical |
|--------|---------|-----------------|
| `.status.phase` | `Ready` | `Progressing`, `Failure` |
| `.status.ceph.health` | `HEALTH_OK` | `HEALTH_WARN`, `HEALTH_ERR` |

**If unhealthy:** This bridges into the Ceph daemon layer — proceed to Section 02 (ceph health detail).

---

## Rollup Checklist

| Check | Result (PASS/FAIL) | Notes |
|-------|--------------------|-------|
| StorageCluster phase = Ready | | |
| All CSVs = Succeeded | | |
| No pods outside Running/Completed | | |
| CO storage AVAILABLE=True | | |
| CephCluster phase = Ready | | |
| CephCluster health = HEALTH_OK | | |
