# System Architecture — Medical-Imaging Triage Assistant

## Architecture Diagram

```mermaid
graph TB
    subgraph Client["Client Layer (RIS / PACS)"]
        C1[Radiologist Workstation]
    end

    subgraph VPC["AWS eu-west-1 — Single VPC"]

        subgraph Ingestion["Ingestion Layer (EKS)"]
            AG[ALB — API Gateway]
            IS[DICOM Ingestion Service\nFastAPI · EKS pod]
        end

        subgraph Storage["Storage Layer"]
            S3[(S3 Bucket\nDICOM Store\neu-west-1 only\nSSE-S3 encrypted)]
            RDS[(RDS PostgreSQL\nAudit Records\n+ Triage Results)]
        end

        subgraph Streaming["Event Backbone"]
            MSK[Amazon MSK\nKafka 3.x\n3-broker cluster]
        end

        subgraph Inference["Inference Layer (EKS GPU Node Pool)"]
            TW1[Triton Worker Pod 1\ng4dn.xlarge · T4 GPU]
            TW2[Triton Worker Pod 2\ng4dn.xlarge · T4 GPU]
            TW3[Triton Worker Pod 3\ng4dn.xlarge · T4 GPU\nautoscaled]
        end

        subgraph Audit["Compliance Layer (EKS)"]
            AL[Audit Logger Service\nEKS pod]
        end

        subgraph Notify["Notification Layer (EKS)"]
            NS[Notification Service\nWebhook / SSE]
        end

        subgraph Registry["Model Registry"]
            MLF[MLflow Tracking Server\nEKS pod]
            S3M[(S3 Bucket\nModel Artifacts\neu-west-1 only)]
        end

    end

    subgraph CICD["CI/CD"]
        CP[AWS CodePipeline\nManual Approval Gate]
    end

    C1 -->|"① Upload DICOM\n(pre-signed S3 URL)"| S3
    C1 -->|"② POST /v1/studies/{id}/triage\nBearer token"| AG
    AG --> IS
    IS -->|"③ Validate study\nPublish: dicom.ingested"| MSK
    MSK -->|"④ Consume: inference.requested"| TW1
    MSK -->|"④ Consume: inference.requested"| TW2
    TW1 -->|"⑤ Fetch DICOM slices"| S3
    TW2 -->|"⑤ Fetch DICOM slices"| S3
    TW1 -->|"⑥ Write urgency score"| RDS
    TW1 -->|"⑦ Publish: inference.completed"| MSK
    MSK -->|"⑧ Consume ALL events"| AL
    AL -->|"⑨ Write immutable\naudit record"| RDS
    MSK -->|"⑩ Consume: inference.completed"| NS
    NS -->|"⑪ Webhook / push\nto workstation"| C1
    TW1 -.->|"Load model\nartifacts at startup"| S3M
    TW2 -.->|"Load model\nartifacts at startup"| S3M
    MLF -->|"Promote model\nto S3 model repo"| S3M
    CP -->|"Manual sign-off\ngates promotion"| MLF
```

## Data Flow — Step by Step

| Step | Actor | Action | Kafka Topic |
|------|-------|--------|-------------|
| ① | Client | Uploads DICOM to S3 via pre-signed URL | — |
| ② | Client | Calls `POST /v1/studies/{id}/triage` | — |
| ③ | Ingestion Service | Validates study ID, publishes event | `dicom.ingested` |
| ④ | Triton Worker | Consumes event, starts inference pipeline | `inference.requested` |
| ⑤ | Triton Worker | Fetches DICOM slices from S3 | — |
| ⑥ | Triton Worker | Writes urgency score to RDS | — |
| ⑦ | Triton Worker | Publishes result | `inference.completed` |
| ⑧ | Audit Logger | Consumes every event on all topics | `audit.events` |
| ⑨ | Audit Logger | Writes immutable audit record | — |
| ⑩ | Notification Service | Consumes result event | `inference.completed` |
| ⑪ | Notification Service | Pushes result to client via webhook/SSE | — |

## Kafka Topics

| Topic | Producers | Consumers | Retention |
|-------|-----------|-----------|-----------|
| `dicom.ingested` | Ingestion Service | Triton Workers | 7 days |
| `inference.requested` | Ingestion Service | Triton Workers | 7 days |
| `inference.completed` | Triton Workers | Notification Service, Audit Logger | 7 days |
| `audit.events` | All services | Audit Logger | 365 days (compliance) |

## Sync vs Async Flow

```
SYNC (urgent triage):
  Client → ALB → Ingestion → Kafka → Triton → RDS → response in ≤4s p95

ASYNC (batch / routine):
  Client → POST /v1/studies/batch → job_id returned immediately
  Triton processes → Client polls GET /v1/studies/batch/{job_id}
                  OR receives webhook when complete

BATCH (scheduled bulk):
  Nightly job → POST /v1/studies/batch with list of study_ids
  Results aggregated → daily radiologist worklist
```
