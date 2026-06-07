# Capacity & Hardware Sizing Plan (Scenario X)

This capacity plan outlines the compute, memory, and cost requirements to support **Scenario X (Personalized in-app recommendations)** at a peak load of **800 RPS** within a **120 ms end-to-end p95 latency budget**.

---

## 1. Latency Budget Breakdown

To ensure we meet the p95 120 ms end-to-end constraint, we allocate the budget across our service dependencies as follows:

| Segment | Target p95 Latency | Cumulative | Description |
| :--- | :--- | :--- | :--- |
| **API Ingress / Gateway** | 15 ms | 15 ms | SSL termination, header parsing, A/B routing |
| **Feature Store Lookup** | 20 ms | 35 ms | Parallel Redis reads for user browsing & purchase history |
| **FastAPI Request Parsing** | 10 ms | 45 ms | Pydantic validation, serialization |
| **Model Scoring (LightGBM)** | 40 ms | 85 ms | CPU-bound model inference execution |
| **Post-Processing & Filtering** | 15 ms | 100 ms | Out-of-stock filtering, business rules |
| **Network Transit & Buffer** | 20 ms | **120 ms** | Safety buffer for client network variation |

---

## 2. Resource & Concurrency Math

### CPU Calculations:
1. **CPU Active Time per Request**: 65 ms (Request Parsing 10ms + Model Inference 40ms + Filtering 15ms). Redis lookup (20ms) is non-blocking IO.
2. **Raw Throughput per Core**: `1000 ms / 65 ms = ~15.3 RPS` at 100% core utilization.
3. **Safe Utilization Target (60%)**: To prevent queueing latency and CPU throttling, we design for 60% CPU utilization.
   $$\text{Target Throughput per Core} = 15.3 \text{ RPS} \times 0.60 = 9.18 \text{ RPS (rounded to } 10 \text{ RPS)}$$
4. **Total Cores Required at Peak**:
   $$\text{Total Cores} = \frac{800 \text{ RPS}}{10 \text{ RPS/core}} = 80 \text{ Cores}$$

### Memory Sizing (per pod):
- OS & FastAPI Framework: ~150 MB
- Loaded LightGBM Model Weights: ~120 MB
- Candidate Cache & Local Variables: ~130 MB
- **Total Memory per Pod**: ~400 MB (we allocate 2 GB for safety to handle peak spikes and heap growth).

---

## 3. Kubernetes Pod Sizing & Replicas

We choose a standard pod size of **2 vCPUs and 2 GB Memory**.

- **Capacity per Pod**: `2 vCPUs * 10 RPS/core = 20 RPS`
- **Replicas Required at Peak**: 
  $$\text{Base Replicas} = \frac{800 \text{ RPS}}{20 \text{ RPS/pod}} = 40 \text{ pods}$$
- **Redundancy (N+2 & Multi-Zone Availability)**: We add 10% overhead to spread replicas evenly across 3 Availability Zones (AZs).
  - **Final Target Replicas**: **44 pods** (providing a total capacity of 880 RPS).

---

## 4. Hardware Node Sizing & Cost

We select the compute-optimized **AWS `c6i`** instance family on EKS.

- **Target Instance Type**: `c6i.2xlarge` (8 vCPUs, 16 GB RAM)
- **Pod Packing per Node**: We can pack 4 pods per node (consuming 8 vCPUs and 8 GB RAM, leaving 8 GB for OS overhead and daemonsets).
- **Nodes Required at Peak**: `44 pods / 4 pods/node = 11 instances`.
- **Autoscaling Strategy (HPA)**:
  - Minimum replicas (off-peak): 10 pods (requiring 3 instances).
  - Maximum replicas (peak): 44 pods (requiring 11 instances).
  - Average replica count (24h profile): ~20 pods (requiring 5 instances).

### Monthly Cost Estimation:
- **`c6i.2xlarge` Hourly Rate (On-Demand)**: $0.34 USD
- **Average Node Count**: 5 nodes
- **Compute Cost**: `5 nodes * $0.34/hr * 730 hours/month = $1,241.00 USD`
- **Redis Elasticache (Primary + 2 Read Replicas)**: ~$300.00 USD
- **Total Estimated Monthly Serving Infrastructure Cost**: **~$1,541.00 USD**
