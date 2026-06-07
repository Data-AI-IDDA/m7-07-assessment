# Load Test Plan — Scenario X

Goal: prove the service holds **p95 ≤ 120 ms at 800 RPS** with the replica count from `capacity-plan.md`, and find the breaking point. This is the G2 gate evidence in the lifecycle.

## Tool
[k6](https://k6.io) (scriptable, good percentile reporting). Run from a load generator in the same region/VPC as staging to isolate service latency from internet jitter.

## Environment
- **Staging**, identical pod spec to prod (c7g.2xlarge, 2 workers), HPA min=8 (matches capacity plan).
- Feature/candidate stores pre-warmed with a representative key distribution.
- Test traffic mix: **85% warm users, 15% cold-start** (exercises the fallback path).

## Workload model

| Phase | Target RPS | Duration | Purpose |
|---|---|---|---|
| Warm-up | 100 | 2 min | JIT, cache warm, connection pools |
| Steady (avg) | 300 | 10 min | validate SLOs at average load |
| Peak | 800 | 15 min | **primary pass/fail** — p95 ≤ 120 ms |
| Spike | 300→1000 in 30s | 5 min | validate HPA scale-up + tail behavior |
| Soak | 500 | 60 min | memory leaks, GC, store connection drift |
| Stress | ramp to failure | until breach | find breaking point + saturation mode |

## Pass / fail criteria (peak phase)

| Metric | Threshold | Tie-in |
|---|---|---|
| p95 latency | ≤ 120 ms | `slos.yaml` latency_p95 |
| p99 latency | ≤ 200 ms | `slos.yaml` latency_p99 |
| Error rate | < 0.5% | `slos.yaml` error_rate |
| HPA | stays ≤ 12 pods at 800 RPS | `capacity-plan.md` replica math |
| Saturation | CPU ≤ 70% per pod at steady peak | 60% target + headroom |

## k6 sketch

```javascript
import http from 'k6/http';
import { check } from 'k6';

export const options = {
  scenarios: {
    peak: { executor: 'constant-arrival-rate', rate: 800, timeUnit: '1s',
            duration: '15m', preAllocatedVUs: 200, maxVUs: 600 },
  },
  thresholds: {
    http_req_duration: ['p(95)<120', 'p(99)<200'],
    http_req_failed:   ['rate<0.005'],
  },
};

const BASE = __ENV.TARGET_URL;
export default function () {
  const cold = Math.random() < 0.15;
  const body = JSON.stringify({
    userId: cold ? `anon_${__VU}_${__ITER}` : `u_${(__VU * 1000 + __ITER) % 500000}`,
    numResults: 20,
    context: { surface: 'home', device: 'ios', locale: 'en-US' },
  });
  const res = http.post(`${BASE}/v1/recommendations`, body, {
    headers: { 'Content-Type': 'application/json', Authorization: `Bearer ${__ENV.TOKEN}` },
  });
  check(res, {
    'status 200': (r) => r.status === 200,
    'has model version': (r) => r.headers['X-Model-Version'] !== undefined,
  });
}
```

## Observability during the run
Watch the same dashboards the alerts use: p95/p99, error rate, RPS/pod, CPU, HPA replica count, feature/candidate store latency, and the `X-Model-Version` distribution (should be a single version in staging). Capture results as the G2 artifact attached to the model version in the registry.
