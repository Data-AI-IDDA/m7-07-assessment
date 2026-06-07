# Load Test Plan — Medical-Imaging Triage Assistant

## Objectives

1. Verify p95 latency ≤ 4,000 ms at peak load (100 studies/min)
2. Confirm 2 Triton replicas can sustain peak without autoscaling
3. Verify autoscale correctly triggers at 70% GPU utilisation when load doubles
4. Validate graceful degradation (202 fallback) when Triton queue is saturated
5. Confirm no audit record gaps under high load (audit completeness SLO)

## Tool

**k6** (Grafana Labs) — load generator running inside EKS, same VPC as the API.

Running in-VPC eliminates public internet latency variance and simulates how hospital RIS systems connect.

## Test Dataset

- 200 representative DICOM studies pre-uploaded to S3 (`s3://xray-triage-load-test-eu-west-1/`)
- Studies are de-identified (no PHI) and drawn from the public NIH ChestX-ray14 dataset
- Size distribution: 10% under 10 MB, 70% 30–60 MB, 20% 60–80 MB (matches production profile)
- Study IDs stored in `load-test/study_ids.csv`; k6 script iterates this list

## Test Scenarios

### Scenario 1: Baseline Smoke Test

**Purpose:** Sanity check before heavier tests.  
**Duration:** 5 minutes  
**Load:** 5 studies/min (constant)  
**Pass criteria:**
- p95 latency < 2,000 ms (well within budget)
- Error rate < 0.1%
- All responses have `X-Model-Version: 1.0.0`

```js
// k6 snippet
export const options = {
  scenarios: {
    smoke: {
      executor: 'constant-arrival-rate',
      rate: 5,
      timeUnit: '1m',
      duration: '5m',
      preAllocatedVUs: 5,
    },
  },
  thresholds: {
    http_req_duration: ['p(95)<2000'],
    http_req_failed: ['rate<0.001'],
  },
};
```

### Scenario 2: Average Load (Steady State)

**Purpose:** Verify SLOs at normal operating load.  
**Duration:** 30 minutes  
**Load:** 30 studies/min (0.50 RPS, constant)  
**Pass criteria:**
- p95 latency ≤ 4,000 ms
- p99 latency ≤ 8,000 ms
- Availability ≥ 99.9%
- Audit completeness 100% (reconciliation job confirms after test)

### Scenario 3: Peak Load

**Purpose:** Validate capacity plan replica math at peak.  
**Duration:** 15 minutes  
**Load:** 100 studies/min (1.67 RPS, constant)  
**Pass criteria:**
- p95 latency ≤ 4,000 ms
- p99 latency ≤ 8,000 ms
- GPU utilisation per replica < 90% (DCGM metric)
- No autoscale triggered (2 replicas sufficient)
- Availability ≥ 99.9%

### Scenario 4: Spike Test (Autoscale Validation)

**Purpose:** Confirm HPA scales to 3–4 replicas when load exceeds single-replica capacity.  
**Duration:** 20 minutes  
**Load profile:**
- 0–5 min: 30 studies/min (warm-up)
- 5–15 min: 250 studies/min (2.5× peak — forces GPU > 70%)
- 15–20 min: 30 studies/min (cool-down, observe scale-in)

**Pass criteria:**
- HPA scales from 2 → 3 (or 4) replicas within 3 minutes of spike start
- No requests dropped during scale-out (Kafka buffer absorbs burst)
- p95 latency ≤ 6,000 ms during spike (relaxed — spike is beyond SLO design point)
- Scale-in occurs within 10 minutes of cool-down (min replicas: 2)

### Scenario 5: Soak Test

**Purpose:** Detect memory leaks, Triton model drift, S3 connection pool exhaustion over time.  
**Duration:** 4 hours  
**Load:** 30 studies/min (average load)  
**Pass criteria:**
- p95 latency does not increase by more than 10% from hour 1 to hour 4
- Triton worker pod memory growth < 5% over 4 hours
- No pod restarts
- Audit completeness 100%

## Metrics to Collect

| Metric | Source | Alert Threshold |
|--------|--------|-----------------|
| p95 / p99 request latency | k6 + ALB CloudWatch | > 4,000 ms / > 8,000 ms |
| Error rate (5xx) | k6 + ALB | > 0.1% |
| GPU utilisation | DCGM Exporter → CloudWatch | > 90% |
| Kafka consumer lag | MSK CloudWatch | > 500 messages |
| RDS write latency | CloudWatch RDS | > 50 ms p95 |
| Triton queue depth | Triton metrics `/metrics` | > 20 queued requests |
| X-Model-Version header | k6 custom check | Any value ≠ "1.0.0" |

## Pre-Test Checklist

- [ ] Load test S3 bucket populated with 200 de-identified studies
- [ ] Triton replicas at baseline (2), autoscale enabled
- [ ] MLflow Production model version = `1.0.0`
- [ ] CloudWatch dashboard open (GPU util, latency, error rate)
- [ ] PagerDuty silenced for load test window (except `XrayTriageModelVersionMismatch`)
- [ ] Reconciliation job will run at end of soak test to verify audit completeness

## Post-Test Analysis

After each scenario, confirm:

1. `k6` HTML report exported to `load-test-results/scenario-{N}-{date}.html`
2. Audit reconciliation: `SELECT COUNT(*) FROM audit_records WHERE created_at > <test_start>` matches Kafka event count
3. GPU utilisation graph reviewed for thermal throttling
4. `X-Model-Version` consistency check: all responses must carry `1.0.0` (caught by `XrayTriageModelVersionMismatch` alert if not)
