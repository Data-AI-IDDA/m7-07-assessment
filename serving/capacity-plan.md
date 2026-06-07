# Capacity Plan

## Assumptions & Inputs
- **Total Sensors:** 50,000
- **Critical Sensors:** ~5,000 (10%)
- **Data Frequency:** 1 reading per minute per sensor.
- **Async Queue Traffic:** 5,000 requests per minute = **83 RPS** (average). Let's provision for peak **120 RPS**.
- **Latency Budget (End-to-End):** 5 minutes.
- **Inference Latency:** XGBoost CPU inference takes ~50 ms per request.
- **Hardware:** AWS c6i.xlarge (4 vCPU, 8 GiB RAM).

## Replica Math for Async Workers
- 1 Pod (using 4 Uvicorn workers) can process ~80 requests per second (1000ms / 50ms = 20 requests per thread * 4 threads).
- Peak Target RPS: 120 RPS.
- Minimum Pods Required = 120 / 80 = 1.5 pods.
- **Provisioning:** We will run **minimum 3 replicas** to ensure high availability and handle N+1 redundancy. Maximum replicas = 10 (auto-scaling based on queue depth).

## Batch Capacity
- **Daily Volume:** 50,000 sensors * 1440 mins = 72,000,000 readings/day.
- **Batch Processing:** Run via Apache Spark. 72M rows evaluated using XGBoost vectorized `predict` will take ~10 minutes on a 5-node Spark cluster. 
