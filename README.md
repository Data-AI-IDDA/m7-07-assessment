# B2C Recommendation System: MLOps System Dossier

This repository presents a production-grade MLOps system design and configuration dossier for **Scenario X (Personalized in-app recommendations)**. The system delivers real-time, personalized product recommendations on home-screen loads under high-scale traffic. It leverages an online inference pattern using a multi-worker FastAPI service that retrieves user feature aggregations (browsing and purchase history) from a low-latency Redis Feature Store, scores candidate items using a LightGBM model, and filters out-of-stock items, guaranteeing a sub-120 ms end-to-end p95 response time for 800 RPS peak load.

---

## 1. Core Architecture Diagram

The system decouples real-time inference serving from high-throughput historical event processing using a dual-path (online/offline) architecture pattern.

```mermaid
graph TD
    Client[Mobile App Client] -->|GET /v1/recommend| Gateway[API Gateway / Envoy]
    Gateway -->|A/B Routing| RecService[FastAPI Inference Service]
    
    subgraph Online Serving
        RecService -->|1. Fetch Features| Redis[(Redis Feature Store)]
        RecService -->|2. Score Candidates| Model[LightGBM Model Engine]
        RecService -->|3. Filter Out-of-Stock| Filter[Business Filtering]
    end

    Client -->|4. Behavioral Events| Kafka[Kafka Event Bus]
    Kafka -->|5. Aggregate| Flink[Flink Stream Job]
    Flink -->|6. Update Features| Redis
    Flink -->|7. Archive| S3[(Historical Data Store)]

    S3 -->|8. Train| Training[Model Training Pipeline]
    Training -->|9. Register| Registry[Model Registry]
    Registry -->|10. Deploy| CICD[GitHub Actions]
    CICD -->|11. Mount Weights| RecService
```

---

## 2. System Key Numbers

The system configurations are sized to support the following business and performance objectives:

| Dimension | Specification | Source / Justification |
| :--- | :--- | :--- |
| **Peak Throughput** | 800 RPS | Business requirement |
| **p95 Latency Budget** | 120 ms (End-to-End) | Business requirement (gateway to client) |
| **Model Footprint** | ~120 MB | LightGBM serialized weights size |
| **Target SLO** | 99.9% Availability, p95 Latency < 120ms | [serving/slos.yaml](file:///c:/Users/aysum/m7-07-assessment/serving/slos.yaml) |
| **Hardware Choice** | AWS EKS: `c6i.2xlarge` nodes, 44 replicas | [serving/capacity-plan.md](file:///c:/Users/aysum/m7-07-assessment/serving/capacity-plan.md) |
| **Monthly Cost Estimate** | ~$1,541 USD | EKS pods + Redis clusters |

---

## 3. Directory Navigation

Use the links below to navigate the core components of the system design dossier:

- **Architecture Choice & ADRs**:
  - [JUSTIFICATION.md](file:///c:/Users/aysum/m7-07-assessment/architecture/JUSTIFICATION.md): Pattern selection rationale (online vs batch) and caching trade-offs.
  - [architecture.md](file:///c:/Users/aysum/m7-07-assessment/architecture/architecture.md): Extended request path details.
  - [ADR 0001: Model Loading Strategy](file:///c:/Users/aysum/m7-07-assessment/architecture/adr/0001-model-loading-strategy.md): Dynamic model mounting vs. image baking.
  - [ADR 0002: Dynamic Traffic Routing](file:///c:/Users/aysum/m7-07-assessment/architecture/adr/0002-ab-testing-traffic-routing.md): API Gateway-level traffic splitting for A/B tests.
- **Model Lifecycle**:
  - [lifecycle.md](file:///c:/Users/aysum/m7-07-assessment/lifecycle/lifecycle.md): Visual state diagram of model stages from validation to rollback.
  - [model-registry.yaml](file:///c:/Users/aysum/m7-07-assessment/lifecycle/model-registry.yaml): Declarative gates, sign-offs, and verification thresholds.
- **Packaging & Serving Configuration**:
  - [Dockerfile](file:///c:/Users/aysum/m7-07-assessment/container/Dockerfile): Secure, multi-stage runner image config.
  - [container/README.md](file:///c:/Users/aysum/m7-07-assessment/container/README.md): Container strategies and size estimations.
  - [capacity-plan.md](file:///c:/Users/aysum/m7-07-assessment/serving/capacity-plan.md): CPU core calculations and pod packing equations.
  - [slos.yaml](file:///c:/Users/aysum/m7-07-assessment/serving/slos.yaml): Definition of availability and latency SLIs/SLOs.
  - [load-test-plan.md](file:///c:/Users/aysum/m7-07-assessment/serving/load-test-plan.md): k6 stress profile testing scenarios.
- **API Contract**:
  - [openapi.yaml](file:///c:/Users/aysum/m7-07-assessment/api/openapi.yaml): Full OpenAPI 3.1.0 spec defining sync, batch, and async recommendation paths.
  - [api/examples/](file:///c:/Users/aysum/m7-07-assessment/api/examples/): JSON request/response mock payloads.
- **CI/CD, Monitoring & Runbooks**:
  - [deploy-model.yml](file:///c:/Users/aysum/m7-07-assessment/cicd/.github/workflows/deploy-model.yml): GitHub Actions deployment pipeline (canary promotion and automated validation).
  - [alerts.yaml](file:///c:/Users/aysum/m7-07-assessment/monitoring/alerts.yaml): Prometheus rules (burn rate alerts, feature drift, and version mismatch alerts).
  - [rollback.md](file:///c:/Users/aysum/m7-07-assessment/runbooks/rollback.md): On-call rollback checklist.

---

## 4. Open Questions

Before kickstarting build tasks on Monday morning, the following design parameters must be finalized with adjacent engineering teams:

1. **Catalog API Constraints**: What is the SLA, error profile, and connection pool capability of the inventory catalog API used for checking item stock availability during post-processing? If this API cannot guarantee sub-10ms response times at 800 RPS, we must implement an in-memory Redis lookup cache for stock metadata.
2. **A/B Test Routing Hashing**: How do we want to handle the user ID hashing salt for A/B testing splits to ensure that users do not experience correlation across different experimental slots (e.g. recommendation A/B test vs checkout layout A/B test)?
3. **Data Residency & PII Policies**: Are there privacy or compliance rules (such as GDPR/CCPA) that restrict logging recommendation outputs containing raw product IDs linked directly to user session tokens? If so, we must encrypt logs or mask identifiers prior to event-stream dispatch.
