# Capacity Plan — Medical-Imaging Triage Assistant

## Target Load (matches slos.yaml)

| Metric | Value |
|--------|-------|
| Average throughput | 30 studies / minute (0.50 RPS) |
| Peak throughput | 100 studies / minute (1.67 RPS) |
| Payload per study | up to 80 MB DICOM (multi-slice) |
| p95 latency budget | 4,000 ms end-to-end |
| p99 latency budget | 8,000 ms end-to-end |
| Availability target | 99.9% (≤ 43.8 min downtime / month) |

## Latency Budget Breakdown (Sync Endpoint, p95)

DICOM upload to S3 happens before the API call (pre-signed URL). The 4-second budget covers the inference pipeline only.

| Step | Estimate (p95) | Notes |
|------|---------------|-------|
| ALB → Ingestion Service | 20 ms | TLS overhead, minimal payload (JSON) |
| Input validation + Kafka publish | 50 ms | `dicom.ingested` event |
| Kafka consumer lag | 80 ms | MSK, same-region, 3-broker cluster |
| S3 DICOM fetch | 800 ms | 80 MB @ ~800 Mbps VPC endpoint throughput |
| DICOM pre-processing (CPU) | 500 ms | pydicom decode, normalise, tensor prep |
| Triton GPU inference | 620 ms | T4, ONNX, batch size 1 (measured in benchmark) |
| RDS write (result + audit trigger) | 30 ms | PostgreSQL Multi-AZ, same AZ as worker |
| Kafka publish (result) | 30 ms | `inference.completed` event |
| Ingestion → client response | 20 ms | |
| **Total (p95)** | **2,150 ms** | **1,850 ms headroom below 4,000 ms budget** |

The 4-second budget is conservative. At p99, adding 2× the tail on S3 fetch and inference brings the estimate to ~3,800 ms — still within the 8-second p99 target.

## GPU Throughput Analysis

**Instance:** `g4dn.xlarge` — 1× NVIDIA T4 (16 GB), 4 vCPU, 16 GB RAM  
**Model:** ONNX, chest X-ray urgency scorer, ~300 MB weights

### Per-replica throughput (Triton dynamic batching, batch size 4)

| Phase | Time per batch (4 studies) |
|-------|---------------------------|
| DICOM fetch (parallel, 4 studies) | 900 ms (bounded by S3 bandwidth) |
| Preprocessing (4 tensors, CPU) | 600 ms |
| GPU inference (batch=4) | 700 ms (T4 batch efficiency) |
| Write + publish (parallel) | 60 ms |
| **Total per batch** | **2,260 ms** |
| **Throughput per replica** | **4 / 2.26s ≈ 1.77 studies/sec = 106 studies/min** |

One replica can theoretically handle peak load (100 studies/min). We run a minimum of two for high availability.

### Replica Sizing

| Scenario | RPS | Replicas needed | Deployed |
|----------|-----|-----------------|---------|
| Baseline (average) | 0.50 | 1 | 2 (HA minimum) |
| Peak | 1.67 | 1 | 2 |
| Peak + 1 replica failure | 1.67 | 2 | 2 → autoscale to 3 |
| 2× traffic spike | 3.33 | 2 | Autoscale to 4 |

**Autoscaling:** HPA on GPU utilisation (DCGM metric `DCGM_FI_DEV_GPU_UTIL`). Scale-out at 70% GPU utilisation; scale-in at 30%. Min replicas: 2. Max replicas: 4.

### Ingestion Service (CPU, non-GPU)

- `c6i.large` equivalent EKS node (2 vCPU, 4 GB)
- Handles validation, Kafka publish, response — no compute-intensive work
- 3 replicas (HA across 3 AZs), HPA on CPU > 60%

## Hardware Configuration

| Component | Instance | Count | Role |
|-----------|----------|-------|------|
| Triton Workers | `g4dn.xlarge` | 2–4 (autoscaled) | GPU inference |
| Ingestion / API | `c6i.large` (EKS node) | 2 | Request handling |
| MSK Brokers | `kafka.m5.large` | 3 | Event backbone |
| RDS PostgreSQL | `db.r6g.large` Multi-AZ | 1 primary + 1 standby | Audit + results |
| EKS Control Plane | AWS managed | — | Kubernetes |

## Monthly Cost Estimate (eu-west-1, on-demand)

| Component | Unit Cost | Units | Monthly |
|-----------|-----------|-------|---------|
| `g4dn.xlarge` (2 baseline) | $0.526/hr | 2 × 730 hr | $768 |
| `g4dn.xlarge` (autoscale overage ~10%) | $0.526/hr | 0.2 × 730 hr | $77 |
| `c6i.large` × 2 | $0.085/hr | 2 × 730 hr | $124 |
| MSK `kafka.m5.large` × 3 | $0.096/hr | 3 × 730 hr | $210 |
| RDS `db.r6g.large` Multi-AZ | $0.26/hr | 730 hr | $190 |
| EKS control plane | $0.10/hr | 730 hr | $73 |
| S3 storage (30 TB DICOM archive, 90-day window) | $0.023/GB | 30,000 GB | $690 |
| S3 requests + data transfer (VPC internal) | — | — | ~$50 |
| CloudWatch + CloudTrail | — | — | ~$100 |
| **Total estimate** | | | **~$2,282/month** |

Cost optimisation path: Reserved Instances for `g4dn.xlarge` at 1-year commitment reduces GPU cost by ~37% (~$860 saving/month).

## Model: Bake vs Mount (consistent with container/README.md)

Model weights are **mounted from S3 at pod startup** (`sync_model.sh`). The Docker image is reused across model versions. Pod startup time includes ~15 seconds for S3 model sync (300 MB model at VPC endpoint throughput).

Triton `--model-control-mode=poll` is not used — model is loaded once at startup. Hot-swapping models without pod restart is a future enhancement.
