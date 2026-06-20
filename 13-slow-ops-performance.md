# Section 13 — Slow Ops & Performance

## Pre-requisite
```bash
TOOLBOX=$(oc get pod -n openshift-storage -l app=rook-ceph-tools \
  -o jsonpath='{.items[0].metadata.name}')
```

---

## 13.1 ceph osd perf (per-OSD latency)

```bash
oc exec -n openshift-storage $TOOLBOX -- ceph osd perf
```

**What it shows:** Per-OSD commit latency and apply latency in milliseconds.

| Signal | Healthy | Warning/Critical |
|--------|---------|-----------------|
| Latency | Uniform, single-digit to low-tens ms (SSD) | One OSD far above peers → slow/failing disk |

**If one OSD has high latency:**
```bash
# Identify which node/disk:
oc exec -n openshift-storage $TOOLBOX -- ceph osd find <osd-id>
oc get pods -n openshift-storage -l ceph-osd-id=<osd-id> -o wide
```
On vSphere: check the underlying VMDK datastore for contention or disk health alerts.

---

## 13.2 Slow requests / blocked ops

```bash
# Health codes related to slow ops:
oc exec -n openshift-storage $TOOLBOX -- ceph health detail | grep -Ei 'slow|blocked|SLOW_OPS'

# Check for blocked requests cluster-wide:
oc exec -n openshift-storage $TOOLBOX -- ceph osd dump | grep -i blocked
```

| Signal | Healthy | Warning/Critical |
|--------|---------|-----------------|
| `SLOW_OPS` | Absent | Present → disk I/O, network, or overload |
| Blocked requests | None | Any blocked → investigate the OSD |

**Persistent slow ops on one OSD → suspect that disk.**
**Cluster-wide slow ops → check network between storage nodes and overall CPU/memory load.**

```bash
# Dump blocked ops for a specific OSD (run inside the OSD pod):
OSD_POD=$(oc get pods -n openshift-storage -l ceph-osd-id=<osd-id> \
  -o jsonpath='{.items[0].metadata.name}')
oc exec -n openshift-storage $OSD_POD -- ceph daemon osd.<id> dump_blocked_ops 2>/dev/null | head -40
```

---

## 13.3 Crash archive

```bash
# List all crashes:
oc exec -n openshift-storage $TOOLBOX -- ceph crash ls

# List new (unarchived) crashes:
oc exec -n openshift-storage $TOOLBOX -- ceph crash ls-new

# Detail for a specific crash:
# oc exec -n openshift-storage $TOOLBOX -- ceph crash info <crash-id>

# Archive after investigation (clears RECENT_CRASH HEALTH_WARN):
# oc exec -n openshift-storage $TOOLBOX -- ceph crash archive-all
```

| Signal | Healthy | Warning/Critical |
|--------|---------|-----------------|
| `ceph crash ls-new` | Empty | Any entries → `RECENT_CRASH` HEALTH_WARN |
| Crash pattern | No recurring crashes | Same daemon crashing repeatedly = disk/memory failure |

**WARNING:** Only run `ceph crash archive-all` after you understand and have mitigated the cause. Archiving a recurring crash without fix masks the problem.

---

## 13.4 Recent cluster log events

```bash
oc exec -n openshift-storage $TOOLBOX -- ceph log last 200
```

Look for:
- Repeated `slow request` entries
- OSD `wrongly marked down` messages (spurious network flaps)
- `failed to read magic` (disk I/O errors)
- MON election storms

---

## 13.5 Node-level resource pressure

```bash
# Nodes with storage role — check conditions:
oc get nodes -l cluster.ocs.openshift.io/openshift-storage='' \
  -o custom-columns='NAME:.metadata.name,STATUS:.status.conditions[-1].type,REASON:.status.conditions[-1].reason'

# Any node with MemoryPressure, DiskPressure, or PIDPressure:
oc get nodes -l cluster.ocs.openshift.io/openshift-storage='' \
  -o json | python3 -c "
import sys, json
nodes = json.load(sys.stdin)['items']
for n in nodes:
    name = n['metadata']['name']
    for c in n['status']['conditions']:
        if c['type'] in ['MemoryPressure','DiskPressure','PIDPressure'] and c['status'] == 'True':
            print(f'{name}: {c[\"type\"]} = {c[\"status\"]} ({c[\"reason\"]})')
"
```

---

## 13.6 OSD journal / WAL / DB device saturation

```bash
# Check OSD metadata device (WAL/DB) stats if using dedicated devices:
oc exec -n openshift-storage $TOOLBOX -- bash -c \
  "for osd in \$(ceph osd ls); do ceph daemon osd.\$osd perf dump 2>/dev/null | \
   python3 -c \"import sys,json; d=json.load(sys.stdin); \
   print(f'osd.\$osd WAL_write_latency={d.get(\\\"bluestore\\\",{}).get(\\\"kv_flush_lat\\\",{}).get(\\\"avgcount\\\",\\\"N/A\\\")}')\" 2>/dev/null; done" 2>/dev/null | head -20
```

---

## Rollup Checklist

| Check | Result (PASS/FAIL) | Notes |
|-------|--------------------|-------|
| No SLOW_OPS health code | | |
| OSD latencies balanced and low | | |
| No new crashes (crash ls-new empty) | | |
| No recurring crash pattern | | |
| No storage nodes with MemoryPressure | | |
| No storage nodes with DiskPressure | | |
