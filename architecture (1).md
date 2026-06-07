# Architecture — Personalized Recommendations Service

## System Context

The Recommendation Service sits between the mobile app's API gateway and two backend systems: a feature store (user signals) and a candidate index (product catalog). At peak the system handles 800 RPS. Every request must return within 120 ms p95 end-to-end.

## Component Diagram

```mermaid
graph LR
    subgraph Client
        APP[Mobile App]
    end

    subgraph Ingress
        GW[API Gateway\nCloud Load Balancer\nTLS termination]
    end

    subgraph RecommendationService ["Recommendation Service (K8s Deployment — 8 replicas)"]
        API[FastAPI\nuvicorn workers]
        ABRT[A/B Router\nfeature-flag lookup]
        RANK[Ranking Layer\ntwo-tower scorer]
        FS_CLIENT[Feature Store Client\nRedis SDK]
        ANN[ANN Retrieval\nFaiss index - in-memory]
    end

    subgraph Storage
        FS[(Feature Store\nRedis Cluster\nuser embeddings + signals)]
        COLD[(Cold-start Cache\nRedis - popularity list)]
        FAISS_SNAP[(Faiss Snapshot\nGCS bucket)]
    end

    subgraph ModelServing ["Model Serving (baked in image)"]
        WEIGHTS[TorchScript weights\n~350 MB baked at build time]
    end

    subgraph Observability
        PROM[Prometheus]
        GRAF[Grafana]
        ALERT[Alertmanager → PagerDuty]
    end

    subgraph MLPlatform ["ML Platform"]
        PIPE[Kubeflow Pipeline\nweekly retraining]
        REG[MLflow Registry]
        CI[GitHub Actions\nCI/CD]
    end

    APP -->|POST /v1/recommendations\nHTTPS| GW
    GW --> API
    API --> ABRT
    ABRT -->|champion or challenger| RANK
    RANK --> FS_CLIENT
    FS_CLIENT --> FS
    RANK --> ANN
    ANN -.->|cold-start fallback| COLD
    RANK --> WEIGHTS
    ANN -.->|index refresh nightly| FAISS_SNAP

    API --> PROM
    PROM --> GRAF
    PROM --> ALERT

    PIPE --> REG
    REG --> CI
    CI -->|rolling deploy| RecommendationService
```

## Request Flow (happy path)

```
1. App → API Gateway (TLS, auth token validation)          ~2 ms
2. API Gateway → FastAPI handler                           ~1 ms
3. A/B Router → feature-flag lookup (in-process cache)    ~0.5 ms
4. Feature Store read (user embedding + last-30d signals) ~5 ms
5. ANN retrieval — top-100 candidates from Faiss          ~8 ms
6. Two-tower scoring — 100 candidates → ranked list       ~55 ms
7. Serialize + return top-10 recommendations              ~2 ms
──────────────────────────────────────────────────────────────────
Total (p95 model)                                         ~74 ms
Network + gateway overhead budget                         ~46 ms
End-to-end p95 target                                    120 ms
```

## Cold-start Path

When `user_event_count < 3` the Feature Store returns a sentinel. The Ranking Layer skips ANN + model inference and reads the top-50 popularity list from the Cold-start Cache (Redis). Response time drops to ~15 ms.

## A/B Experiment Path

The A/B Router reads a user-to-variant mapping from the feature-flag service (Unleash, in-process SDK, TTL-cached 30 s). Champion model runs on the `model-champion` deployment; challenger on `model-challenger`. Both are separate K8s Deployments sharing the same Service via weighted traffic split. Experiment results feed back to the ML Platform for automated promotion decisions.

## Failure Modes and Mitigations

| Failure | Mitigation | Latency impact |
|---|---|---|
| Feature Store timeout | Fallback to cold-start cache | +0 ms (cold-start path) |
| Model inference timeout (>80 ms) | Return cached previous response for user | Stale, but no error |
| ANN index unavailable | Fallback to random sample from cold-start cache | Degraded quality |
| Replica crash | K8s liveness probe restarts in <30 s; other replicas absorb load | Capacity headroom required |
| Bad model deploy | Burn-rate alert triggers; rollback runbook executes | See runbooks/rollback.md |
