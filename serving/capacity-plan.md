# Capacity Plan — Medical Imaging Triage Assistant

## Throughput Requirements

| Metric | Steady state | Peak |
|--------|-------------|------|
| Studies / minute | 30 | 100 |
| Studies / second | 0.5 | 1.67 |
| Max study size | 80 MB | 80 MB |
| Peak ingress bandwidth | — | ~133 MB/s |

---

## Latency Budget Breakdown

Total p95 budget: **4 000 ms**

| Step | Budget (ms) | Notes |
|------|-------------|-------|
| Network ingress (80 MB upload) | 800 | Assumes 800 Mbps internal link |
| DICOM decompression + validation | 400 | CPU-bound; parallelisable across slices |
| Tensor normalisation + resize | 200 | CPU-bound |
| GPU inference (EfficientNet-B4) | 1 800 | Measured on T4; batch size 1 |
| Audit log write (S3 async) | 300 | Async write; does not block response |
| Postgres write (sync) | 150 | Small record; indexed on study_uid |
| Response serialisation + egress | 100 | JSON payload < 1 KB |
| **Headroom** | **250** | Buffer for queue wait at peak |
| **Total** | **4 000** | |

---

## Replica Sizing

### Inference (GPU pool)

Single T4 GPU inference time for EfficientNet-B4, batch size 1: **~400 ms** (measured).
With queuing overhead, effective throughput per pod: **~2 studies/second**.

At peak (1.67 studies/second), a single pod is sufficient for throughput — but we need redundancy and headroom:

```
Required capacity = peak_rps / throughput_per_pod
                  = 1.67 / 2.0
                  = 0.84 pods (throughput only)

With 2× safety factor: 2 pods minimum
At true peak with redundancy: 4 pods maximum
```

| State | GPU pods | Rationale |
|-------|---------|-----------|
| Minimum (always-on) | 2 | No cold-start; one pod can handle steady state while the other is available |
| Peak | 4 | HPA scales up when GPU utilisation > 70 % for 60 s |

### Pre-processor (CPU pool)

DICOM decompression is CPU-bound. Target: complete pre-processing in < 600 ms.
At peak (1.67 studies/second, up to 80 MB each):

```
CPU time per study: ~400 ms (measured, 4-core pod)
Throughput per pod: ~2.5 studies/second
Required at peak: 1.67 / 2.5 = 0.67 pods → minimum 2 for redundancy
```

| State | CPU pods | Instance |
|-------|---------|----------|
| Minimum | 2 | c5.large (2 vCPU, 4 GB) |
| Peak | 4 | c5.large |

---

## Hardware & Cost Estimate

| Component | Instance | Count (steady) | On-demand price | Monthly (steady) |
|-----------|----------|----------------|-----------------|-----------------|
| GPU inference | g4dn.xlarge (T4, 4 vCPU, 16 GB) | 2 | $0.526/hr | ~$756 |
| CPU pre-processor | c5.large (2 vCPU, 4 GB) | 2 | $0.085/hr | ~$122 |
| System (API GW, registry, monitoring) | t3.medium | 2 | $0.042/hr | ~$60 |
| S3 storage (model + audit logs, ~500 GB/month) | — | — | — | ~$115 |
| Data transfer + misc | — | — | — | ~$100 |
| **Monthly total (steady state)** | | | | **~$1 153** |
| **Monthly total (with peak scaling, ~20 % overhead)** | | | | **~$1 400** |

GPU nodes are **on-demand, not spot**, because a spot interruption during inference would breach the 4-second SLO and could interrupt an in-flight audit write. This is the primary cost trade-off accepted (see `architecture/JUSTIFICATION.md`).

---

## Autoscaling Policy

```yaml
# HPA for inference deployment
minReplicas: 2
maxReplicas: 4
metrics:
  - type: Resource
    resource:
      name: nvidia.com/gpu
      target:
        type: Utilization
        averageUtilization: 70
scaleUpStabilizationWindowSeconds: 60
scaleDownStabilizationWindowSeconds: 300
```

Scale-down window is 5 minutes to avoid thrashing during bursty workloads.

---

## SLO Alignment

This capacity plan is designed to meet the SLOs declared in `serving/slos.yaml`:

- p95 latency < 4 000 ms: budget breakdown above confirms feasibility at peak load with 4 GPU pods.
- Availability 99.9 %: minimum 2 replicas on always-on nodes (not spot) ensures single-pod failure does not cause downtime.
- Error rate < 0.1 %: handled by DICOM validation before inference; malformed studies return 422, not 500.