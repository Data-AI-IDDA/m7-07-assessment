# Predictive Maintenance — Rollback Runbook

## When to Roll Back

- [ ] Error rate > 1% for 5 minutes (Alert: `AvailabilityBurnFast`)
- [ ] P95 processing latency > 5 minutes (300s) (Alert: `LatencyBurnFast`)
- [ ] Model version mismatch persisting across pods (Alert: `ModelVersionMismatch`)
- [ ] The daily batch job fails continuously and blocks scheduler reports.

## How to Roll Back

```bash
# Option A: Trigger rollback workflow from GitHub
gh workflow run deploy-model.yml \
  -f action=rollback \
  -f environment=production

# Option B: CLI rollback via Kubernetes
kubectl rollout undo deployment/sensor-inference-async -n prod
kubectl rollout undo cronjob/sensor-inference-batch -n prod
```

## What to Verify

- [ ] `AvailabilityBurnFast` or `LatencyBurnFast` alert resolves in Alertmanager.
- [ ] Queue depth begins to drop (Grafana: `IoT Ingestion / Queue Depth`).
- [ ] P95 latency returns to < 300 s (Grafana: `IoT Ingestion / Latency`).
- [ ] All replicas report the previous known-good `X-Model-Version` header.
- [ ] Send a manual smoke test via `api/examples/request.json` and verify a `202 Accepted` response.

## Who to Notify

| Channel                          | When           |
|----------------------------------|----------------|
| `#iot-maintenance-incidents`     | Immediately    |
| On-call ML engineer (PagerDuty)  | Immediately    |
| Engineering manager              | Post-mortem    |

## What NOT to Do

- **Do not** roll forward with a "quick fix" before root cause is identified.
- **Do not** silence the `LatencyBurnFast` alert to "buy time" if the queue is growing infinitely.
- **Do not** manually edit the `X-Model-Version` header in code to suppress the mismatch alert.
