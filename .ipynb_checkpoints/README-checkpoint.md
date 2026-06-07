# 🛒 Personalized In-App Recommendation Engine (Scenario X)

## Executive Summary
This repository contains the production MLOps design dossier for our B2C Retail Personalized Recommendation Engine. The system serves real-time, personalized product recommendations on every home-screen load, handling a peak traffic volume of 800 Requests Per Second (RPS) within a strict target $p_{95}$ latency budget of 120 ms. Utilizing user browsing and purchase signals from the last 30 days, the engine dynamically personalizes experiences while leveraging an optimized fallback service for cold-start users. The architecture supports continuous, low-risk A/B testing via explicit traffic-splitting rules, backed by an automated CI/CD deployment pipeline, multi-window burn-rate alerts, and an immediate rollback runbook.

---

## Core System Metrics & Financial Guardrails

| Metric / Resource | Specification | Notes / Justification |
| :--- | :--- | :--- |
| **Target Peak Load** | 800 RPS | Based on historical B2C retail traffic peaks |
| **Latency Budget ($p_{95}$)** | $\le 120\text{ ms}$ | End-to-end response time available for inference |
| **Service Level Objective (SLO)**| 99.5% availability, $p_{95}$ latency $\le 100\text{ ms}$ | Leaves a 20 ms safety buffer for API Gateway routing |
| **Model Size** | ~250 MB | Two-Tower Neural Network (ONNX format) |
| **Model Storage Strategy** | Baked-in Image | Packed into the container image for ultra-fast scaling |
| **Hardware Fleet Allocation** | 12x `c6i.xlarge` AWS EC2 Instances | 4 vCPUs, 8 GiB RAM per instance (Compute-optimized) |
| **Estimated Monthly Cost** | \$1,152.00 | Compute costs (~$96/instance/mo) excluding networking |

---

## Repository Architecture Navigation

* 📁 [architecture/](./architecture/) — System topology diagrams, structural trade-offs, and Architectural Decision Records (ADRs).
* 📁 [lifecycle/](./lifecycle/) — ML lifecycle diagrams and declarative model registry gating specifications.
* 📁 [container/](./container/) — Production multi-stage `Dockerfile` and container optimization strategies.
* 📁 [api/](./api/) — OpenAPI 3.1 schema definitions covering sync, batch, and async recommendation contracts.
* 📁 [serving/](./serving/) — Latency calculations, compute footprint capacity models, and load testing configurations.
* 📁 [cicd/](./cicd/) — GitHub Actions automated testing, security scanning, and deployment workflow files.
* 📁 [monitoring/](./monitoring/) — Production alert configurations featuring multi-window error budget burn rates.
* 📁 [runbooks/](./runbooks/) — Step-by-step service recovery and emergency version rollback procedures.

---

## Open Engineering Questions

1. **Feature Store Latency:** What is the exact $p_{95}$ read latency of our upstream feature store when retrieving a user's 30-day historical window under an 800 RPS load? (If it exceeds 30 ms, our 120 ms budget is highly pressured).
2. **A/B Testing Router Location:** Will the A/B traffic splitting be handled at the API Gateway level (e.g., Kong/AWS ALB), or do we need to implement multi-model orchestration directly within our inference application layer?
3. **Cold-Start Fallback Update Cadence:** How frequently must the fallback popularity matrix be computed and delivered to the inference engine to prevent performance degradation for new users?