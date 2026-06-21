# Load Test Plan — Medical Imaging Triage Assistant

## Objectives

1. Verify p95 latency < 4 000 ms at peak load (100 studies/minute).
2. Verify the service remains within SLO error budget during a 30-minute sustained peak.
3. Validate that autoscaling triggers correctly and brings up additional GPU pods before the latency SLO is breached.
4. Confirm that CRITICAL alert dispatch stays under 60 seconds during load.

---

## Tool

**k6** (Grafana k6 v0.50+)

Chosen because it supports:
- Custom multipart/form-data request bodies (required for DICOM upload simulation)
- Thresholds that map directly to SLO values
- Real-time streaming of results to Prometheus/Grafana

---

## Test Data

- **Synthetic DICOM studies** generated with `pydicom` — real pixel data not required; conformance-valid studies with random pixel arrays.
- Study sizes: mix of 10 MB (single slice), 40 MB (4 slices), 80 MB (8 slices) — weighted 50 / 30 / 20.
- Pre-loaded to a test S3 prefix; load test fetches and re-sends them.
- **No real patient data** used in load tests.

---

## Scenarios

### Scenario 1 — Steady State (baseline)
- Duration: 10 minutes
- Arrival rate: 30 studies/minute (0.5/s)
- Endpoint: `POST /v1/studies/sync`
- Success criteria: p95 < 4 000 ms, error rate < 0.1 %

### Scenario 2 — Peak Load
- Duration: 30 minutes
- Arrival rate: ramp from 30 to 100 studies/minute over 5 minutes, hold at 100 for 20 minutes, ramp down over 5 minutes
- Endpoints: 70 % sync, 20 % async, 10 % batch (reflects expected production mix)
- Success criteria: p95 < 4 000 ms throughout, error rate < 0.1 %, autoscaler adds pods within 90 seconds of ramp start

### Scenario 3 — Spike Test
- Duration: 5 minutes
- Profile: 30 studies/minute for 2 minutes, instant spike to 120 studies/minute for 1 minute, back to 30 for 2 minutes
- Success criteria: p95 does not exceed 6 000 ms during spike (graceful degradation), recovers to < 4 000 ms within 60 seconds of spike end, no 5xx errors

### Scenario 4 — Oversized Study Rejection
- Duration: 2 minutes
- Send 10 studies exceeding 80 MB
- Success criteria: all return 413 within 2 000 ms, no 5xx, no impact on concurrent valid requests

---

## k6 Script Skeleton

```javascript
import http from 'k6/http';
import { check, sleep } from 'k6';
import { Rate, Trend } from 'k6/metrics';

const errorRate = new Rate('errors');
const latencyP95 = new Trend('latency_p95');

export const options = {
  scenarios: {
    peak_load: {
      executor: 'ramping-arrival-rate',
      startRate: 30,
      timeUnit: '1m',
      preAllocatedVUs: 20,
      maxVUs: 60,
      stages: [
        { target: 30, duration: '2m' },   // steady state
        { target: 100, duration: '5m' },  // ramp to peak
        { target: 100, duration: '20m' }, // hold peak
        { target: 30, duration: '5m' },   // ramp down
        { target: 0, duration: '3m' },    // cool down
      ],
    },
  },
  thresholds: {
    'http_req_duration{endpoint:sync}': ['p(95)<4000'],
    'http_req_duration{endpoint:sync}': ['p(99)<8000'],
    'errors': ['rate<0.001'],
  },
};

export default function () {
  // Load a synthetic DICOM study (pre-generated binary fixture)
  const dicomFile = open('./fixtures/study_40mb.dcm', 'b');

  const payload = {
    study_uid: `1.2.3.${Date.now()}.${Math.random()}`,
    requesting_user_id: 'load-test-user',
    dicom_files: http.file(dicomFile, 'study.dcm', 'application/dicom'),
  };

  const res = http.post(
    'https://triage-api-staging.internal.example.com/v1/studies/sync',
    payload,
    {
      headers: { Authorization: `Bearer ${__ENV.TEST_TOKEN}` },
      tags: { endpoint: 'sync' },
    }
  );

  check(res, {
    'status is 200': (r) => r.status === 200,
    'has X-Model-Version header': (r) => r.headers['X-Model-Version'] !== undefined,
    'urgency_score present': (r) => JSON.parse(r.body).urgency_score !== undefined,
  });

  errorRate.add(res.status >= 500);
  sleep(0.1);
}
```

---

## Pass / Fail Criteria

| Criterion | Pass threshold | Fail action |
|-----------|---------------|------------|
| p95 latency (sync) | < 4 000 ms | Block deployment |
| p99 latency (sync) | < 8 000 ms | Block deployment |
| Error rate (5xx) | < 0.1 % | Block deployment |
| Autoscale trigger time | < 90 s from ramp start | Investigate HPA config |
| CRITICAL alert latency p95 | < 60 s | Investigate alert service |
| Audit write success rate | 100 % | Block deployment (regulatory) |

---

## Environment

- Tests run against **staging**, not production.
- Staging mirrors production node types and counts.
- Test token (`TEST_TOKEN`) has the same auth scopes as a production RIS client.
- Prometheus and Grafana are live in staging; results visible on the `Load Test` dashboard in real time.