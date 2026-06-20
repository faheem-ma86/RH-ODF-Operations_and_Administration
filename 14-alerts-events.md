# Section 14 — Alerts & Events

---

## 14.1 PrometheusRule inventory

```bash
oc get prometheusrule -n openshift-storage
```

**Expected rules:**
```
ocs-prometheus-rules
noobaa-prometheus-rules
```

| Signal | Healthy | Warning/Critical |
|--------|---------|-----------------|
| PrometheusRules | Expected rule sets present | Missing rules = blind alerting gaps |

**If rules are missing:** Reconcile by checking the StorageCluster/ODF operator log. Missing rules usually indicate a broken operator deployment.

---

## 14.2 Active alerts (Alertmanager / Thanos)

**Method 1 — Thanos Querier (recommended):**
```bash
TOKEN=$(oc whoami -t)
THANOS=$(oc get route thanos-querier -n openshift-monitoring -o jsonpath='{.spec.host}')

curl -sk -H "Authorization: Bearer $TOKEN" \
  "https://$THANOS/api/v1/alerts" \
  | python3 -c "
import sys, json
data = json.load(sys.stdin)
alerts = data.get('data', {}).get('alerts', [])
storage_alerts = [a for a in alerts if
    'storage' in a.get('labels', {}).get('namespace', '') or
    'Ceph' in a.get('labels', {}).get('alertname', '') or
    'NooBaa' in a.get('labels', {}).get('alertname', '') or
    'ODF' in a.get('labels', {}).get('alertname', '')]
for a in storage_alerts:
    print(f\"{a['labels'].get('alertname','?')} | severity={a['labels'].get('severity','?')} | state={a['state']}\")
print(f'Total storage alerts: {len(storage_alerts)}')
"
```

**Method 2 — OCP Console:**
Navigate to: `Observe → Alerting → filter namespace = openshift-storage`

---

## 14.3 Key ODF/Ceph alert reference

| Alert Name | Severity | Meaning | Section |
|------------|----------|---------|---------|
| `CephClusterErrorState` | critical | `HEALTH_ERR` | Section 02 |
| `CephClusterWarningState` | warning | `HEALTH_WARN` | Section 02 |
| `CephClusterNearFull` | warning | Global capacity >75% | Section 12 |
| `CephClusterCriticallyFull` | critical | Global capacity >85% | Section 12 |
| `CephMonQuorumAtRisk` | critical | Only 1 MON in quorum | Section 03 |
| `CephMonQuorumLost` | critical | Quorum lost | Section 03 (EMERGENCY) |
| `CephOSDDiskNotResponding` | critical | OSD disk I/O failure | Section 04 |
| `CephOSDDiskUnavailable` | critical | OSD disk not accessible | Section 04 |
| `CephOSDNearFull` | warning | Single OSD >75% | Section 12 |
| `CephOSDFull` | critical | Single OSD >85% | Section 12 (URGENT) |
| `CephPGRepairTakingTooLong` | warning | PG repair stalled | Section 05 |
| `CephDataRecoveryTakingTooLong` | warning | Recovery stalled | Section 05 |
| `CephMGRModuleCrash` | warning | MGR module crashed | Section 02 |
| `CephMDSInsufficientStandby` | warning | No MDS standby | Section 07 |
| `CephRGWRequestsHigh` | warning | RGW request rate anomaly | Section 08 |
| `NooBaaBucketErrorState` | critical | Bucket in error | Section 09 |
| `NooBaaBackingStoreErrorState` | critical | BackingStore failed | Section 09 |
| `NooBaaNamespaceStoreErrorState` | critical | NamespaceStore failed | Section 09 |
| `ODFMirroringImageHealth` | critical | Mirroring (DR) health issue | N/A (DR config) |

---

## 14.4 Namespace events

```bash
# All events in openshift-storage sorted by time:
oc get events -n openshift-storage \
  --sort-by='.lastTimestamp' | tail -40

# Warning events only:
oc get events -n openshift-storage \
  --field-selector type=Warning \
  --sort-by='.lastTimestamp' | tail -40
```

| Event | Meaning | Section |
|-------|---------|---------|
| `FailedMount` | Volume could not be mounted | Section 10 (CSI), Section 11 |
| `FailedScheduling` | Pod could not be scheduled | Node/taint issue |
| `BackOff` | Pod restarting repeatedly | Section 01/02 |
| `OOMKilled` | Pod out of memory | Section 13 (resource limits) |
| `Unhealthy` | Liveness/readiness probe failing | Check the specific pod |

---

## 14.5 Alerting health check

```bash
# Verify Alertmanager is running:
oc get pods -n openshift-monitoring | grep alertmanager

# Verify Prometheus is scraping openshift-storage:
TOKEN=$(oc whoami -t)
THANOS=$(oc get route thanos-querier -n openshift-monitoring -o jsonpath='{.spec.host}')
curl -sk -H "Authorization: Bearer $TOKEN" \
  "https://$THANOS/api/v1/query?query=ceph_health_status" | python3 -c \
  "import sys,json; d=json.load(sys.stdin); print('ceph_health_status metric present:', len(d.get('data',{}).get('result',[])) > 0)"
```

---

## Rollup Checklist

| Check | Result (PASS/FAIL) | Notes |
|-------|--------------------|-------|
| PrometheusRules present | | |
| Zero critical storage alerts firing | | |
| Zero warning storage alerts firing | | |
| No Warning events in last 1 hour | | |
| Alertmanager running | | |
| ceph_health_status metric reachable | | |
