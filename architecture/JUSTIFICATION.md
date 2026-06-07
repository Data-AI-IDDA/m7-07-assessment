# Architecture Justification

## Pattern Chosen: Event-Driven Microservices on EKS with Kafka Backbone

### Why Event-Driven?

The primary driver is the **regulated audit requirement**: every prediction must be traceable end-to-end. An event-driven architecture with Kafka as the backbone means every state transition (study ingested → inference requested → result produced) is a durable, ordered, replayable message. The Audit Logger service consumes all topics and writes immutable records to RDS PostgreSQL. This gives us a complete audit trail without any service needing to explicitly call an audit API — the log is a first-class side-effect of the architecture, not an afterthought.

A synchronous RPC chain (REST calls between services) would require each service to explicitly forward audit data, creating coupling and missing-audit risk. A Kafka-based design makes audit omission structurally impossible: if inference ran, the Kafka event existed, and the Audit Logger will have consumed it.

### Why Hybrid Sync + Async?

The 4-second p95 latency budget is achievable for sync requests, but the 80 MB DICOM upload must happen before inference begins. We decouple upload from inference: clients upload to S3 via pre-signed URL (not through our API), then call the triage endpoint with a study reference. This reduces the API's latency exposure to: Kafka publish + Triton fetch-from-S3 + GPU inference + RDS write + response, which fits within the 4-second budget (see `serving/capacity-plan.md` for the breakdown).

Async endpoints serve batch and non-urgent workflows. Radiologists reviewing routine studies do not need sub-4-second responses; they need reliable delivery and a daily worklist. The batch endpoint handles this without competing for GPU resources with urgent cases.

### Why Triton Inference Server?

NVIDIA Triton is the de facto standard for GPU-accelerated inference in medical imaging. It provides:

- **Dynamic batching**: groups concurrent requests into GPU batches automatically, improving throughput at peak load (100 studies/min)
- **Model versioning**: Triton's model repository format maps cleanly to our MLflow + S3 promotion workflow
- **gRPC + HTTP**: the Ingestion Service communicates via gRPC (lower overhead) while external clients use the REST API
- **Multiple backends**: supports ONNX Runtime, TensorRT, and PyTorch, giving us flexibility in model format without changing the serving layer

The alternative (custom FastAPI + ONNX Runtime) would require implementing batching, concurrent request management, and model versioning from scratch — unnecessary complexity for a regulated production system.

### Why Single-Region S3 (eu-west-1)?

Data residency compliance requires that patient imaging data does not leave the designated jurisdiction. Single-region S3 with no cross-region replication is the simplest, most auditable enforcement mechanism: AWS guarantees data never leaves eu-west-1 by default. There is no configuration to accidentally enable replication. This is verifiable in AWS Config and CloudTrail.

The trade-off is single-region availability. We mitigate this with:
- S3's 11-nines durability within the region (multi-AZ by default)
- RDS Multi-AZ for the audit and results database
- EKS worker nodes spread across 3 AZs in eu-west-1

Full multi-region DR is out of scope until data residency counsel explicitly permits cross-border replication with appropriate safeguards (see ADR-0002).

### Why MLflow + AWS CodePipeline for Model Registry?

Regulated model promotion requires a signed, timestamped approval record. MLflow provides rich experiment tracking and model lineage. AWS CodePipeline's manual approval stage creates a tamper-evident approval record in CloudTrail (approver identity, timestamp, comment) that satisfies clinical validation sign-off requirements.

Neither tool alone is sufficient: MLflow lacks native IAM-based approval audit; CodePipeline alone lacks model metadata and lineage. The combination gives us the best of both.

### Why EKS + Amazon MSK?

EKS is the natural fit for GPU workloads (native NVIDIA device plugin, node pools with `g4dn.xlarge` instances) and provides the Kubernetes-native autoscaling (HPA + Cluster Autoscaler) needed to scale Triton workers from 2 to 4 replicas at peak without over-provisioning baseline capacity.

Amazon MSK (managed Kafka) offloads broker operations, patching, and replication management. In a regulated environment, MSK's CloudTrail integration means all administrative Kafka operations are auditable without additional tooling. Self-hosted Kafka would require the team to operate broker quorums — operational risk not justified at this traffic scale.

## Trade-off Summary

| Decision | Chosen | Rejected | Key Reason |
|----------|--------|----------|------------|
| Architecture | Event-driven (Kafka) | Synchronous RPC | Audit trail as structural guarantee |
| Inference flow | Hybrid sync+async | Async-only | 4s latency SLO for urgent cases |
| Model serving | Triton | FastAPI+ONNX | GPU batching + built-in versioning |
| Storage | Single-region S3 | Multi-region S3 | Data residency compliance |
| Registry | MLflow + CodePipeline | SageMaker Registry | MLflow flexibility + CodePipeline audit |
| GPU | g4dn.xlarge (T4) | g5.xlarge (A10G) | Sufficient throughput at ~50% lower cost |
| Orchestration | EKS + MSK | ECS + MSK | GPU node pools + K8s autoscaling |
