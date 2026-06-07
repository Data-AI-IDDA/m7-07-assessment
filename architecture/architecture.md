# System Architecture Topology

The following Mermaid diagram outlines the real-time request lifecycle for the Personalized Recommendation Engine. It highlights the microsecond-level interactions required between the Client, API Gateway, Inference Service, Redis Feature Cache, and the fallback pipeline.

```mermaid
graph TD
    User([📱 Mobile Client]) -->|1. HTTP POST /v1/recommendations<br>Latency Budget: 120ms| GW[Reverse Proxy / API Gateway]
    
    subgraph Compute Fleet [EKS Cluster / EC2 Autoscaling Fleet]
        GW -->|2. Route Request| Inf[Inference Service Pod]
        Inf -->|3. Fetch Last 30d History<br>Target: < 15ms| Cache[(Redis Cluster / Feature Store)]
        
        subgraph Model Orchestration
            Inf -->|4a. User History Found| Model[Baked-in Two-Tower Model<br>ONNX Runtime]
            Inf -->|4b. Cold Start / Cache Miss| Fallback[In-Memory Fallback Router<br>Popularity Matrix]
        end
    end

    subgraph Offline Platform [Async Control Plane]
        DB[(Production DB)] -->|ETL / Feature Pipeline| Cache
        Registry[Model Registry] -->|CI/CD Image Build| Inf
    end

    Model -->|5a. Top K Scores| Inf
    Fallback -->|5b. Popular Products| Inf
    Inf -->|6. Return Payload + X-Model-Version| GW
    GW -->|7. JSON Response| User