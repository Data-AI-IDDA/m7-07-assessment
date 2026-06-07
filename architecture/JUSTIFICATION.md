# Architectural Justification

## Pattern: Asynchronous Worker-Queue
Given the scenario's requirement to process medical imaging studies up to 80MB within a 4-second p95 budget, a synchronous request-response pattern is unsuitable. Synchronous processing would lead to connection timeouts at the API Gateway and poor scalability during peak bursts (100 studies/minute).

### Key Trade-offs
1. **Latency vs. Reliability:** By moving to an async queue, we introduce a slight overhead (queueing time), but we gain the ability to retry failed jobs automatically and absorb traffic spikes without dropping requests.
2. **Blob Storage (S3) vs. Memory:** Large DICOM files are persisted to encrypted S3 buckets immediately upon ingestion. This ensures that the inference worker can pull only the necessary data and maintains a durable audit trail of the raw input.
3. **Decoupled Audit Logging:** Every inference step (ingestion, queueing, processing, result generation) is logged to a centralized audit database. This is a mandatory requirement for regulated healthcare environments to ensure traceability of the triage decision.

## Hardware Selection: AWS g4dn.xlarge
We selected the **g4dn.xlarge** instance family (NVIDIA T4 GPUs). 
- **Cost:** Most cost-effective GPU instance for inference.
- **Latency:** The T4 provides Tensor Core acceleration which is critical for meeting the 4-second budget when processing multi-slice DICOM studies.
- **Memory:** 16GB of system RAM and 16GB of VRAM allows us to keep the model and several image slices in memory simultaneously during preprocessing.

## Compliance & Security
- **Encryption:** All data is encrypted at rest (S3 AES-256) and in transit (TLS 1.3).
- **Identity:** Access is managed via IAM roles with least-privilege principles.
- **Auditability:** The Model Registry tracks which specific model version produced every score, linked by a unique **correlation_id**.
