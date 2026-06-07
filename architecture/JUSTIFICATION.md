# Architectural Pattern Justification

This document provides the engineering rationale behind the architectural choices implemented for the Predictive Maintenance platform (Scenario Y).

## 1. Selected Pattern: Hybrid Batch and Stream Architecture
To fulfill the dual requirements of processing telemetry from **50,000 sensors** for a comprehensive daily report while simultaneously maintaining a **< 5-minute alert loop** for critical assets, we implemented a hybrid system architecture. This splits incoming sensor data into two distinct operational flows based directly on business requirements:

1. **Near-Real-Time Alerting Pipeline (< 5 Minutes):** Ingests live MQTT streams from high-priority critical machine nodes, pushing telemetry directly into an asynchronous message queue (`RabbitMQ / Celery`). This guarantees instantaneous anomaly detection and notification dispatching within the required **5-minute window**.
2. **Daily Report Batch Pipeline:** Routes all raw time-series data chunks directly into a persistent **Time-Series Database (TSDB)**. Every 24 hours, a resource-efficient batch processing cron triggers heavy calculations to build the global maintenance schedule for schedulers.

---

## 2. Core Architectural Trade-offs & Decisions

### A. Managed MQTT Broker vs. Standard HTTP REST API Gateway
* **The Choice:** We utilized an MQTT broker (`EMQX` / `HiveMQ`) as the primary landing gateway rather than a typical HTTP-based API gateway.
* **Justification:** 50,000 industrial sensors broadcasting high-frequency temperature and vibration matrices would cause immense memory overhead if handled via stateless HTTP handshakes. MQTT establishes a persistent TCP connection with minimal header overhead, dramatically reducing data ingress transmission costs and network congestion on the factory floor.

### B. Time-Series Database (TSDB) vs. Relational/NoSQL Database
* **The Choice:** Selected `TimescaleDB` / `InfluxDB` over standard relational (PostgreSQL) or document-oriented (MongoDB) storage.
* **Justification:** Industrial telemetry is purely sequential and append-only. Standard databases suffer massive index degradation as table size crosses millions of entries daily. TSDBs utilize automatic time-partitioning and native columnar compression, enabling swift query execution windows for the daily report generation.

### C. Asynchronous Task Queueing for Near-Real-Time Alerting
* **The Choice:** Decoupled the FastAPI serving instance from the notification engines using a message queue.
* **Justification:** Network or email gateway latency can cause inference services to freeze while waiting for an alert acknowledgement. Offloading near-real-time alerts to a message queue isolates the ML serving layer, keeping p95 latency predictable and preventing cascading worker crashes during high-concurrency event bursts.

---

## 3. Cost-Efficiency & Sustainability Analysis
Instead of running heavy cloud instances 24/7 to process all 50,000 sensors continuously, this architecture minimizes ongoing operating costs:
* **Autoscaled Serving Pods:** The near-real-time alerting pipeline only provisions resource-heavy compute containers for the small subset of high-priority sensors.
* **Ephemeral Batch Provisioning:** The daily report batch engine allocates heavy compute clusters dynamically for roughly 45–60 minutes each night to render the report, shutting down immediately after task completion.