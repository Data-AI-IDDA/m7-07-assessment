# Architecture

## System Diagram

```mermaid
graph TD
    subgraph "Client Layer"
        APP[Mobile App]
    end

    subgraph "Edge"
        GW[API Gateway\nAWS ALB]
        AB[A/B Router\nLaunchDarkly SDK]
    end

    subgraph "Serving Tier  — Kubernetes"
        INFER_A[Inference Pod — Model v_A\nFastAPI + FAISS]
        INFER_B[Inference Pod — Model v_B\nFastAPI + FAISS]
        COLD[Fallback Pod\nPopularity Cache]
    end

    subgraph "Feature Layer"
        REDIS[Online Store\nRedis Cluster]
        S3F[Offline Store\nS3 Parquet]
        SPARK[Batch Feature Pipeline\nSpark on EMR — nightly]
    end

    subgraph "Model Registry"
        MLFLOW[MLflow Tracking + Registry\nRDS backend + S3 artifact store]
    end

    subgraph "Async / Batch"
        SQS[SQS Queue]
        BATCH[Batch Worker\nFastAPI background tasks]
    end

    subgraph "Observability"
        PROM[Prometheus]
        GRAF[Grafana]
        ALERT[Alertmanager]
        LOKI[Loki — structured logs]
    end

    APP -->|POST /v1/recommend  sync| GW
    APP -->|POST /v1/recommend/batch  async| GW
    GW --> AB
    AB -->|0–50 % traffic| INFER_A
    AB -->|0–50 % traffic| INFER_B
    AB -->|cold-start users| COLD
    INFER_A & INFER_B -->|GET user_embedding| REDIS
    INFER_A & INFER_B -->|ANN search| INFER_A
    GW -->|batch jobs| SQS
    SQS --> BATCH
    SPARK -->|write embeddings| REDIS
    SPARK -->|read raw events| S3F
    MLFLOW -->|load model weights on startup| INFER_A & INFER_B
    INFER_A & INFER_B & BATCH -->|metrics| PROM
    PROM --> GRAF
    PROM --> ALERT
    INFER_A & INFER_B -->|structured logs| LOKI
```

## Component Roles

### API Gateway (AWS ALB)
Terminates TLS, enforces rate limits (1000 RPS burst), routes to the A/B router. Adds `X-Request-ID` and `X-Trace-ID` headers for end-to-end tracing.

### A/B Router (LaunchDarkly SDK — embedded in gateway Lambda)
Hashes `user_id` to a stable variant bucket. Passes `X-Experiment-ID` and `X-Model-Version` headers downstream. Cold-start users (no `user_id` or empty feature vector) are routed directly to the fallback pod.

### Inference Service (FastAPI + FAISS — per variant)
- Loads tower weights from MLflow artifact store at pod startup.
- Reads pre-computed user embeddings from Redis (`GET embed:{user_id}`).
- Runs item scoring via FAISS IVF index (baked into image).
- Returns ranked list with `model_version`, `experiment_id`, and `latency_ms` in response headers.
- Health endpoints: `/healthz` (liveness), `/readyz` (readiness — fails until model loaded).

### Cold-Start Fallback
Serves a popularity-ranked list from an in-memory cache refreshed every 5 minutes. Zero ML inference. p95 latency < 10 ms.

### Online Feature Store (Redis Cluster — 3 primary / 3 replica)
Stores user embeddings (512-dim float32 = 2 KB per user). TTL = 25 hours. Nightly Spark job overwrites embeddings. Read latency p99 < 2 ms at target RPS.

### Batch Feature Pipeline (Spark on EMR)
Reads click/purchase events from S3, computes user embeddings via the query tower, writes to Redis. Runs at 02:00 UTC. SLA: complete before 06:00 UTC.

### Model Registry (MLflow)
Stores model lineage, training metrics, and promotion approvals. Artifact store in S3. Tracking DB in RDS PostgreSQL. Registry stages: `Staging` → `Champion` → `Archived`.

### Batch Endpoint Worker
Consumes from SQS, calls the same inference logic, writes results to S3. Used for pre-computation and A/B offline analysis.

### Observability Stack
Prometheus scrapes all pods every 15 s. Grafana dashboards for latency, RPS, error rate, Redis hit rate, drift signals. Alertmanager routes to PagerDuty (P1) and Slack (P2/P3).
