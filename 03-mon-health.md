# Section 03 — MON (Monitor) Health

## Pre-requisite
```bash
TOOLBOX=$(oc get pod -n openshift-storage -l app=rook-ceph-tools \
  -o jsonpath='{.items[0].metadata.name}')
```

> MON quorum loss = **cluster freeze** (all I/O halts). This is the highest-severity failure mode.
> With 3 MONs you tolerate exactly ONE loss. Loss of a second MON = quorum loss.

---

## 3.1 ceph mon stat

```bash
oc exec -n openshift-storage $TOOLBOX -- ceph mon stat
```

| Signal | Healthy | Warning/Critical |
|--------|---------|-----------------|
| MON count in quorum | `3 mons ... quorum 0,1,2 (a,b,c)` | Fewer than 3; any MON outside quorum |

**If unhealthy:** Check the out-of-quorum MON pod (3.4) and NTP/clock skew (3.5).

---

## 3.2 ceph mon dump

```bash
oc exec -n openshift-storage $TOOLBOX -- ceph mon dump
```

**What it shows:** MON map — members, IP addresses, min_mon_release, CRUSH features.

| Signal | Healthy | Warning/Critical |
|--------|---------|-----------------|
| Member list | All expected MONs with correct service IPs | Missing member, stale/duplicate map entry, unexpected IP after node rebuild |
| `min_mon_release` | Consistent with ODF version | Mixed releases = stalled upgrade |

**If unhealthy:** Stale member after a node replacement → let Rook reconcile. Do NOT manually run `ceph mon rm` in ODF without Red Hat support direction.

---

## 3.3 ceph quorum_status (formatted)

```bash
oc exec -n openshift-storage $TOOLBOX -- ceph quorum_status -f json-pretty
```

**What it shows:** Live quorum leader, member list, and per-MON detail in JSON.

| Signal | Healthy | Warning/Critical |
|--------|---------|-----------------|
| `quorum_names` | Lists all 3 MONs | Partial list; flapping `quorum_leader_name` |

**If unhealthy — leader flapping:** Check network latency and clock skew between infra nodes. On vSphere, DRS live migrations can introduce transient latency spikes. Verify chrony/NTP sync on all storage nodes.

---

## 3.4 MON pod health in OCP

```bash
oc get pods -n openshift-storage -l app=rook-ceph-mon -o wide
oc logs -n openshift-storage -l app=rook-ceph-mon --tail=50
```

| Signal | Healthy | Warning/Critical |
|--------|---------|-----------------|
| All MON pods | `Running 1/1` | `CrashLoopBackOff`, `Pending`, `Error` |
| Pod distribution | One per storage node (different node names) | Two MON pods on same node = false failure-domain protection |

---

## 3.5 Clock skew check (MON_CLOCK_SKEW)

```bash
# Check chrony status on infra/storage nodes
for node in $(oc get nodes -l cluster.ocs.openshift.io/openshift-storage='' -o name); do
  echo "=== $node ===";
  oc debug $node -- chroot /host chronyc tracking 2>/dev/null | grep -E 'System time|Last offset|RMS offset' || true
done
```

| Signal | Healthy | Warning/Critical |
|--------|---------|-----------------|
| System clock offset | < 50ms from NTP | > 50ms triggers `MON_CLOCK_SKEW`; >500ms can break quorum |

**If unhealthy:** Verify NTP server reachability from all storage nodes. On platform:none, NTP configuration is in the MachineConfig — do not manually edit `/etc/chrony.conf` on RHCOS nodes.

---

## 3.6 Anti-Affinity Validation

```bash
# Confirm MON pods are on different nodes
oc get pods -n openshift-storage -l app=rook-ceph-mon \
  -o custom-columns='NAME:.metadata.name,NODE:.spec.nodeName'
```

Each MON pod must be on a **different physical node**. On vSphere/bare-metal, also confirm those nodes are on different physical hosts (or at minimum different failure domains).

---

## Rollup Checklist

| Check | Result (PASS/FAIL) | Notes |
|-------|--------------------|-------|
| 3/3 MONs in quorum | | |
| All MON pods Running | | |
| MON pods on distinct nodes | | |
| Clock skew < 50ms | | |
| mon dump shows correct IPs | | |
