# Capacity Plan — recsys-api

## Traffic Assumptions

| | Value |
|---|---|
| Peak RPS | 800 req/s |
| Average RPS | ~250 req/s |
| Peak-to-average ratio | ~3.2x |
| p95 latency budget (end-to-end) | 120 ms |
| Secondary bound (p99) | 200 ms |

These match `README.md`'s key numbers table and `serving/slos.yaml` — this
is the single source of truth both were derived from.

## Latency Budget Breakdown

The 120ms p95 budget is allocated across the request path (matches the
stage-by-stage numbers in `architecture/JUSTIFICATION.md`):

| Stage | Budget (p95) |
|---|---|
| Network + API gateway (auth, rate limit) | 10 ms |
| Feature fetch (Redis, user features) | 15 ms |
| Candidate retrieval (Redis ANN index) | 20 ms |
| Ranking inference (ONNX `rec-ranker`, in-process) | 35 ms |
| Business rules / post-processing (diversity, inventory filter) | 15 ms |
| Serialization + buffer | 15 ms |
| **Subtotal** | **110 ms** |
| **Headroom to 120ms budget** | **10 ms** |

## Hardware Choice

**AWS c6i.xlarge (4 vCPU, 8 GB RAM), CPU-only inference.**

Rejected GPU: the `rec-ranker` model is a LightGBM ranker exported to
ONNX — small enough (45MB) that CPU inference at ~35ms per batch of
candidates (typically 100-300 candidates scored per request) comfortably
fits the budget. A GPU fleet would add operational cost and complexity
without a latency or throughput benefit at this model size.

## Replica Math

Load test results (see `load-test-plan.md`) establish that **one
c6i.xlarge replica sustains ~60 RPS while holding p95 ≤ 120ms.**

Sanity check via Little's Law: at 60 RPS and 120ms average in-flight time,
expected concurrency ≈ 60 × 0.12 = **7.2 concurrent requests** — reasonable
for a 4 vCPU instance running an async web server (uvicorn/FastAPI) with
I/O-bound Redis calls interleaved with CPU-bound inference.

**Peak capacity needed:**
```
800 RPS / 60 RPS per replica ≈ 13.3 → 14 replicas (raw)
14 × 1.3 (30% headroom for autoscaling lag / burst absorption) ≈ 18.2 → 18 replicas (peak target)
```

**Average/floor capacity:**
```
250 RPS / 60 RPS per replica ≈ 4.2 → 5 replicas (raw)
Round up to 6 for redundancy across 3 AZs (2 per AZ minimum)
```

**HPA configuration:**

| Parameter | Value |
|---|---|
| Min replicas | 6 |
| Max replicas | 20 (rounded up from 18 for burst margin) |
| Target CPU utilization | 60% |
| Scale-up stabilization window | 30s |
| Scale-down stabilization window | 300s (avoid flapping) |

This range (6–20) is what's referenced in `README.md`, `container/README.md`,
and the canary rollout step in `lifecycle/lifecycle.md`.

## Redis Sizing

Each request issues 2–3 Redis calls (feature fetch + ANN retrieval, plus
occasional fallback-list refresh). At 800 RPS peak, that's ~1,600–2,400
Redis ops/sec. A `cache.r6g.xlarge` Redis Cluster (3 shards, multi-AZ) was
sized with substantial headroom over this figure to absorb the streaming
pipeline's write load from the Flink feature job concurrently.

## Cost Estimate (Monthly)

| Component | Estimate |
|---|---|
| Compute (recsys-api, blended ~10 replicas avg × 730 hrs × $0.17/hr) | ~$1,240 |
| Redis Cluster (feature store + ANN index) | ~$500 |
| Streaming pipeline (Kafka/MSK + Flink) | ~$1,500 |
| Batch worker fleet (SQS + async/batch workers, lower avg utilization) | ~$450 |
| Observability (Prometheus/Grafana/Alertmanager hosting, log retention) | ~$300 |
| Networking / misc | ~$210 |
| **Total** | **~$4,200/month** |

This matches the README's key-numbers table.

## Assumptions to Validate

- 60 RPS/replica assumes candidate pools average 100-300 items; if the
  product team wants a larger candidate pool per request, this number
  drops and replica counts scale up proportionally.
- Redis multi-AZ read replica sizing assumes read-heavy access pattern
  (feature reads >> feature writes at request time, writes come from the
  Flink job on its own cadence, not per-request).
