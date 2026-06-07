# Load Test Plan — Retail Recommendation Service

## Objectives

1. Confirm that 4 replicas sustain 300 RPS with p95 latency ≤ 120 ms (SLO baseline).
2. Confirm that 10 replicas sustain 800 RPS with p95 latency ≤ 120 ms (peak target).
3. Confirm that HPA scales from 4 → 10 replicas within 5 minutes of traffic onset.
4. Identify the breaking point (RPS at which p95 > 120 ms or error rate > 1 %).
5. Confirm Redis embedding cache degrades gracefully (cold cache scenario).

## Tooling

- **Load generator:** [k6](https://k6.io) v0.50+
- **Metrics collection:** k6 → InfluxDB → Grafana dashboard
- **Environment:** Staging cluster (identical pod specs to production, scaled to 4–16 replicas)
- **Baseline traffic:** Real user_id samples from the last 7 days (anonymised), seeded into Redis before test

## Test Scenarios

### Scenario 1 — Sustained Baseline (smoke test)

| Parameter | Value |
|---|---|
| Duration | 10 min |
| VUs | 50 |
| Target RPS | 300 |
| Replicas | 4 (min, no scale-out) |
| Pass criteria | p95 ≤ 120 ms, error rate < 0.1 % |

```javascript
import http from "k6/http";
import { check, sleep } from "k6";

export const options = {
  stages: [
    { duration: "2m", target: 50 },
    { duration: "6m", target: 50 },
    { duration: "2m", target: 0 },
  ],
  thresholds: {
    http_req_duration: ["p(95)<120"],
    http_req_failed: ["rate<0.001"],
  },
};

const USERS = JSON.parse(open("./data/sample_users.json"));

export default function () {
  const user = USERS[Math.floor(Math.random() * USERS.length)];
  const payload = JSON.stringify({
    user_id: user.id,
    context: { surface: "home_screen", platform: "ios", timestamp_utc: new Date().toISOString() },
    num_results: 20,
  });
  const res = http.post("https://api.staging.internal/v1/recommend", payload, {
    headers: { "Content-Type": "application/json", "X-Request-ID": `load-test-${__VU}-${__ITER}` },
  });
  check(res, {
    "status 200": (r) => r.status === 200,
    "has model_version header": (r) => r.headers["X-Model-Version"] !== undefined,
  });
  sleep(0.1);
}
```

### Scenario 2 — Peak Load with HPA

| Parameter | Value |
|---|---|
| Duration | 20 min |
| VUs ramp | 50 → 200 over 5 min, hold 10 min, ramp down 5 min |
| Target RPS | 800 at peak |
| Expected replicas | 4 → 10 via HPA |
| Pass criteria | p95 ≤ 120 ms, error rate < 0.1 %, all HPA replicas ready within 5 min of peak onset |

```javascript
export const options = {
  stages: [
    { duration: "5m", target: 200 },
    { duration: "10m", target: 200 },
    { duration: "5m", target: 0 },
  ],
  thresholds: {
    http_req_duration: ["p(95)<120"],
    http_req_failed: ["rate<0.001"],
  },
};
```

### Scenario 3 — Burst / Breaking Point

| Parameter | Value |
|---|---|
| Duration | 15 min |
| VUs ramp | 50 → 400 (step +50 every 2 min) |
| Max RPS | ~1,600 (burst ceiling) |
| Replicas | 4 → 16 (HPA max) |
| Pass criteria | Record RPS at which p95 first exceeds 120 ms (the "cliff") |
| Expected cliff | ~1,200 RPS (16 replicas × 80 RPS / pod × 0.9 headroom) |

### Scenario 4 — Cold Cache (Redis Miss)

| Parameter | Value |
|---|---|
| Duration | 5 min |
| VUs | 50 |
| Setup | Flush Redis before test; all requests are cache misses |
| Pass criteria | Service falls back to cold-start path; p95 ≤ 30 ms (fallback SLA); error rate < 0.1 % |
| Purpose | Verify that a Redis outage does not cause inference pod failures |

### Scenario 5 — Cold-Start Users

| Parameter | Value |
|---|---|
| Duration | 5 min |
| VUs | 50 |
| Setup | All user_ids are synthetic (not in Redis) |
| Pass criteria | 100 % of responses have `reason_code: cold_start_popular` or `serving_variant: fallback`; p95 ≤ 30 ms |

## Data Preparation

```bash
python scripts/sample_test_users.py \
  --source s3://data-lake/events/dt=2026-06-06/ \
  --count 100000 \
  --anonymise \
  --output tests/load/data/sample_users.json

python scripts/seed_redis.py \
  --users tests/load/data/sample_users.json \
  --redis-url redis://staging-redis:6379
```

## Metrics to Collect

| Metric | Source | Alert Threshold |
|---|---|---|
| `http_req_duration` p50, p95, p99 | k6 | p95 > 120 ms = fail |
| `http_req_failed` | k6 | rate > 0.001 = fail |
| `recommendation_service_cpu_utilization` | Prometheus | > 80 % = investigate |
| `redis_hit_rate` | Prometheus (`redis_keyspace_hits_total`) | < 0.90 = investigate |
| HPA `currentReplicas` vs `desiredReplicas` | Kubernetes metrics | lag > 5 min = investigate |
| `X-Model-Version` header consistency | k6 custom check | mismatch across replicas = fail |

## Pass / Fail Criteria Summary

| Scenario | Primary Pass Condition | Secondary Condition |
|---|---|---|
| 1 — Baseline | p95 ≤ 120 ms | error rate < 0.1 % |
| 2 — Peak + HPA | p95 ≤ 120 ms, HPA converges ≤ 5 min | All 10 replicas serving same model version |
| 3 — Burst | Record cliff; no hard failure below 1,200 RPS | Error rate < 1 % up to cliff |
| 4 — Cold Cache | p95 ≤ 30 ms (fallback path) | No 5xx responses |
| 5 — Cold-Start | 100 % fallback variant, p95 ≤ 30 ms | Correct `reason_code` in all responses |

## Execution Checklist

- [ ] Staging cluster reset to 4 replicas.
- [ ] Redis seeded with 100k user embeddings.
- [ ] Prometheus scraping staging namespace.
- [ ] k6 dashboard connected to InfluxDB.
- [ ] Notify #ml-platform-team that staging is under load.
- [ ] Run Scenario 1 → review results → proceed only if passing.
- [ ] Run Scenario 2 → confirm HPA behaviour.
- [ ] Run Scenario 3 → document cliff RPS in capacity plan.
- [ ] Run Scenario 4 → confirm Redis failure graceful degradation.
- [ ] Run Scenario 5 → confirm cold-start fallback.
- [ ] Post results summary to #ml-platform-team.
