# Infrastructure Capacity Plan

## Core System Constraints

- **Peak Target Workload:** 800 Requests Per Second (RPS).
- **Model Size in GPU Memory:** 1.2 GB.
- **Maximum Node Capacity Baseline:** A single AWS `g5.xlarge` instance (24 GB VRAM) running Triton with dynamic batching comfortably handles 350 RPS while keeping model latency under 45 ms.

## Resource Sizing & Replica Math

To handle peak traffic safely while ensuring high availability (HA) across multiple data centers, we use a minimum allocation formula:

$$\text{Required Nodes} = \frac{\text{Peak Workload}}{\text{Single Node Performance}} = \frac{800\text{ RPS}}{350\text{ RPS}} \approx 2.28\text{ Nodes}$$

We round this up to a baseline of **3 production server nodes** running in parallel.

- **Total Compute Power:** $3 \times 350\text{ RPS} = 1,050\text{ RPS}$ capacity limit. This gives us a **31% traffic safety buffer** to handle unexpected user activity spikes.
- **Memory Headroom:** 3 copies of our 1.2 GB model consume less than 4 GB of total VRAM, leaving plenty of room on the GPU for handling variable-sized feature matrix batches.
