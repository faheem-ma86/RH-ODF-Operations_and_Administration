# Section 11 — PVC / PV Health & VolumeAttachment Audit

---

## 11.1 Stuck / Pending / Lost PVCs (all namespaces)

```bash
# All PVCs not in Bound state:
oc get pvc --all-namespaces | grep -Ev '\sBound\s'

# Equivalent using field-selector:
oc get pvc --all-namespaces --field-selector=status.phase!=Bound
```

| State | Meaning | Section to Consult |
|-------|---------|-------------------|
| `Pending` | Provisioning has not completed | Section 10 (CSI), Section 12 (capacity) |
| `Lost` | Underlying PV is gone | Investigate PV — possible data loss |
| `Terminating` (stuck) | Finalizer not removed | See 11.4 below |

**For a Pending PVC:**
```bash
oc describe pvc <pvc-name> -n <namespace>
# Read the Events section — it will show the CSI error
```

---

## 11.2 Released / Failed / Stuck PVs

```bash
# All PVs not in Bound state:
oc get pv | grep -Ev '\sBound\s'

# Released PVs specifically:
oc get pv --field-selector=status.phase=Released

# Failed PVs:
oc get pv --field-selector=status.phase=Failed
```

| State | Meaning | Action |
|-------|---------|--------|
| `Released` (Retain policy) | PV is free but holds data — not auto-recycled | Reclaim deliberately after verifying no consumer |
| `Released` (Delete policy) | Should have been deleted; stuck → check finalizers | Remove stale finalizer after verifying RBD image gone |
| `Failed` | PV is in an error state | Investigate; may require manual cleanup |

**Accumulating Released PVs = orphaned RBD images consuming pool capacity.** Audit regularly.

---

## 11.3 VolumeAttachment objects (Multi-Attach audit)

```bash
# All VolumeAttachments:
oc get volumeattachment \
  -o custom-columns='NAME:.metadata.name,ATTACHED:.status.attached,NODE:.spec.nodeName,PV:.spec.source.persistentVolumeName'

# Find any NOT attached=true (potentially stale):
oc get volumeattachment | grep -v true

# VolumeAttachments for Ceph-backed volumes:
oc get volumeattachment \
  -o json | python3 -c "
import sys, json
vas = json.load(sys.stdin)['items']
for va in vas:
    pv = va['spec']['source'].get('persistentVolumeName','')
    node = va['spec']['nodeName']
    att = va['status'].get('attached', False)
    print(f'{va[\"metadata\"][\"name\"]} | attached={att} | node={node} | pv={pv}')
"
```

| Signal | Healthy | Warning/Critical |
|--------|---------|-----------------|
| `attached` | `true` for each VA | `false` or missing (stale VA) |
| VA per RWO PV | Exactly 1 | 2 VAs for one RWO PV = Multi-Attach error |

---

## 11.4 Stuck Terminating PVCs — safe cleanup

> **WARNING:** This sequence must be followed carefully. Forcibly removing finalizers before verifying the RBD image is truly gone can cause silent data loss.

```bash
# Step 1: Identify the stuck PVC
oc get pvc <pvc-name> -n <namespace> -o yaml | grep -A5 finalizers

# Step 2: Get the PV name
PV_NAME=$(oc get pvc <pvc-name> -n <namespace> -o jsonpath='{.spec.volumeName}')
echo $PV_NAME

# Step 3: Get the CSI VolumeHandle (identifies the RBD image)
VOLUME_HANDLE=$(oc get pv $PV_NAME -o jsonpath='{.spec.csi.volumeHandle}')
echo $VOLUME_HANDLE
# Format: <pool>/<image-id>

# Step 4: Identify the pool and image
POOL=$(echo $VOLUME_HANDLE | cut -d'/' -f1 | cut -d'-' -f1)
IMAGE=$(echo $VOLUME_HANDLE | cut -d'/' -f2)
echo "Pool: $POOL | Image: $IMAGE"

# Step 5: Verify the RBD image exists in Ceph
TOOLBOX=$(oc get pod -n openshift-storage -l app=rook-ceph-tools \
  -o jsonpath='{.items[0].metadata.name}')
oc exec -n openshift-storage $TOOLBOX -- rbd ls $POOL | grep $IMAGE

# Step 6: Check for active mappings
oc exec -n openshift-storage $TOOLBOX -- rbd status $POOL/$IMAGE

# Step 7: Check for snapshots
oc exec -n openshift-storage $TOOLBOX -- rbd snap ls $POOL/$IMAGE

# Step 8: Confirm no VolumeAttachment references this PV
oc get volumeattachment | grep $PV_NAME

# Step 9: Confirm no pod is currently using the PVC
oc get pods --all-namespaces -o json | python3 -c "
import sys, json
pods = json.load(sys.stdin)['items']
target = '<pvc-name>'
for p in pods:
    for v in p['spec'].get('volumes', []):
        pvc = v.get('persistentVolumeClaim', {}).get('claimName', '')
        if pvc == target:
            print(f'{p[\"metadata\"][\"namespace\"]}/{p[\"metadata\"][\"name\"]}')
"

# Step 10 (ONLY if Steps 6-9 confirmed no active consumer):
# Remove the kubernetes.io/pvc-protection finalizer
oc patch pvc <pvc-name> -n <namespace> \
  -p '{"metadata":{"finalizers":null}}'
```

---

## 11.5 Stale VolumeAttachment cleanup (Multi-Attach resolution)

> **DESTRUCTIVE if done prematurely.** Only proceed after confirming the old node is truly offline and the pod has rescheduled (or been deleted).

```bash
# Confirm the node is NotReady or gone:
oc get node <old-node-name>

# Confirm the pod has rescheduled:
oc get pod <pod-name> -n <namespace> -o wide

# Delete the stale VolumeAttachment:
oc delete volumeattachment <va-name>
```

---

## Rollup Checklist

| Check | Result (PASS/FAIL) | Notes |
|-------|--------------------|-------|
| Zero non-Bound PVCs | | |
| Zero Released/Failed PVs | | |
| No stale VolumeAttachments | | |
| No Multi-Attach (duplicate VAs per RWO PV) | | |
| No PVCs stuck Terminating | | |
