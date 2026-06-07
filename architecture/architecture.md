# System Architecture

The recommendation system implements a **Real-Time Online Inference with Feature Store** pattern. Features are ingested both asynchronously (batch updates for past purchases) and near-real-time (browsing tracking signals) into a central store to ensure millisecond retrieval speeds during home-screen application requests.

## Mermaid Topology Diagram

```mermaid
graph TD
    User([Mobile Client App]) -->|1. Request Home Screen: 800 RPS| Gateway[API Gateway / Envoy]
    Gateway -->|2. Route Inference / Injects X-Model-Version| ServeLayer[Triton Serving Pods]

    subgraph Serving Infrastructure
        ServeLayer -->|3. Fetch Contextual Signals| Redis[(Redis Feature Store)]
        ServeLayer -->|4. Forward Ingestion Payloads| Kafka[[Kafka Event Streaming]]
    end

    subgraph Offline & Event Processing
        Kafka -->|Async Streaming Stream| Flink[Flink Feature Processor]
        Flink -->|Write-back Features| Redis
        DataLake[(Snowflake Data Warehouse)] -->|Daily Batch Re-train| TrainingPipeline[Airflow / Kubeflow]
        TrainingPipeline -->|5. Push Validated Model Artifacts| Registry[(Model Registry)]
    end

    Registry -->|6. GitOps Automated Sync| ServeLayer
```
