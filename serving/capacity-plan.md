# Capacity Plan: Medical-Imaging Triage

## Demand Profile
- **Average Load:** 30 studies / minute (0.5 RPS)
- **Peak Load:** 100 studies / minute (1.67 RPS)
- **Study Size:** Up to 80MB (Multi-slice DICOM)

## Performance Targets
- **p95 Latency Budget:** 4.0 Seconds (End-to-end)
- **Inference Time Target:** 3.0 Seconds (allowing 1.0s for ingestion, queueing, and I/O)

## Resource Calculations (Per Node)
- **Instance Type:** `g4dn.xlarge` (1x NVIDIA T4, 4 vCPU, 16GB RAM)
- **Concurrency per Node:** 1 study at a time (to ensure deterministic low latency on the GPU)
- **Throughput per Node:** 1 study / 3.0s = 0.33 studies / second

## Cluster Sizing
- **Nodes for Peak Load:** 1.67 RPS / 0.33 RPS/node = 5.06 nodes
- **High Availability Buffer (+20%):** 6.07 nodes
- **Minimum Nodes (Production):** 2 nodes (Multi-AZ)
- **Maximum Nodes (Peak Scaling):** **8 nodes**

## Cost Estimate (Monthly)
| Component | Quantity | Unit Cost | Total Cost |
| :--- | :--- | :--- | :--- |
| g4dn.xlarge (On-Demand) | 4 (Avg) | $0.526 / hr | ~$1,535 |
| S3 Storage (Encrypted) | 5 TB | $0.023 / GB | $115 |
| SQS / DB / Logs | - | - | $150 |
| **Total Est.** | | | **~$1,800 USD** |

*Note: Cost can be reduced by ~60% using Spot Instances for worker nodes, as the system is asynchronous and can handle worker preemption via the queue.*
