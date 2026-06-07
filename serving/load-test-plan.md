# Load Test Plan — SensorGuard

## Goals

1. **RT Scorer** — confirm p95 inference latency < 10 seconds under 8 RPS burst load
   (the inference hop within the 5-minute end-to-end SLO).
2. **Batch Job** — confirm full-fleet scoring (50,000 sensors) completes within 2 hours
   under realistic Spark cluster config.
3. **Soak test** — confirm RT scorer memory and CPU remain stable over 24 hours at
   sustained 1 RPS (no memory leaks from model or Kafka consumer).

---

## Track 1: RT Scorer Load Test (k6)

### Tool: k6 (Grafana)

### Test Scenarios

#### Scenario A — Sustained baseline (15 min)
Simulates normal operating load: 50 scoring calls/minute (0.83 RPS).

```javascript
// k6 script: rt_scorer_baseline.js
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  stages: [
    { duration: '2m',  target: 1  },   // ramp up to 1 RPS
    { duration: '10m', target: 1  },   // sustained baseline
    { duration: '3m',  target: 0  },   // ramp down
  ],
  thresholds: {
    http_req_duration: ['p(95)<10000'],  // 10 s inference budget
    http_req_failed:   ['rate<0.001'],   // <0.1% errors
  },
};

const PAYLOAD = JSON.stringify(open('./fixtures/sensor-alert-request.json'));

export default function () {
  const res = http.post(
    'https://api-staging.sensorguard.internal/v1/score',
    PAYLOAD,
    {
      headers: {
        'Content-Type': 'application/json',
        Authorization: `Bearer ${__ENV.TEST_JWT}`,
      },
    }
  );
  check(res, {
    'status is 200': (r) => r.status === 200,
    'alert_fired field present': (r) => JSON.parse(r.body).alert_fired !== undefined,
    'X-Model-Version header present': (r) => r.headers['X-Model-Version'] !== undefined,
  });
  sleep(1);
}
```

#### Scenario B — Burst (5 min)
Simulates 500 critical sensors all flagging simultaneously (pathological worst case).

```javascript
export const options = {
  stages: [
    { duration: '30s', target: 8  },   // ramp to 8 RPS
    { duration: '4m',  target: 8  },   // sustained burst
    { duration: '30s', target: 0  },   // ramp down
  ],
  thresholds: {
    http_req_duration: ['p(95)<10000'],
    http_req_failed:   ['rate<0.01'],   // <1% at burst
  },
};
// (same request function as Scenario A)
```

#### Scenario C — Soak test (24 hours)
Confirms no memory leaks or Kafka consumer drift over extended operation.

```javascript
export const options = {
  stages: [
    { duration: '5m',   target: 1  },
    { duration: '23h',  target: 1  },  // 24 h soak
    { duration: '55m',  target: 0  },
  ],
  thresholds: {
    http_req_duration: ['p(95)<10000'],
    http_req_failed:   ['rate<0.001'],
  },
};
```

**Soak pass criteria:**
- No memory growth > 10% over baseline after 12 hours
- CPU utilisation remains < 60% on all 3 replicas
- No pod restarts (OOM or crash)

### Running the Test

```bash
# Install k6
brew install k6   # macOS
# or: https://k6.io/docs/getting-started/installation/

# Run baseline
k6 run -e TEST_JWT=$TEST_JWT k6/rt_scorer_baseline.js

# Run burst
k6 run -e TEST_JWT=$TEST_JWT k6/rt_scorer_burst.js

# Run soak (background)
k6 run --out influxdb=http://localhost:8086/k6 \
    -e TEST_JWT=$TEST_JWT k6/rt_scorer_soak.js
```

### Pass / Fail Criteria — RT Scorer

| Metric | Pass | Fail |
|---|---|---|
| p95 inference latency | < 10,000 ms | ≥ 10,000 ms |
| Error rate (baseline) | < 0.1% | ≥ 0.1% |
| Error rate (burst) | < 1% | ≥ 1% |
| `X-Model-Version` header present | 100% of responses | Any missing |
| Memory growth (soak, 12h) | < 10% | ≥ 10% |
| Pod restarts (soak, 24h) | 0 | ≥ 1 |

---

## Track 2: Batch Job Volumetric Test

### Tool: Airflow manual trigger + Spark metrics

The batch job is not HTTP-load-tested; it is volume-tested by running the actual Spark job
against a staging dataset that mirrors production scale.

### Test Setup

1. Provision a staging EMR cluster: `1 driver + 8 × r6g.xlarge` (identical to production)
2. Seed staging S3 with a synthetic 7-day telemetry dataset:
   - 50,000 sensors × 7 days × 144 readings/day = 50.4M rows
   - Generated via `scripts/generate_test_telemetry.py --sensors 50000 --days 7`
3. Trigger the Airflow DAG manually: `airflow dags trigger batch_score_daily`
4. Monitor via Spark UI and Prometheus

### Pass / Fail Criteria — Batch Job

| Metric | Pass | Fail |
|---|---|---|
| All 50,000 sensors scored | sensors_scored == 50,000 | sensors_scored < 50,000 |
| Completion time | ≤ 2 hours (by 04:00 UTC) | > 2 hours |
| Results written to PostgreSQL | Row count in sensor_scores == 50,000 | Any missing |
| Spark job error rate | 0 failed tasks (or < 0.1% with retries) | ≥ 0.1% failed |
| S3 read throughput | > 100 MB/s aggregate | < 100 MB/s (cluster undersized) |

### Monitoring During Test

```
Spark UI:         http://emr-master:18080
Prometheus query: sensorguard_batch_job_duration_seconds
                  sensorguard_batch_sensors_scored_total
Airflow UI:       MWAA console → DAG: batch_score_daily
```

---

## Test Environment

| Property | Value |
|---|---|
| Environment | Staging (`api-staging.sensorguard.internal`) |
| RT scorer replicas | 3 (same as production) |
| Model version | Latest `staging` alias in MLflow |
| Synthetic data | Generated by `scripts/generate_test_telemetry.py` |
| Test run frequency | Before every production promotion (in CI) |
| k6 output | InfluxDB → Grafana dashboard: "SensorGuard Load Test" |
