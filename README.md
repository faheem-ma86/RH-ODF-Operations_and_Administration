# Red Hat OpenShift Data Foundation — Operations & Administration
# OCP 4.20/4.21 | platform:none | UPI Bare-Metal | F5 Load Balancer | ODF Internal Mode

## Repository Structure

```
RH-ODF-Operations_and_Admin/
├── README.md                          ← this file — index and quick-start
├── 00-toolbox-setup.md                ← toolbox pod setup, pre-flight variable
├── 01-ocp-odf-operator-health.md      ← StorageCluster, CSVs, CO, CephCluster CR
├── 02-ceph-cluster-health.md          ← ceph status, health detail, versions
├── 03-mon-health.md                   ← MON quorum, mon stat, mon dump
├── 04-osd-health.md                   ← OSD stat, tree, df, device classes
├── 05-pg-health.md                    ← PG stat, dump_stuck, state histogram
├── 06-pool-health.md                  ← ceph df detail, pool ls detail, autoscale
├── 07-cephfs-mds-health.md            ← fs status, fs ls, mds stat, standby
├── 08-rgw-object-health.md            ← RGW pools, radosgw-admin, RGW pods
├── 09-noobaa-mcg-health.md            ← NooBaa, BackingStore, BucketClass, OBC
├── 10-csi-health.md                   ← CSI pods, VolumeSnapshotClass, StorageClass
├── 11-pvc-pv-health.md                ← Stuck PVCs, Released PVs, VolumeAttachments
├── 12-capacity-analysis.md            ← Raw/usable capacity, thresholds, headroom table
├── 13-slow-ops-performance.md         ← osd perf, blocked ops, crash archive
├── 14-alerts-events.md                ← PrometheusRules, active alerts, OCP events
└── HEALTH-SCORECARD.md                ← RED/YELLOW/GREEN scorecard template
```

---

## Cluster Profile

| Attribute | Value |
|-----------|-------|
| OCP Version | 4.20 / 4.21 |
| Platform | `platform: none` (UPI bare-metal) |
| ODF Mode | Internal |
| ODF Namespace | `openshift-storage` |
| Load Balancer | F5 (L4 TCP passthrough — api:6443, apps:80/443) |
| Object Storage | Ceph RGW + NooBaa (MCG) |
| Storage topology | 3 dedicated infra/storage nodes, replica-3 |

---

## Quick-Start: Full Health Check Sequence

```bash
# Step 0 — Set toolbox variable (required for all Ceph commands)
TOOLBOX=$(oc get pod -n openshift-storage -l app=rook-ceph-tools \
  -o jsonpath='{.items[0].metadata.name}')
echo "Toolbox: $TOOLBOX"

# Step 1 — Top-level OCP/ODF health
oc get storagecluster -n openshift-storage -o wide
oc get co storage
oc get cephcluster -n openshift-storage

# Step 2 — Ceph layer health
oc exec -n openshift-storage $TOOLBOX -- ceph status
oc exec -n openshift-storage $TOOLBOX -- ceph health detail

# Step 3 — Quick OSD + PG + Capacity
oc exec -n openshift-storage $TOOLBOX -- ceph osd stat
oc exec -n openshift-storage $TOOLBOX -- ceph pg stat
oc exec -n openshift-storage $TOOLBOX -- ceph df detail

# Step 4 — Any non-Bound PVCs or alerts
oc get pvc --all-namespaces | grep -Ev '\sBound\s'
oc get events -n openshift-storage --sort-by='.lastTimestamp' | tail -20
```

---

## Triage Priority (when multiple issues exist)

| Priority | Issue | Guide |
|----------|-------|-------|
| 1 (Highest) | MON quorum loss | `03-mon-health.md` |
| 2 | PG inactive / incomplete / down | `05-pg-health.md` |
| 3 | Capacity at/over full ratio | `12-capacity-analysis.md` |
| 4 | OSD down (redundancy erosion) | `04-osd-health.md` |
| 5 | MDS no-standby / RGW down | `07-cephfs-mds-health.md`, `08-rgw-object-health.md` |
| 6 | Recovering/degraded PGs | `05-pg-health.md` |
| 7 | Stale VolumeAttachments / Released PVs | `11-pvc-pv-health.md` |

---

## Color Coding Reference

| Color | Meaning |
|-------|---------|
| GREEN | Matches all healthy criteria |
| YELLOW | Degraded but data available and self-healing |
| RED | Data unavailable, redundancy lost, or capacity at full ratio |

> Any RED in Sections 1–6 or 12 = **cluster-level RED overall.**
