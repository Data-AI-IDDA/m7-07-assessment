# In-App Recommendation Service — MLOps Design Dossier

**Scenario:** X — Personalized in-app recommendations (B2C retail)

## Executive Summary

This system serves personalized product recommendations on every mobile
home-screen load for a B2C retail app, at up to 800 requests/second with a
120ms p95 latency budget. A single containerized inference service performs
candidate retrieval, feature enrichment, and ranking in-process to stay
inside the latency budget, backed by a Redis feature/embedding store fed by
a streaming pipeline that keeps each user's last-30-days behavior fresh to
within 10 minutes. Cold-start users (fewer than 3 recorded events) fall back
to a popularity-weighted candidate set so every request still returns a
useful list. The `rec-ranker` model is versioned in an MLflow-backed
registry, promoted through automated offline-eval and shadow-traffic gates
plus a named approver, deployed via canary rollout, and continuously
compared against its own model-version header in production to catch silent
mismatches. The product team runs continuous A/B tests against this
pipeline, so every response carries the model version and experiment arm
needed to attribute results.

## Architecture

See [`architecture/architecture.md`](architecture/architecture.md) for the
full diagram; trade-offs are in
[`architecture/JUSTIFICATION.md`](architecture/JUSTIFICATION.md) and the two
ADRs in [`architecture/adr/`](architecture/adr/).

```
Mobile App → API Gateway → Recommendation Service (retrieval + ranking, in-process)
                                   │
                        Redis (features, embeddings, ANN index)
                                   │
                        Streaming feature pipeline ← Kafka (clickstream, purchases)
```

## Key Numbers

| Metric | Value |
|---|---|
| Target RPS (peak) | 800 req/s |
| Target RPS (average) | ~250 req/s |
| p95 latency budget (end-to-end) | 120 ms |
| Secondary latency bound (p99) | 200 ms |
| Availability SLO | 99.9% / 30d (43.2 min error budget) |
| Model | `rec-ranker` (LightGBM ranker, ONNX runtime) |
| Model artifact size | ~200 MB (ranker 45 MB + int8 embedding table 155 MB) |
| Container image size | ~470 MB (model baked in) |
| Hardware | AWS c6i.xlarge (4 vCPU / 8 GB), CPU-only inference |
| Replica range (HPA) | min 6, max 20, target 60% CPU |
| Monthly cost estimate | ~$4,200 (compute + Redis + streaming + observability) |

## Navigation

| Area | Primary artifact |
|---|---|
| Architecture | [`architecture/architecture.md`](architecture/architecture.md) |
| Lifecycle & registry | [`lifecycle/lifecycle.md`](lifecycle/lifecycle.md), [`lifecycle/model-registry.yaml`](lifecycle/model-registry.yaml) |
| Container | [`container/Dockerfile`](container/Dockerfile), [`container/README.md`](container/README.md) |
| API contract | [`api/openapi.yaml`](api/openapi.yaml) |
| Capacity & SLOs | [`serving/capacity-plan.md`](serving/capacity-plan.md), [`serving/slos.yaml`](serving/slos.yaml) |
| CI/CD | [`cicd/.github/workflows/deploy-model.yml`](cicd/.github/workflows/deploy-model.yml) |
| Monitoring | [`monitoring/alerts.yaml`](monitoring/alerts.yaml) |
| Rollback | [`runbooks/rollback.md`](runbooks/rollback.md) |

## Open Questions

1. **Feature staleness tolerance for cold-start blending** — we assume a
   user needs ≥3 recorded events before leaving the popularity fallback.
   Product hasn't confirmed whether that threshold should vary by category
   (e.g., grocery vs. electronics repeat-purchase patterns differ).
2. **A/B experiment ownership of the `X-Model-Version` contract** — the
   experimentation platform needs to consume the same header the monitoring
   stack uses for mismatch detection; we haven't confirmed their client
   library already parses response headers vs. expecting a body field.
3. **Multi-region failover** — this design assumes a single AWS region with
   multi-AZ redundancy. If the retail app has EU traffic requiring
   in-region processing, the Redis feature store and streaming pipeline
   topology need rework before this plan is final.
