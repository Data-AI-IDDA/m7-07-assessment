# Recommendation System Architecture (Scenario X)

This document describes the high-level architecture of the Personalized In-App Recommendation system designed to handle a peak load of 800 RPS with a p95 latency budget of 120 ms end-to-end.

## Core Architecture Diagram

The system employs a dual-path (online/offline) architecture pattern to decouple low-latency model inference from high-throughput streaming feature aggregation.

```mermaid
graph TD
    %% Clients and Gateway
    Client[Mobile App Client] -->|HTTP GET /v1/recommend| Gateway[API Gateway / Envoy]
    
    %% Online Inference Path
    Gateway -->|Header-based A/B Routing| RecService[FastAPI Inference Service]
    
    subgraph Online Inference Cluster (EKS)
        RecService -->|1. Fetch Features (Redis Query)| Redis[(Redis Online Feature Store)]
        RecService -->|2. Score & Rank Candidates| InferenceEngine[LightGBM Model Scoring Engine]
        RecService -->|3. Filter Out-of-Stock / Duplicates| FilterEngine[Filtering & Post-processing]
    end

    %% Data Pipeline / Offline Path
    Client -->|4. Behavioral Events| EventBus[Kafka / Event Stream]
    EventBus -->|5. Aggregate & Process| StreamProc[Flink / Spark Streaming]
    StreamProc -->|6. Write Online Features| Redis
    StreamProc -->|7. Archive Historical Data| OfflineStore[(S3 / Parquet Feature Store)]

    %% Training & Registry Path
    OfflineStore -->|8. Model Training| TrainPipeline[Airflow / MLflow Training]
    TrainPipeline -->|9. Register Model| ModelRegistry[MLflow Model Registry]
    ModelRegistry -->|10. Promotion / Deploy| CICD[GitHub Actions CI/CD]
    CICD -->|11. Pull & Mount Weight Artifacts| RecService

    %% Styling
    classDef online fill:#d4edda,stroke:#28a745,stroke-width:2px;
    classDef offline fill:#fff3cd,stroke:#ffc107,stroke-width:2px;
    classDef infra fill:#e8f4fd,stroke:#007bff,stroke-width:2px;
    
    class RecService,Redis,InferenceEngine,FilterEngine online;
    class EventBus,StreamProc,OfflineStore,TrainPipeline offline;
    class Gateway,ModelRegistry,CICD infra;
```

## Data & Request Flow Summary

1. **Request Ingestion**: The client requests home-screen recommendations. The API Gateway routes the request to a specific version of the Recommendation Service according to dynamic A/B routing policies.
2. **Context Enrichment**: The Recommendation Service fetches the user's last 30-day browsing and purchase summary from the low-latency **Redis Online Feature Store** (< 20 ms).
3. **Inference**: User features and dynamic candidate items are passed to the **Model Scoring Engine** containing the active LightGBM model. 
4. **Cold-Start Handling**: If the Redis lookup returns no features (new user), a cached set of demographic-based popular/trending items is returned immediately as a fallback, skipping the model inference step to conserve compute and ensure a fast response.
5. **Telemetry & Feedback**: Inference logs containing inputs, outputs, and the `X-Model-Version` header are sent asynchronously to the Event Bus to close the loop for model performance monitoring and future training.
