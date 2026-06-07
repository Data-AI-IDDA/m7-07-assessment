# Medical-Imaging Triage Assistant — MLOps Design Dossier

## Executive Summary

This repository contains the complete MLOps design for a medical-imaging triage assistant (Scenario Z). The system accepts chest X-ray DICOM studies from radiology information systems (RIS), scores each study's urgency using a GPU-accelerated deep learning model, and routes the result back to radiologists for prioritised review. The architecture is event-driven, with Amazon MSK (Kafka) as the backbone: every state transition — study ingested, inference requested, result produced — is a durable Kafka event. An independent Audit Logger consumes all topics and writes immutable records to RDS PostgreSQL, making audit compliance a structural property of the architecture rather than an operational discipline. The regulated environment is served by single-region AWS eu-west-1 storage (data residency), MLflow model versioning with AWS CodePipeline approval gates (sign-off), and a comprehensive SLO + burn-rate alert stack (observability).

---

## Key Numbers

| Parameter | Value |
|-----------|-------|
| Average throughput | 30 studies / minute (0.50 RPS) |
| Peak throughput | 100 studies / minute (1.67 RPS) |
| Payload per study | up to 80 MB (DICOM multi-slice) |
| p95 latency budget | 4,000 ms (estimated actual: ~2,150 ms) |
| p99 latency budget | 8,000 ms |
| Availability SLO | 99.9% (≤ 43.8 min downtime / month) |
| Audit completeness SLO | 99.99% |
| Model serving | NVIDIA Triton on `g4dn.xlarge` (T4 GPU) |
| Model size | ~300 MB ONNX (mounted from S3, not baked) |
| Baseline replicas | 2 Triton pods (autoscale to 4 at peak) |
| Monthly cost estimate | ~$2,282 (on-demand; ~$1,400 with 1-yr reserved GPU) |
| Data residency | AWS eu-west-1 only; no cross-region replication |

---

## Architecture Diagram

```mermaid
graph TB
    subgraph Client["Client Layer (RIS / PACS)"]
        C1[Radiologist Workstation]
    end
    subgraph VPC["AWS eu-west-1 — Single VPC"]
        AG[ALB] --> IS[Ingestion Service]
        IS --> MSK[Amazon MSK / Kafka]
        MSK --> TW[Triton Workers\ng4dn.xlarge × 2-4]
        MSK --> AL[Audit Logger]
        MSK --> NS[Notification Service]
        TW --> S3[(DICOM S3\neu-west-1)]
        TW --> RDS[(RDS PostgreSQL)]
        AL --> RDS
        MLF[MLflow Registry] -.-> TW
    end
    C1 -->|Upload DICOM| S3
    C1 -->|POST /triage| AG
    NS -->|Webhook result| C1
```

Full diagram with numbered data-flow steps: [architecture/architecture.md](architecture/architecture.md)

---

## Navigation

| Area | Primary Artifact |
|------|-----------------|
| Architecture diagram + data flow | [architecture/architecture.md](architecture/architecture.md) |
| Pattern justification + trade-off table | [architecture/JUSTIFICATION.md](architecture/JUSTIFICATION.md) |
| ADR: Event-driven Kafka backbone | [architecture/adr/0001-event-driven-kafka-backbone.md](architecture/adr/0001-event-driven-kafka-backbone.md) |
| ADR: Single-region S3 data residency | [architecture/adr/0002-single-region-s3-data-residency.md](architecture/adr/0002-single-region-s3-data-residency.md) |
| MLOps lifecycle diagram + stage gates | [lifecycle/lifecycle.md](lifecycle/lifecycle.md) |
| Model registry specification | [lifecycle/model-registry.yaml](lifecycle/model-registry.yaml) |
| Dockerfile (multi-stage, mount strategy) | [container/Dockerfile](container/Dockerfile) |
| Container image plan | [container/README.md](container/README.md) |
| OpenAPI 3.1 contract | [api/openapi.yaml](api/openapi.yaml) |
| Sample request/response payloads | [api/examples/](api/examples/) |
| Capacity plan + replica math | [serving/capacity-plan.md](serving/capacity-plan.md) |
| SLO definitions (4 SLOs) | [serving/slos.yaml](serving/slos.yaml) |
| Load test plan (5 scenarios, k6) | [serving/load-test-plan.md](serving/load-test-plan.md) |
| CI/CD pipeline (6-stage GitHub Actions) | [cicd/.github/workflows/deploy-model.yml](cicd/.github/workflows/deploy-model.yml) |
| Monitoring alerts (burn-rate + model integrity) | [monitoring/alerts.yaml](monitoring/alerts.yaml) |
| Rollback runbook | [runbooks/rollback.md](runbooks/rollback.md) |

---

## Coherence Guarantees

The following cross-artifact invariants are intentional and verified:

- **RPS consistency:** `serving/capacity-plan.md` and `serving/slos.yaml` both declare 100 studies/min peak, 1.67 RPS, p95 ≤ 4,000 ms.
- **X-Model-Version traceability:** The `X-Model-Version` response header defined in `api/openapi.yaml` is the exact metric source for the `XrayTriageModelVersionMismatch` alert in `monitoring/alerts.yaml`.
- **Rollback thresholds match alerts:** `runbooks/rollback.md` Step 2 references the `XrayTriageModelVersionMismatch > 0` threshold, which matches the alert definition in `monitoring/alerts.yaml`.
- **Bake vs mount consistency:** `container/Dockerfile` uses S3 model mount; `serving/capacity-plan.md` accounts for 15-second model sync at pod startup; `lifecycle/model-registry.yaml` specifies `triton-repo` S3 path.
- **Image tag scheme:** CI/CD pipeline tags images `{git_sha}-{model_version}`; `lifecycle/model-registry.yaml` declares `image_tag_format: "{git_sha}-{model_version}"`.

---

## Open Questions

1. **DICOM upload ownership:** The current design requires clients to upload DICOM to S3 via pre-signed URL before calling the triage API. This requires RIS vendors to integrate with S3 directly. If vendors cannot do this, we need a DICOM ingestion proxy (adds ~500 ms to latency budget and increases API complexity). Needs confirmation with the RIS integration team before implementation.

2. **Jurisdiction granularity of data residency:** The current design guarantees EU-level data residency (eu-west-1). Some hospital contracts may require country-level residency (e.g., data cannot leave Ireland). AWS eu-west-1 is Ireland — this is likely sufficient, but legal must confirm. If a customer requires Germany-only residency, we need eu-central-1 and separate per-customer deployment.

3. **Radiologist feedback loop latency:** The drift detection SLO (`XrayTriageModelDriftDetected`) depends on radiologist-confirmed urgency labels flowing back into the system. The mechanism for this feedback (RIS integration, manual labelling portal, or structured override API) is unspecified. Without it, drift detection has no ground truth signal. This must be designed before the first model version goes stale.
