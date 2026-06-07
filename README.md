# MLOps Design Dossier — Personalized In-App Recommendations (Scenario X)

## Executive summary

This repository is a build-ready MLOps design for a **personalized product
recommendation service** powering a mobile retail app's home screen. On every
home-screen load the service ranks a small, precomputed set of candidate items
for the user and returns the top-K — serving **~800 RPS at peak within a 120 ms
p95 end-to-end budget**. Heavy work (candidate generation, embeddings) is pushed
**offline**; the hot path only fetches the user's 30-day signals and ranks
candidates on CPU. Cold-start users are served from a popularity/segment
fallback candidate set, and the model version is selected **per request** so the
product team can run **continuous A/B tests** without redeploying. The model is
**baked into an immutable image** (one image = one version), which makes
rollback a one-command redeploy.

## Architecture

```mermaid
flowchart LR
    APP[Mobile app] --> LB[Gateway/ALB] --> SVC[Recommendation Service<br/>CPU, model baked in]
    SVC --> FS[(Feature store<br/>user 30d)]
    SVC --> CAND[(Candidate store<br/>+ cold-start fallback)]
    SVC --> OBS[Monitoring<br/>burn-rate + version mismatch]
    OFFLINE[Offline: train / candidate-gen / registry] -.image build.-> SVC
```

Full diagram and reasoning: [`architecture/architecture.md`](architecture/architecture.md), [`architecture/JUSTIFICATION.md`](architecture/JUSTIFICATION.md).

## Key numbers

| Dimension | Value | Source |
|---|---|---|
| Target RPS (peak / avg) | 800 / ~300 | scenario / [capacity-plan](serving/capacity-plan.md) |
| p95 latency budget | 120 ms end-to-end | [slos.yaml](serving/slos.yaml) |
| p99 latency target | 200 ms | [slos.yaml](serving/slos.yaml) |
| Availability SLO | 99.9% (30d) | [slos.yaml](serving/slos.yaml) |
| Error rate SLO | < 0.5% | [slos.yaml](serving/slos.yaml) |
| Per-pod throughput | ~100 RPS @ 60% CPU | [capacity-plan](serving/capacity-plan.md) |
| Replicas | floor 8, max 20 | [capacity-plan](serving/capacity-plan.md) |
| Model artifact size | ~850 MB (image ~1.4 GB) | [container/README](container/README.md) |
| Hardware | c7g.2xlarge (CPU/Graviton) | [ADR-0002](architecture/adr/0002-cpu-inference-and-precomputed-candidates.md) |
| Est. monthly cost | ~$4,200 | [capacity-plan](serving/capacity-plan.md) |

## Navigation

| Area | Primary artifact |
|---|---|
| Architecture | [`architecture/architecture.md`](architecture/architecture.md) + [ADRs](architecture/adr/) |
| Lifecycle & registry | [`lifecycle/lifecycle.md`](lifecycle/lifecycle.md), [`lifecycle/model-registry.yaml`](lifecycle/model-registry.yaml) |
| Container | [`container/Dockerfile`](container/Dockerfile), [`container/README.md`](container/README.md) |
| API contract | [`api/openapi.yaml`](api/openapi.yaml), [`api/examples/`](api/examples/) |
| Capacity & SLOs | [`serving/capacity-plan.md`](serving/capacity-plan.md), [`serving/slos.yaml`](serving/slos.yaml), [`serving/load-test-plan.md`](serving/load-test-plan.md) |
| CI/CD | [`cicd/.github/workflows/deploy-model.yml`](cicd/.github/workflows/deploy-model.yml) |
| Monitoring | [`monitoring/alerts.yaml`](monitoring/alerts.yaml) |
| Rollback | [`runbooks/rollback.md`](runbooks/rollback.md) |

## How it all hangs together (coherence)

- The **120 ms / 800 RPS** in the scenario flows identically through capacity plan → SLOs → load test.
- The **`X-Model-Version`** header in the OpenAPI spec is what the registry stamps, what CI tags images with (`recsys-ranker-<version>-<gitSha>`), and what the `ModelVersionMismatch` alert watches.
- **Rollback triggers** in the runbook are exactly the alerts in `monitoring/alerts.yaml`.
- **Bake-in** is decided once (ADR-0001) and honored by the Dockerfile, the capacity plan (no startup fetch), and the rollback procedure (redeploy a tag).

## Open questions (to confirm with the team Monday)

1. **Candidate refresh cadence.** Hourly vs. daily candidate regeneration trades freshness against batch cost — what's the product tolerance for stale candidates / time-to-surface new arrivals?
2. **A/B routing ownership.** Does an existing experimentation platform own variant→model-version assignment, or do we build the assignment service? This affects how many model versions serve concurrently and the `UnexpectedModelVersionCount` thresholds.
3. **Feature store SLA.** The 25 ms feature-fetch budget assumes a single-digit-ms KV store; we need confirmation of the chosen store's p95 under peak fan-out before committing to the 120 ms budget.
