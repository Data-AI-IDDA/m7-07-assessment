# Load Testing Plan

This load test plan outlines how to validate the performance, scalability, and stability of the Personalized In-App Recommendation service under realistic and peak traffic workloads.

---

## 1. Load Test Objectives
- **Target Peak Load**: Verify the cluster can comfortably handle **800 RPS**.
- **Latency Budget Verification**: Ensure the p95 end-to-end response time stays under **120 ms** under peak load.
- **Autoscaling Validation**: Verify the Horizontal Pod Autoscaler (HPA) triggers scaling actions at 60% CPU utilization and scales from 10 to 44 pods smoothly.
- **Failover & Cold-Start Tests**: Check that cold-start users (10% of traffic) are routed to popular recommendations without latency degradation.

---

## 2. Test Profile & Phases

We will execute the test using a staged profile to observe scale-up and stress behaviors:

```
RPS
 ^
1600 |                                    /------\  (Stress Phase: 2x Peak)
     |                                   /        \
 800 |                  /--------------\           \
     |                 /                \           \
 200 |    /----------\/                  \           \
     |   /                                \           \
   0 +--/----------------------------------------------\--> Time
       Warmup   Baseline     Ramp-up     Peak     Stress   Cooldown
       (2m)      (5m)         (5m)       (10m)     (5m)     (2m)
```

| Phase | Duration | Target RPS | Description |
| :--- | :--- | :--- | :--- |
| **1. Warm-up** | 2 minutes | 0 to 200 | Ensure JIT compilation, connection pooling, and model loading are active. |
| **2. Baseline** | 5 minutes | 200 | Measure off-peak latency metrics and verify baseline resource usage. |
| **3. Ramp-up** | 5 minutes | 200 to 800 | Observe HPA scaling. Pods should start spawning as average CPU exceeds 60%. |
| **4. Peak Load** | 10 minutes | 800 | **Primary SLO Validation**. Verify sustained p95 latency < 120 ms. |
| **5. Stress Test** | 5 minutes | 800 to 1600 | Overload test. Find the breaking point, queue build-ups, and failure modes. |
| **6. Cool-down** | 2 minutes | 1600 to 0 | Verify scale-down behavior and connections closing gracefully. |

---

## 3. k6 Test Script Example

We use **k6** for load testing due to its low CPU overhead and simple JavaScript test definitions.

```javascript
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  stages: [
    { duration: '2m', target: 20 },  // Warmup: Ramp up to 20 virtual users (~200 RPS)
    { duration: '5m', target: 20 },  // Baseline: Hold at 20 VUs
    { duration: '5m', target: 80 },  // Ramp-up: Ramp to 80 VUs (~800 RPS)
    { duration: '10m', target: 80 }, // Peak: Hold at 80 VUs
    { duration: '5m', target: 160 }, // Stress: Overload to 160 VUs (~1600 RPS)
    { duration: '2m', target: 0 },   // Cooldown
  ],
  thresholds: {
    'http_req_duration{status:200}': ['p(95)<120'], // p95 latency must be under 120ms
    'http_req_failed': ['rate<0.001'],              // Less than 0.1% errors
  },
};

export default function () {
  // 90% Warm users (with feature store records), 10% Cold users (no record fallback)
  const isCold = Math.random() < 0.10;
  const userId = isCold ? `usr_cold_${__ITER}` : `usr_warm_${Math.floor(Math.random() * 1000000)}`;

  const params = {
    headers: {
      'Content-Type': 'application/json',
      'X-Correlation-ID': `k6-test-${__VU}-${__ITER}`,
    },
  };

  const response = http.get(`http://recommend-service.staging.svc.cluster.local/v1/recommend?user_id=${userId}`, params);

  check(response, {
    'status is 200': (r) => r.status === 200,
    'has model version': (r) => r.headers['X-Model-Version'] !== undefined,
  });

  sleep(0.1); // Small pacing pause
}
```

---

## 4. Success Criteria

A load test is considered successful if all of the following conditions are met:
1. **p95 Latency**: Evaluates to **< 120 ms** at the gateway during the entire 10-minute Peak Load phase.
2. **Error Rate**: Less than **0.1%** of total requests fail with 5xx status codes.
3. **Autoscaling Limit**: HPA increases replicas up to 44 pods before peak load is reached, without hitting node limit bottlenecks.
4. **Resiliency**: Zero OOM (Out Of Memory) kills on inference containers.
