# MLOps Design Dossier — Personalized In-App Recommendations (Scenario X)

## Executive Summary

This repository contains the complete MLOps design for a real-time personalized product recommendation service powering a B2C mobile retail application. The system serves ranked product lists on every home-screen load using a two-tower neural retrieval model backed by an approximate nearest-neighbor index. At 800 RPS peak, the service must return results within 120 ms p95 end-to-end. Cold-start users are handled via a popularity-based fallback tier. The architecture separates the low-latency online serving path from the batch feature pipeline and model registry, enabling continuous A/B experimentation without downtime. Every component is containerized, version-tagged, and wired into a GitHub Actions pipeline with automated quality gates before any promotion to production.

## Architecture Diagram

```mermaid
graph TD
    subgraph Client
        APP[Mobile App]
    end

    subgraph API Layer
        GW[API Gateway / Load Balancer]
        INFER[Inference Service\nFastAPI  ×N replicas]
    end

    subgraph Feature Store
        ONLINE[Online Store\nRedis]
        OFFLINE[Offline Store\nS3 + Spark]
    end

    subgraph Model Assets
        REG[Model Registry\nMLflow]
        ANN[ANN Index\nFAISS baked into image]
    end

    subgraph Experiment Platform
        AB[A/B Router\nFeature Flag Service]
    end

    subgraph Observability
        PROM[Prometheus]
        GRAF[Grafana]
        ALERT[Alertmanager]
    end

    APP -->|HTTPS POST /recommend| GW
    GW --> AB
    AB -->|variant assignment| INFER
    INFER -->|user features| ONLINE
    INFER -->|candidate scoring| ANN
    INFER -->|model weights| REG
    OFFLINE -->|nightly feature refresh| ONLINE
    INFER -->|metrics + traces| PROM
    PROM --> GRAF
    PROM --> ALERT
```

## Key Numbers

| Parameter | Value |
|---|---|
| Target RPS (peak) | 800 |
| p95 latency budget (end-to-end) | 120 ms |
| Inference budget (service-internal) | 80 ms p95 |
| SLO — Availability | 99.9 % (43 min/month error budget) |
| SLO — Latency | 95 % of requests < 120 ms |
| Model type | Two-tower retrieval + FAISS ANN index |
| Model artifact size | ~400 MB (tower weights + FAISS index) |
| Hardware choice | 4 × `c6i.2xlarge` (8 vCPU / 16 GB) — CPU-only |
| Min replicas | 4 |
| Max replicas (HPA) | 12 |
| Monthly cost estimate | ~$1,100 (EC2 on-demand, us-east-1) |

## Navigation

| Area | Primary Artifact |
|---|---|
| Architecture | [architecture/architecture.md](architecture/architecture.md) |
| Architecture justification | [architecture/JUSTIFICATION.md](architecture/JUSTIFICATION.md) |
| ADR — Serving pattern | [architecture/adr/0001-cpu-inference-faiss.md](architecture/adr/0001-cpu-inference-faiss.md) |
| ADR — Feature freshness | [architecture/adr/0002-redis-online-store.md](architecture/adr/0002-redis-online-store.md) |
| ML Lifecycle | [lifecycle/lifecycle.md](lifecycle/lifecycle.md) |
| Model Registry spec | [lifecycle/model-registry.yaml](lifecycle/model-registry.yaml) |
| Dockerfile | [container/Dockerfile](container/Dockerfile) |
| Container plan | [container/README.md](container/README.md) |
| OpenAPI spec | [api/openapi.yaml](api/openapi.yaml) |
| Capacity plan | [serving/capacity-plan.md](serving/capacity-plan.md) |
| SLOs | [serving/slos.yaml](serving/slos.yaml) |
| Load test plan | [serving/load-test-plan.md](serving/load-test-plan.md) |
| CI/CD pipeline | [cicd/.github/workflows/deploy-model.yml](cicd/.github/workflows/deploy-model.yml) |
| Monitoring alerts | [monitoring/alerts.yaml](monitoring/alerts.yaml) |
| Rollback runbook | [runbooks/rollback.md](runbooks/rollback.md) |

## Open Questions

1. **Feature freshness SLA** — The current design refreshes user embeddings nightly via Spark. If the product team requires sub-hour freshness for click signals, we need to add a streaming feature pipeline (Kafka + Flink), which adds ~$600/month and significant operational complexity. Needs stakeholder alignment before sprint 1.
2. **A/B experiment isolation** — The load test plan assumes 100 % of traffic goes to a single model variant. With multiple live experiments, per-variant RPS budgets and replica counts must be recalculated. The experiment platform team needs to confirm maximum concurrent experiment count.
3. **FAISS index rebuild frequency** — The index is currently baked into the container image and rebuilt on every model promotion (~daily). If the item catalog grows beyond 10 M SKUs, index build time may exceed the CI timeout. We need to evaluate mounting the index from EFS instead of baking it in.
