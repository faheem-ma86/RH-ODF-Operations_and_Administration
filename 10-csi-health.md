# Section 10 — CSI Driver Health

---

## 10.1 CSI provisioner and plugin pods

```bash
# All CSI-related pods:
oc get pods -n openshift-storage | grep -Ei 'csi-(rbd|cephfs)'

# Filtered by label:
oc get pods -n openshift-storage \
  -l 'app in (csi-rbdplugin,csi-rbdplugin-provisioner,csi-cephfsplugin,csi-cephfsplugin-provisioner)' \
  -o wide
```

| Component | Type | Expected State | Critical Failure |
|-----------|------|---------------|-----------------|
| `csi-rbdplugin-provisioner` | Deployment (2 replicas) | All containers `Ready` | PVC provisioning for RBD blocked |
| `csi-cephfsplugin-provisioner` | Deployment (2 replicas) | All containers `Ready` | PVC provisioning for CephFS blocked |
| `csi-rbdplugin` | DaemonSet (1 per node) | Running on all applicable nodes | Mount failures on missing nodes |
| `csi-cephfsplugin` | DaemonSet (1 per node) | Running on all applicable nodes | Mount failures on missing nodes |

**If DaemonSet pods are missing on a node:**
```bash
# Check node taints vs DaemonSet tolerations:
oc get ds csi-rbdplugin -n openshift-storage -o jsonpath='{.spec.template.spec.tolerations}'
oc describe node <node-name> | grep -A10 Taints
```

**If provisioner is CrashLoopBackOff:**
```bash
# Check the csi-provisioner container specifically:
oc logs -n openshift-storage deploy/csi-rbdplugin-provisioner -c csi-provisioner --tail=100
oc logs -n openshift-storage deploy/csi-rbdplugin-provisioner -c csi-rbdplugin --tail=100
```

---

## 10.2 VolumeSnapshotClass

```bash
oc get volumesnapshotclass

oc get volumesnapshotclass \
  -o custom-columns='NAME:.metadata.name,DRIVER:.driver,DELETIONPOLICY:.deletionPolicy'
```

| Signal | Healthy | Warning/Critical |
|--------|---------|-----------------|
| RBD snapshot class | Present, driver = `openshift-storage.rbd.csi.ceph.com` | Missing → RBD snapshots fail |
| CephFS snapshot class | Present, driver = `openshift-storage.cephfs.csi.ceph.com` | Missing → CephFS snapshots fail |
| DeletionPolicy | `Delete` (default) or `Retain` per your policy | Wrong policy → orphaned snapshots |

**If missing:** Check StorageCluster CR — the operator renders these. Inspect the rook-ceph-operator log for render errors.

---

## 10.3 StorageClass definitions

```bash
oc get storageclass

oc get storageclass \
  -o custom-columns='NAME:.metadata.name,PROV:.provisioner,RECLAIM:.reclaimPolicy,BIND:.volumeBindingMode,DEFAULT:.metadata.annotations.storageclass\.kubernetes\.io/is-default-class'
```

**Expected StorageClasses:**

| StorageClass | Provisioner | Reclaim | Default? |
|--------------|-------------|---------|---------|
| `ocs-storagecluster-ceph-rbd` | `openshift-storage.rbd.csi.ceph.com` | `Delete` | Usually yes |
| `ocs-storagecluster-cephfs` | `openshift-storage.cephfs.csi.ceph.com` | `Delete` | No |
| `ocs-storagecluster-ceph-rgw` | `openshift-storage.ceph.rook.io/bucket` | `Delete` | No |
| `openshift-storage.noobaa.io` | `openshift-storage.noobaa.io/obc` | `Delete` | No |

| Signal | Healthy | Warning/Critical |
|--------|---------|-----------------|
| Default SC | Exactly ONE default | Zero or multiple defaults → non-deterministic PVC binding |
| Provisioner | Correct ODF CSI driver | Wrong or legacy provisioner string |
| ReclaimPolicy | `Delete` (unless you intentionally use `Retain`) | Unexpected `Retain` accumulating orphans |

**Fix multiple default StorageClasses:**
```bash
# Remove default annotation from the unwanted one:
oc patch storageclass <sc-name> \
  -p '{"metadata":{"annotations":{"storageclass.kubernetes.io/is-default-class":"false"}}}'
```

---

## 10.4 CSI driver registration

```bash
oc get csidriver | grep -Ei 'ceph|noobaa'
```

Expected:
```
openshift-storage.cephfs.csi.ceph.com
openshift-storage.rbd.csi.ceph.com
openshift-storage.ceph.rook.io
openshift-storage.noobaa.io
```

---

## Rollup Checklist

| Check | Result (PASS/FAIL) | Notes |
|-------|--------------------|-------|
| RBD provisioner pods Running | | |
| CephFS provisioner pods Running | | |
| RBD plugin DaemonSet complete | | |
| CephFS plugin DaemonSet complete | | |
| RBD VolumeSnapshotClass present | | |
| CephFS VolumeSnapshotClass present | | |
| Exactly one default StorageClass | | |
| All expected CSI drivers registered | | |
