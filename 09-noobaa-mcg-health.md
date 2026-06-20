# Section 09 — NooBaa / MultiCloud Gateway (MCG) Health

---

## 9.1 NooBaa system status

```bash
oc get noobaa -n openshift-storage

oc get noobaa noobaa -n openshift-storage \
  -o jsonpath='{.status.phase}{"\n"}'

oc describe noobaa noobaa -n openshift-storage | sed -n '/Conditions/,/Events/p'
```

| Signal | Healthy | Warning/Critical |
|--------|---------|-----------------|
| `.status.phase` | `Ready` | `Rejected`, `Configuring`, `Connecting` (stuck) |
| Conditions | `Available=True` | `Degraded=True` |

---

## 9.2 NooBaa pod health

```bash
oc get pods -n openshift-storage -l app=noobaa -o wide
oc get pods -n openshift-storage | grep noobaa
```

| Pod | Expected | Warning/Critical |
|-----|----------|-----------------|
| `noobaa-core-*` | `Running` | `CrashLoopBackOff`, `Pending` |
| `noobaa-db-pg-*` | `Running` | Not Running (DB issues cascade to all NooBaa) |
| `noobaa-endpoint-*` | `Running` | Not Running (S3 API unavailable) |
| `noobaa-operator-*` | `Running` | Not Running |

> **NooBaa DB PVC dependency:** If the NooBaa DB pod fails, all NooBaa functionality fails. Check the DB PVC health (Section 11) and storage capacity (Section 12) first.

---

## 9.3 BackingStores

```bash
oc get backingstore -n openshift-storage
oc describe backingstore -n openshift-storage
```

| Signal | Healthy | Warning/Critical |
|--------|---------|-----------------|
| All BackingStores | `Phase: Ready` | `Rejected`, `Connecting`, `Deleting` stuck |

**Default backing store:** `noobaa-default-backing-store` (PV-pool backed). If the underlying PVCs are full or CSI is unhealthy, the backing store will fail.

```bash
# Check PVCs backing the default store:
oc get pvc -n openshift-storage | grep noobaa
```

---

## 9.4 BucketClasses

```bash
oc get bucketclass -n openshift-storage
```

| Signal | Healthy | Warning/Critical |
|--------|---------|-----------------|
| All BucketClasses | `Phase: Ready` | Any not `Ready` → OBC provisioning against that class fails |

---

## 9.5 Object Bucket Claims (all namespaces)

```bash
# OBCs (application-level bucket claims)
oc get obc --all-namespaces

# OBs (bound bucket objects)
oc get ob --all-namespaces

# Non-Bound OBCs:
oc get obc --all-namespaces | grep -v Bound
```

| Signal | Healthy | Warning/Critical |
|--------|---------|-----------------|
| All OBCs | `Bound` | `Pending` |

**If an OBC is `Pending`:** Trace the issue — check its referenced BucketClass → BackingStore → NooBaa system → PVC health.

```bash
oc describe obc <obc-name> -n <namespace>
```

---

## 9.6 NooBaa S3 endpoint reachability

```bash
# Internal S3 endpoint (from within the cluster):
oc get service s3 -n openshift-storage

# Test S3 endpoint (requires AWS CLI or curl inside a debug pod):
oc run noobaa-test --image=registry.access.redhat.com/ubi9/ubi-minimal --rm -it \
  --restart=Never -- curl -sk https://s3.openshift-storage.svc:443/health
```

---

## Rollup Checklist

| Check | Result (PASS/FAIL) | Notes |
|-------|--------------------|-------|
| NooBaa phase = Ready | | |
| noobaa-core pod Running | | |
| noobaa-db-pg pod Running | | |
| noobaa-endpoint pod Running | | |
| All BackingStores Ready | | |
| All BucketClasses Ready | | |
| All OBCs Bound | | |
