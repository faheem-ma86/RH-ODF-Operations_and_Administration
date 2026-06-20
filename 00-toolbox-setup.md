# Section 00 — Toolbox Setup & Pre-Flight
# Required before running ANY Ceph commands in this runbook.

## Enable the Ceph Toolbox (if not already running)

```bash
# Check if toolbox is already running
oc get pod -n openshift-storage -l app=rook-ceph-tools

# If not present, enable it via OCSInitialization:
oc patch OCSInitialization ocsinit -n openshift-storage --type json \
  -p '[{"op":"replace","path":"/spec/enableCephTools","value":true}]'

# Wait for the pod to reach Running state:
oc wait pod -n openshift-storage -l app=rook-ceph-tools \
  --for=condition=Ready --timeout=120s
```

---

## Set the Toolbox Variable (required every shell session)

```bash
TOOLBOX=$(oc get pod -n openshift-storage \
  -l app=rook-ceph-tools \
  -o jsonpath='{.items[0].metadata.name}')
echo "Toolbox pod: $TOOLBOX"

# Sanity check — should print ceph version string:
oc exec -n openshift-storage $TOOLBOX -- ceph -v
```

---

## Pre-Flight Checks

```bash
# Confirm you are targeting the correct cluster
oc whoami
oc cluster-info | head -3

# Confirm openshift-storage namespace exists and has pods
oc get pods -n openshift-storage | wc -l

# Confirm StorageCluster exists
oc get storagecluster -n openshift-storage

# Confirm CephCluster CR exists
oc get cephcluster -n openshift-storage
```

---

## Healthy Output Examples

```
# oc get pod -l app=rook-ceph-tools -n openshift-storage
NAME                               READY   STATUS    RESTARTS   AGE
rook-ceph-tools-<hash>             1/1     Running   0          5d

# oc exec ... -- ceph -v
ceph version 17.2.x (abcdef) quincy (stable)
```

---

## Notes

- The `$TOOLBOX` variable does NOT persist between shell sessions. Re-run the export command each time.
- All Ceph commands in this runbook are prefixed with `oc exec -n openshift-storage $TOOLBOX --`
- Never run `ceph` commands directly on a storage node — always use the toolbox pod in ODF internal mode.
- Red Hat support may request `must-gather` output: `oc adm must-gather --image=registry.redhat.io/odf4/odf-must-gather-rhel9:v4.XX`
