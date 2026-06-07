# Capacity Plan — Scenario X

All numbers here are the authoritative source; SLOs (`slos.yaml`) and the load-test plan (`load-test-plan.md`) reference them. RPS and latency match the scenario: **800 RPS peak, p95 120 ms end-to-end.**

## Traffic assumptions

| Metric | Value | Source |
|---|---|---|
| Peak RPS | 800 | scenario |
| Average RPS | ~300 | assumed daily profile (≈2.7:1 peak:avg) |
| Request shape | 1 user, rank ~few-hundred candidates | architecture |
| Daily pattern | evening peak; ~3× daily swing | assumed |

## Latency budget (p95 = 120 ms end-to-end)

| Stage | Budget (ms) | Notes |
|---|---|---|
| Ingress + auth + routing | 15 | ALB/gateway, JWT verify, rate-limit |
| Feature fetch (user 30d) | 25 | single KV read from feature store |
| Candidate fetch | 20 | KV read from candidate store (+ fallback) |
| Ranking inference | 50 | CPU, bounded candidate set |
| Serialization + response | 10 | JSON encode top-K |
| **Total** | **120** | matches `slos.yaml` latency objective |

This split is identical in `architecture/JUSTIFICATION.md` and ADR-0002. p99 target 200 ms leaves ~80 ms tail headroom.

## Per-replica throughput

- Instance: **c7g.2xlarge** (8 vCPU, ARM, Graviton) — CPU inference (ADR-0002).
- 2 uvicorn workers/pod; model loaded once per worker (baked in, no startup fetch — ADR-0001).
- Measured/estimated single-request inference ~40–50 ms CPU.
- Target steady-state utilization **60% CPU** to protect tail latency.
- **Sustained throughput per pod: ~100 RPS** at 60% CPU while holding p95 ≤ 120 ms.

## Replica math

```
Pods needed at peak  = ceil(800 RPS / 100 RPS-per-pod)      = 8
N+2 for AZ redundancy / rolling deploys                     = 8 + 2 = 10 baseline floor
Headroom for traffic spikes & canary overhead              -> floor 8, run ~10–12 at peak
```

| HPA setting | Value | Rationale |
|---|---|---|
| Min replicas | 8 | covers peak even if HPA lags; survives 1 AZ loss |
| Max replicas | 20 | 2× peak headroom for surges / flash sales |
| Scale metric | RPS per pod (primary) + CPU 60% (secondary) | RPS is the leading signal |
| Scale-up | add 50% pods / 60s | model baked in → fast pod ready (~20s) |
| Scale-down | 10% pods / 5 min, stabilization 300s | avoid flapping |

Because the model is baked into the image, scale-up has **no artifact-download step** — new pods reach `/readyz` in ~20 s.

## Resource requests/limits (per pod)

| | request | limit |
|---|---|---|
| CPU | 6 | 8 |
| Memory | 4 Gi | 6 Gi (model + embeddings resident) |

## Cost estimate (monthly, rough)

| Item | Qty | Unit | Monthly |
|---|---|---|---|
| c7g.2xlarge (on-demand ~$0.29/hr) | ~12 avg effective | 730 hr | ~$2,540 |
| Feature store (managed Redis/DynamoDB) | — | — | ~$700 |
| Candidate store + object storage | — | — | ~$250 |
| ALB + data transfer | — | — | ~$300 |
| Monitoring/logging | — | — | ~$250 |
| Registry + image storage | — | — | ~$150 |
| **Total** | | | **≈ $4,200 / mo** |

Reserved/savings-plan pricing on the compute floor would cut this ~30%. The ~$4.2k/mo figure is the one quoted in the root README.

## Failure & degradation
- Feature store timeout (>25 ms) → serve from candidate store with default features; mark `coldStart`-style fallback.
- Candidate store miss → global popularity fallback (cold-start path).
- Pod not ready (model not loaded) → `/readyz` 503, removed from rotation.
