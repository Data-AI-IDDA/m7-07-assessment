# Architecture — In-App Recommendation Service

## Diagram

```mermaid
flowchart TB
    subgraph Client
        App[Mobile App]
    end

    subgraph Edge
        GW[API Gateway<br/>auth, rate limit, TLS term]
    end

    subgraph Serving["Recommendation Service (k8s Deployment, HPA 6-20 pods)"]
        RS[recsys-api container<br/>retrieval + ranking, in-process]
    end

    subgraph Data["Feature & Retrieval Layer"]
        Redis[(Redis Cluster<br/>user features, item embeddings, ANN index)]
    end

    subgraph Stream["Streaming Pipeline"]
        Kafka[(Kafka: clickstream, purchases)]
        Flink[Flink job<br/>windowed 30-day feature agg]
    end

    subgraph Async["Batch & Async Path"]
        Queue[[SQS job queue]]
        Worker[Batch Worker Fleet]
        S3[(S3: batch results)]
    end

    subgraph MLOps["Model Lifecycle"]
        Registry[(MLflow Model Registry)]
        Train[Offline training<br/>— out of scope]
    end

    subgraph Obs["Observability"]
        Prom[Prometheus]
        Grafana[Grafana]
        Alertmgr[Alertmanager]
    end

    App -->|POST /v1/recommendations sync| GW
    App -->|POST /v1/recommendations/async| GW
    App -->|POST /v1/recommendations/batch| GW
    GW --> RS
    RS -->|feature + embedding lookup, ~15-20ms| Redis
    RS -->|batch/async submit| Queue
    Queue --> Worker
    Worker --> Redis
    Worker --> S3
    App -.->|poll /v1/recommendations/batch/{id}| GW
    GW -.-> S3

    Kafka --> Flink --> Redis
    Train -->|register version| Registry
    Registry -->|promoted image tag| RS

    RS -->|metrics, X-Model-Version| Prom
    Prom --> Grafana
    Prom --> Alertmgr
```

## Component Notes

- **API Gateway**: terminates TLS, authenticates the mobile client, applies
  per-client rate limits, and forwards `X-Request-Id` for tracing.
- **Recommendation Service**: a single container performs candidate
  retrieval (ANN lookup in Redis) and ranking (ONNX `rec-ranker`) in one
  process. See ADR 0002 for why this isn't split into two microservices.
- **Redis Cluster**: holds per-user feature vectors (last-30-day behavior,
  refreshed by the Flink job), the item embedding table, and an ANN index
  for candidate generation. Multi-AZ, read replicas sized for the 800 RPS
  peak fan-out (each request issues 2-3 Redis calls).
- **Streaming pipeline**: Kafka ingests clickstream and purchase events;
  a Flink job maintains rolling 30-day windows and writes updated feature
  vectors to Redis with a 10-minute max staleness target.
- **Async/batch path**: used for nightly push-notification precompute
  (batch, up to 10k users per job) and for cold-start users where deeper
  candidate generation exceeds the sync latency budget (async, single
  user). Both go through SQS to a separately-scaled worker fleet so they
  never compete with sync traffic for the same replica pool.
- **Model registry**: MLflow tracks `rec-ranker` versions, lineage, and
  promotion gates (detail in `lifecycle/`).
- **Observability**: Prometheus scrapes the service and workers; burn-rate
  and drift alerts fire through Alertmanager (detail in `monitoring/`).

## Why This Pattern

A single-service, in-process retrieval+ranking design was chosen over a
split microservice topology specifically because the 120ms p95 budget
leaves no room for an extra network hop between candidate generation and
ranking. Full trade-off discussion is in `JUSTIFICATION.md` and ADR 0002.
