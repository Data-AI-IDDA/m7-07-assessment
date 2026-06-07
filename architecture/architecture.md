# Architecture Diagram

```mermaid
graph TD
    subgraph "External"
        RW[Radiology Workflow Tool]
    end

    subgraph "Cloud Ingestion Layer (DMZ)"
        AGW[API Gateway]
        IAM[Identity & Access Mgmt]
    end

    subgraph "Processing Tier (Internal VPC)"
        API[Ingestion Service]
        S3[(DICOM Blob Store)]
        Queue[[Task Queue - SQS]]
        Worker[Inference Worker - GPU]
        ModelRegistry[(Model Registry)]
    end

    subgraph "Persistence & Audit"
        DB[(Audit & Results DB)]
        Log[Audit Trail / Logs]
    end

    RW -->|1. Submit Study| AGW
    AGW -->|Auth Check| IAM
    AGW -->|2. Forward| API
    API -->|3. Save Slices| S3
    API -->|4. Queue Job| Queue
    Queue -->|5. Fetch Job| Worker
    ModelRegistry -->|Load Model| Worker
    S3 -->|6. Download| Worker
    Worker -->|7. Urgency Score| DB
    Worker -->|8. Log Transaction| Log
    DB -.->|9. Notification| RW
```
