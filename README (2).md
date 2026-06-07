# MLOps Dossier — Personalized In-App Recommendations (Scenario X)

## Executive Summary

This system delivers real-time personalized product recommendations on every home-screen load of a B2C mobile retail app. A two-tower collaborative-filtering model scores 50 candidate items per user in under 60 ms of model inference time, leaving headroom for upstream retrieval and downstream rendering within the 120 ms end-to-end p95 budget. Cold-start users receive popularity-weighted fallback rankings served from a precomputed cache. An experiment layer routes traffic to challenger models via feature-flag–controlled A/B splits, with metrics collected for automated winner promotion. The service is containerized, horizontally scaled on Kubernetes, and governed by a fully automated CI/CD pipeline with staged rollout gates and a sub-5-minute rollback path.

## Architecture Diagram

```mermaid
graph TD
    APP[Mobile App] -->|HTTPS| APIGW[API Gateway / Load Balancer]
    APIGW --> REC[Recommendation Service\nFastAPI · 8 replicas]
    REC --> FS[Feature Store\nRedis Cluster]
    REC --> CAND[Candidate Retrieval\nFaiss ANN Index]
    REC --> MODEL[Model Server\ntorchserve]
    MODEL --> BAKED[Baked model weights\nin container image]
    REC --> CACHE[Cold-start Cache\nRedis - popularity fallback]
    REC --> AB[A/B Router\nfeature-flag service]
    REC --> OBS[Observability\nPrometheus + Grafana]
    OBS --> ALERTS[Alertmanager\nPagerDuty]
    MLPIPE[ML Pipeline\nKubeflow] --> REGISTRY[Model Registry\nMLflow]
    REGISTRY --> CI[CI/CD\nGitHub Actions]
    CI --> REC
```

## Key Numbers

| Parameter | Value |
|---|---|
| Target RPS (peak) | 800 |
| p95 latency budget (end-to-end) | 120 ms |
| p95 inference budget | 60 ms |
| Availability SLO | 99.9% (30-day rolling) |
| Error rate SLO | < 0.5% 5xx over 5 min |
| Model architecture | Two-tower collaborative filter |
| Model size (baked in image) | ~350 MB |
| Hardware per replica | 2 vCPU, 4 GB RAM (no GPU needed) |
| Replica count (peak) | 8 |
| Monthly infra estimate | ~$1,400 (GKE e2-standard-2 × 8 + Redis + networking) |

## Navigation

| Area | Primary Artifact |
|---|---|
| Architecture | [architecture/architecture.md](architecture/architecture.md) · [JUSTIFICATION.md](architecture/JUSTIFICATION.md) |
| ADRs | [ADR-0001](architecture/adr/0001-two-tower-model.md) · [ADR-0002](architecture/adr/0002-bake-vs-mount.md) |
| Lifecycle & Registry | [lifecycle/lifecycle.md](lifecycle/lifecycle.md) · [lifecycle/model-registry.yaml](lifecycle/model-registry.yaml) |
| Container | [container/Dockerfile](container/Dockerfile) · [container/README.md](container/README.md) |
| API Contract | [api/openapi.yaml](api/openapi.yaml) |
| Capacity & SLOs | [serving/capacity-plan.md](serving/capacity-plan.md) · [serving/slos.yaml](serving/slos.yaml) |
| Load Test | [serving/load-test-plan.md](serving/load-test-plan.md) |
| CI/CD | [cicd/.github/workflows/deploy-model.yml](cicd/.github/workflows/deploy-model.yml) |
| Monitoring & Alerts | [monitoring/alerts.yaml](monitoring/alerts.yaml) |
| Rollback Runbook | [runbooks/rollback.md](runbooks/rollback.md) |

## Open Questions

1. **Feature store SLA**: Does the existing Redis cluster (or equivalent) guarantee < 5 ms p99 reads at 800 RPS? If not, the latency budget math breaks. Need infra team confirmation before sizing.
2. **A/B experiment duration and traffic split**: Product hasn't confirmed minimum detectable effect size or required experiment power. This determines how long challenger models must run before automated promotion is safe — currently defaulting to 2-week minimum at 10 % traffic.
3. **Cold-start definition**: Is a user with < 3 purchase events "cold" or only users with zero history? The threshold affects the fallback cache hit rate and the business metric we report for recommendation quality on new users.
