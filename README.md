# Medical-Imaging Triage Assistant | MLOps System

## Executive Summary
This repository contains the MLOps deployment architecture for a regulated Medical-Imaging Triage Assistant (Scenario Z). The system evaluates chest X-ray studies (up to 80 MB in size) to generate an urgency score, routing critical cases to radiologists faster. To handle the large DICOM payloads and meet the strict 4-second p95 latency budget, the architecture utilizes a presigned-URL upload pattern for the images, followed by an asynchronous inference queue.

## Architecture Diagram
![Architecture Diagram](./architecture/architecture.png)
*(See `architecture/architecture.md` for Mermaid source).*

## Key Numbers
| Metric | Value |
| :--- | :--- |
| **Target Average RPS** | ~0.5 RPS (30 studies/minute) |
| **Target Peak RPS** | ~1.6 RPS (100 studies/minute) |
| **Latency Budget** | p95 < 4.0 seconds |
| **Payload Size** | Up to 80 MB per study |
| **Model Hosting** | Mounted volume (Persistent Volume Claim) |
| **Compute / Cost** | Kubernetes (CPU-optimized nodes), ~$350/month |

## Navigation
* [Architecture & Trade-offs](./architecture/JUSTIFICATION.md)
* [Lifecycle & Registry](./lifecycle/lifecycle.md)
* [Container Plan](./container/README.md)
* [API Contract](./api/openapi.yaml)
* [Capacity & SLOs](./serving/capacity-plan.md)
* [CI/CD Deployment](./cicd/.github/workflows/deploy-model.yml)
* [Monitoring & Alerts](./monitoring/alerts.yaml)
* [Rollback Runbook](./runbooks/rollback.md)

## Open Questions for the Product Team
1. **Data Residency:** Do the cloud storage buckets for DICOM images need to be restricted to specific geographic regions to comply with local healthcare data regulations?
2. **Audit Retention:** How long must the inference logs and `X-Model-Version` tags be retained in cold storage for regulatory compliance?