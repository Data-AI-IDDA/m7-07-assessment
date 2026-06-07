# Capacity Planning and Cost Optimization

This document outlines the infrastructure resource dimensions, computational scaling thresholds, and operational budget modeling required to maintain the continuous data stream for Scenario Y.

## 1. Data Ingestion & Storage Volume Computations

### A. Raw Ingress Inflow Metrics
* Total Hardware Nodes: 50,000 industrial sensors
* Sampling Frequency: 1 payload message packet per sensor every 10 seconds
* Ingestion Workload Intensity: 5,000 incoming packet payloads per second
* Payload Matrix Size: ~200 bytes per message containing time, sensor ID, vibration, and temperature metrics
* Data Stream Throughput Rate: 1.0 MB per second (8.0 Mbps constant network bandwidth)

### B. Storage Accumulation Rates
* Hourly Accumulation Rate: 3.6 GB
* Daily Accumulation Rate: 86.4 GB
* Monthly Accumulation Rate: ~2,592 GB (2.59 TB raw logs per month)
* With Time-Series Database Columnar Compression (90% savings): ~259.2 GB storage footprint required per month

---

## 2. Server Sizing Configurations (Compute Profiles)

### A. Managed Ingestion Broker & Stream Pipeline Node
* **Profile Allocation:** 1 Compute Instance
* **Hardware Specs:** 4 vCPUs, 16 GB RAM
* **Operational Margin:** Comfortably sustains 50,000 active concurrent MQTT TCP sockets at less than 45% baseline processor consumption.

### B. Near-Real-Time Alerting Pipeline (FastAPI Serving Cluster)
* **Profile Allocation:** 2 Container Instances (Active-Active Replication behind Load Balancer)
* **Hardware Specs per Instance:** 2 vCPUs, 4 GB RAM
* **Execution Footprint:** Individual container layer utilizes ~185 MB RAM. The remaining memory is allocated to scale Python workers under sudden alert spikes.

### C. Daily Report Batch Pipeline (Nightly Heavy Spark Worker)
* **Profile Allocation:** 1 Ephemeral Worker Instance
* **Hardware Specs:** 8 vCPUs, 32 GB RAM
* **Provisioning Model:** Scheduled to boot up automatically at 01:00 AM daily, process the 259.2 GB database query matrix, write results to the Reporting DB, and terminate within 60 minutes.

---

## 3. Comprehensive Monthly Cloud Budget Estimate

| Cloud Service Component | Resource Allocation Description | Estimated Cost (USD / Month) |
| :--- | :--- | :--- |
| **Ingestion Instance** | 1x Managed Broker Host (4 vCPU, 16 GB RAM) | $120.00 |
| **Serving Containers** | 2x Autoscaled API Nodes (2 vCPU, 4 GB RAM each) | $80.00 |
| **Batch Worker Instance**| 1x Ephemeral Node (8 vCPU, 32 GB RAM) - 30 hours total execution | $45.00 |
| **Time-Series Storage**  | 300 GB SSD Block Storage Provisioned (High IOPS) | $40.00 |
| **Managed Databases**   | 1x Reporting & Relational Metadata Store Instance | $150.00 |
| **Object Store Audit Logs**| 3 TB S3-Compatible Storage for Raw Trace Audits | $70.00 |
| **Network Data Ingress** | Inter-region network pipelines and gateway handshakes | $95.00 |
| **Enterprise Tooling**   | Production-tier MLflow Registry and Managed Alert Webhooks | $250.00 |
| **TOTAL ESTIMATED BUDGET**| **Fully Operational Infrastructure Matrix** | **$850.00 / Month** |