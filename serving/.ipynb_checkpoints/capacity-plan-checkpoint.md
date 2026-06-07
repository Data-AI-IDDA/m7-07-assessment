# Production Capacity Plan & Resource Modeling

## 1. Latency Budget Allocation (End-to-End)
To hit a total mobile response target of $p_{95} \le 120\text{ ms}$, we break down the execution lifecycle into deterministic budget buckets:

$$\text{Total Budget (120 ms)} = \text{Gateway Routing (10 ms)} + \text{Redis Feature Fetch (15 ms)} + \text{Model Inference (85 ms)} + \text{Network Transit (10 ms)}$$

* **Inference Service Execution Budget:** **85 ms** max allocated for internal application processing (FastAPI overhead + ONNX Runtime forward pass).

## 2. Resource & Replica Mathematics
* **Target Peak Throughput:** 800 Requests Per Second (RPS)
* **Average Inference Execution Time:** 45 ms per request (under standard load conditions)
* **Single Core Capacity:** A single CPU core processing requests sequentially can handle:
  $$\frac{1000\text{ ms}}{45\text{ ms/request}} \approx 22.22\text{ RPS/core}$$
* **Total Core Footprint Needed (Raw):**
  $$\frac{800\text{ RPS}}{22.22\text{ RPS/core}} \approx 36\text{ Cores}$$
* **Safety & Headroom Multiplier (1.5x):** To account for unexpected traffic spikes, unaligned load distribution, and garbage collection, we scale our core target requirement to **54 Cores**.

## 3. Hardware Cluster Mapping
We map this requirement to compute-optimized AWS instances (`c6i.xlarge`):
* **Instance Profile:** `c6i.xlarge` (4 vCPUs, 8 GiB RAM)
* **Required Instances:** $$\frac{54\text{ Cores}}{4\text{ vCPUs/instance}} \approx 13.5 \rightarrow \mathbf{14\text{ Instances}}$$
* **Container Pod Toplogy:** We run 1 Pod per instance. Each Pod spins up 4 Uvicorn workers (1 per vCPU).
* **Memory Headroom Verification:** Each Pod consumes ~482 MB (Base + Baked-In Model). Four workers sharing model memory space via copy-on-write consume ~1.2 GiB total, leaving >6 GiB of RAM fully free on each host for operating system buffers and feature caching structures.