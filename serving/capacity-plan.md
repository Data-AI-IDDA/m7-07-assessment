# Capacity Plan — Retail Recommendation Service

## Traffic Profile

| Metric | Value | Source |
|---|---|---|
| Peak RPS | 800 | Product requirement |
| Sustained RPS (avg) | 300 | Estimated 37.5 % of peak |
| Burst multiplier | 1.5× | Safety margin for flash sales |
| Burst RPS | 1,200 | 800 × 1.5 |
| Request payload (p50) | 300 B | Estimated from OpenAPI schema |
| Response payload (p50) | 2.5 KB | 20 items × ~125 B per item |

## Latency Budget Breakdown

End-to-end budget: **120 ms p95**

| Component | Budget | Notes |
|---|---|---|
| Network (client → ALB → pod) | 10 ms | AWS intra-region; mobile adds ~10 ms on top, outside service boundary |
| Redis embedding lookup | 2 ms p99 | Sub-ms avg; 2 ms is the p99 ceiling |
| ONNX query tower forward pass | 8 ms | Benchmarked on c6i.2xlarge, batch size 1 |
| FAISS IVF256 ANN search (top-50) | 20 ms | Benchmarked; nprobe=32, ef_search=64 |
| Post-processing + serialization | 5 ms | Filter, re-rank, JSON serialization |
| **Total inference budget** | **45 ms p50 / 80 ms p95** | Leaves 40 ms headroom to 120 ms |
| Network return | 10 ms | |
| **Total end-to-end** | **55 ms p50 / 100 ms p95** | 20 ms under budget |

## Single-Pod Throughput

Hardware: `c6i.2xlarge` (8 vCPU, 16 GB RAM)

| Metric | Value | Derivation |
|---|---|---|
| Target p95 latency | 80 ms | Internal inference budget |
| Max concurrent requests per pod | 8 | One per vCPU (CPU-bound, ONNX single-threaded) |
| Pod throughput (Little's Law) | 8 / 0.080 s | = 100 RPS per pod at p95 budget |
| Applied derating (80 %) | 80 RPS per pod | Reserve 20 % headroom for GC, Redis retries |

## Replica Sizing

| Scenario | RPS | Replicas Required | Formula |
|---|---|---|---|
| Sustained load | 300 | 4 | ceil(300 / 80) = 4 |
| Peak load | 800 | 10 | ceil(800 / 80) = 10 |
| Burst load | 1,200 | 15 | ceil(1200 / 80) = 15 |

**Configured replica range: min=4, max=16**

HPA target: CPU utilization 60 % (triggers scale-out before saturation).

## Redis Sizing

| Metric | Value |
|---|---|
| Active users (30-day window) | 5,000,000 |
| Embedding size (512-dim float32) | 2,048 B |
| Key overhead (Redis hash + TTL metadata) | ~100 B |
| Total data size | 5 M × 2,148 B ≈ 10.7 GB |
| Redis cluster (3 primary + 3 replica, `cache.r7g.large`, 13 GB each) | 39 GB total capacity |
| Utilization | 27 % |
| Read throughput at peak (800 RPS × 1 lookup) | 800 reads/s — well within 100k ops/s cluster limit |

## Hardware Selection

### Inference Pods

`c6i.2xlarge` — 8 vCPU / 16 GB — Compute-optimised, Intel Ice Lake, high memory bandwidth for FAISS operations.

Rejected:
- `m6i.2xlarge`: same vCPU, more memory, ~15 % higher cost — unnecessary.
- `g4dn.xlarge` (GPU): CUDA kernel overhead dominates at batch size 1; 3× cost; p95 latency no better on this model architecture.

### Redis

`cache.r7g.large` (ElastiCache): 13.07 GB memory, 2 vCPU, up to 10 Gbps. Memory-optimised. 3-primary cluster = 39 GB total.

## Cost Estimate (us-east-1, on-demand)

| Component | Instance | Count | $/hr | $/month |
|---|---|---|---|---|
| Inference pods (avg 6 replicas) | c6i.2xlarge | 6 | $0.340 | $489 |
| Redis cluster | cache.r7g.large | 6 nodes | $0.130 | $561 |
| ALB (estimated 800 RPS, 2.5 KB avg) | — | 1 | ~$0.030 | ~$50 |
| **Total** | | | | **~$1,100/month** |

Reserved instances (1-year) would reduce EC2 cost by ~40 %, bringing total to ~$770/month.

## Auto-Scaling Policy

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: recommendation-service-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: recommendation-service
  minReplicas: 4
  maxReplicas: 16
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 60
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 30
      policies:
        - type: Pods
          value: 2
          periodSeconds: 60
    scaleDown:
      stabilizationWindowSeconds: 300
      policies:
        - type: Pods
          value: 1
          periodSeconds: 120
```

Scale-up stabilization is 30 s (fast response to traffic spikes). Scale-down is 300 s (prevent thrashing).
