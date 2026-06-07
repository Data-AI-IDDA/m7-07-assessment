# Architecture — Personalized In-App Recommendations (Scenario X)

## Pattern

**Online synchronous ranking service backed by a precomputed candidate store and a low-latency feature store.** A stateless inference service ranks a small candidate set per request; heavy work (candidate generation, embedding computation) is pushed offline. This is the standard two-stage recommender split (retrieval → ranking) adapted so that only ranking happens on the hot path.

## Diagram

```mermaid
flowchart LR
    subgraph Client
        APP[Mobile retail app<br/>home-screen load]
    end

    subgraph Edge
        LB[API Gateway / ALB<br/>TLS, auth, rate-limit]
    end

    subgraph Serving["Serving (Kubernetes, autoscaled 8–20 pods)"]
        SVC[Recommendation Service<br/>FastAPI + ranker<br/>model baked into image]
    end

    subgraph OnlineData["Online data plane (low latency)"]
        FS[(Feature Store<br/>Redis / DynamoDB<br/>user 30d signals)]
        CAND[(Candidate Store<br/>per-user top-N + popular<br/>fallback for cold-start)]
    end

    subgraph Offline["Offline / batch plane"]
        ETL[Feature pipeline<br/>browse + purchase 30d]
        RETR[Retrieval / ANN index build<br/>candidate generation]
        TRAIN[Training pipeline]
        REG[(Model Registry)]
    end

    subgraph Platform
        OBS[Monitoring & Alerts<br/>Prometheus + burn-rate]
        ABT[A/B assignment service]
    end

    APP -->|POST /v1/recommendations| LB --> SVC
    SVC -->|fetch user features| FS
    SVC -->|fetch candidates| CAND
    SVC -->|variant| ABT
    SVC -->|metrics, X-Model-Version| OBS

    ETL --> FS
    RETR --> CAND
    TRAIN --> REG
    REG -->|image build pulls artifact| SVC
```

PNG export and the Mermaid source above are the source of truth; regenerate with any Mermaid renderer.

## Request flow (hot path, p95 budget 120 ms)

1. App calls `POST /v1/recommendations` on home-screen load.
2. Gateway terminates TLS, authenticates, applies per-user rate limits.
3. Service resolves the A/B variant (which model version to serve).
4. Service fetches the user's 30-day signals from the **feature store** and the user's precomputed **candidate set** (with a popularity-based fallback if the user is cold-start).
5. The baked-in ranker scores candidates; top-K returned with `X-Model-Version` and `X-Request-Id` headers.

## Why this shape (summary — full reasoning in JUSTIFICATION.md)

- **Latency:** 120 ms p95 forbids online candidate generation or online embedding lookups across millions of items. We precompute candidates offline and only rank on the hot path.
- **Cold-start:** handled by the candidate store's popularity/segment fallback, not by special-casing in the model.
- **A/B by design:** model version is selected per request via the assignment service, so continuous experimentation needs no redeploy.
- **Statelessness:** the service holds no per-user state; all state lives in the feature/candidate stores, so we can autoscale horizontally to meet 800 RPS peak.

## Key decisions captured as ADRs

- [ADR-0001](adr/0001-bake-model-into-image.md) — Bake the model artifact into the container image (vs. mount at runtime).
- [ADR-0002](adr/0002-cpu-inference-and-precomputed-candidates.md) — CPU inference with offline candidate generation (vs. GPU + online retrieval).
