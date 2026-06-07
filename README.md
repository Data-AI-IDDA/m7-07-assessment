# MLOps System Design | Scenario X: Personalized In-App Recommendations

## Executive Summary

This project outlines the MLOps system for a mobile retail app's personalized recommendation engine. The system is designed to handle a peak traffic load of 800 Requests Per Second (RPS) while keeping the p95 latency under 120 ms end-to-end. To achieve this, we use a Redis feature store to quickly fetch a user's last 30 days of browsing and purchase data, combined with an optimized Triton Inference Server running on a GPU instance. If a user is completely new (cold-start), the system skips the model entirely and instantly serves a cached list of popular items to prevent app lag.

## System Key Numbers

| Metric / Resource          | Target Spec / Choice                | Justification                                           |
| :------------------------- | :---------------------------------- | :------------------------------------------------------ |
| **Peak Throughput**        | 800 RPS                             | App traffic requirement during peak hours.              |
| **p95 Latency Budget**     | 120 ms total (45 ms model-only)     | Leaves 75 ms for network hops and the API gateway.      |
| **Target SLO**             | 99.5% availability, p95 < 50 ms     | Operational limit for the model serving layer itself.   |
| **Model Footprint**        | 1.2 GB (ONNX Quantized)             | Optimized recommendation model size.                    |
| **Hardware Instance**      | AWS `g5.xlarge` (1x NVIDIA A10G)    | Needed for fast parallel matrix operations at 800 RPS.  |
| **Estimated Monthly Cost** | ~$1,100 USD (3x instances multi-AZ) | Built for high availability and basic traffic headroom. |

## Repository Navigation

- [`architecture/`](architecture/architecture.md) - Simple system diagram, pattern choice, and ADRs.
- [`lifecycle/`](lifecycle/model-registry.yaml) - Model governance rules and the registry config file.
- [`container/`](container/Dockerfile) - Multi-stage Dockerfile optimized to keep the image small.
- [`api/`](api/openapi.yaml) - OpenAPI 3.1 file showing sync, batch, and async endpoint designs.
- [`serving/`](serving/capacity-plan.md) - Sizing calculations, SLOs, and load testing steps.
- [`cicd/`](cicd/.github/workflows/deploy-model.yml) - GitHub Actions deployment pipeline.
- [`monitoring/`](monitoring/alerts.yaml) - Alerting rules for error rates, lag, and data drift.
- [`runbooks/`](runbooks/rollback.md) - Step-by-step emergency rollback guide.

## Open Questions

1. **Data Freshness:** How fast do actions on the app get saved into the Redis Feature Store? (We assume under 5 minutes).
2. **A/B Testing:** Will traffic splits be handled by a tool like LaunchDarkly, or do we hardcode percentages in our routing layer?
3. **Cold-Start Rules:** How many clicks or buys does a new user need before we switch them from popular items to personalized recommendations?
