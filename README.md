# Scenario Z: Medical-Imaging Triage Assistant

## Executive Summary
The Medical-Imaging Triage Assistant is a high-reliability MLOps system designed for a regulated B2B healthcare environment. It automatically analyzes chest X-ray DICOM studies to provide an urgency score, allowing radiology workflows to prioritize life-threatening findings. The system is engineered to handle large binary payloads (up to 80MB) with a p95 latency of 4 seconds, ensuring timely triage without compromising the stringent auditability and data residency requirements essential for medical software.

## Architecture Overview
The system follows an asynchronous processing pattern for inference to handle large DICOM studies without blocking the main radiology workflow tool. An API Gateway handles authentication and study ingestion, while a dedicated inference worker processes the images.

[View Architecture Diagram](./architecture/architecture.md)

## Key System Metrics
| Metric | Target Objective |
| :--- | :--- |
| **Peak Throughput** | 100 studies / minute (1.67 RPS) |
| **p95 Latency Budget** | 4.0 Seconds (Ingestion to Score) |
| **Availability SLO** | 99.9% Up-time |
| **Model Size** | ~450 MB (Quantized CNN) |
| **Hardware** | AWS g4dn.xlarge (NVIDIA T4, 4 vCPU, 16GB RAM) |
| **Monthly Cost Est.** | ~$1,450 USD (Production Cluster + Registry + Logs) |

## Navigation
- [**Architecture**](./architecture/): System design, justifications, and ADRs.
- [**Lifecycle**](./lifecycle/): Model promotion gates and registry schema.
- [**Container**](./container/): Multi-stage Dockerfile and image strategy.
- [**API Contract**](./api/): OpenAPI 3.1 specification and payload examples.
- [**Serving**](./serving/): Capacity planning, SLOs, and load test strategy.
- [**CI/CD**](./cicd/): Deployment workflows and automated gates.
- [**Monitoring**](./monitoring/): Alerting rules and burn-rate tracking.
- [**Runbooks**](./runbooks/): Rollback procedures and incident response.

## Open Questions
1. **Data Residency Compliance:** Does the local cloud region support the specific hardware (T4 GPUs) required for the p95 latency targets, or must we implement cross-region inference with strict data masking?
2. **DICOM Slice Selection:** Will the model process all slices in a study (up to 80MB) or a pre-selected set of representative slices provided by the ingestion layer?
3. **Audit Trail Storage:** Are there specific legal requirements for the retention period of the raw inference inputs (images) vs. the audit logs of the model's prediction?
