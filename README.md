![logo_ironhack_blue 7](https://user-images.githubusercontent.com/23629340/40541063-a07a0a8a-601a-11e8-91b5-2f13e4e6b441.png)

# Assessment | Design & Ship an MLOps System

# MLOps System Design Dossier: Predictive Maintenance for Industrial Sensors (Scenario Y)

## 1. Executive Summary
This repository contains the production-grade MLOps system architecture and operations design for a B2B Industrial IoT factory automation product. The system ingests continuous time-series vibration and temperature data from **50,000 industrial sensors** via an MQTT cloud ingestion layer to predict sensor failures within the next 72 hours. 

To balance operational costs with business urgency, the system implements a **hybrid architecture**:
* **Batch Pipeline:** Generates a comprehensive "Daily Report" processed every night for maintenance schedulers to plan standard repairs.
* **Near-Real-Time Streaming Pipeline:** Continuously monitors a high-priority subset of critical sensors, routing anomalous data through an asynchronous message queue to trigger edge-case maintenance alerts in **under 5 minutes** from anomaly detection to notification.

---

## 2. Key System Metrics

| Metric / Attribute | Target Specification | Operational Context |
| :--- | :--- | :--- |
| **Total Managed Devices** | 50,000 Industrial Sensors | Vibration and Temperature time-series |
| **Ingestion Protocol** | MQTT Broker | Scalable cloud gateway to handle streaming packets |
| **Peak Throughput (RPS)**| ~1,500 Messages/Sec | Aggregated stream from active sensor clusters |
| **Near-Real-Time SLO** | < 5 Minutes End-to-End | From physical anomaly to scheduler alert |
| **Batch Window** | Daily (Every 24 Hours) | Generates the master maintenance schedule report |
| **Model Size / Type** | ~45 MB (Lightweight XGBoost/LSTM) | Time-series classification optimized for inference |
| **Serving Strategy** | Baked-in Container Model | Maximizes stability, predictable warm boot times |
| **Estimated Monthly Cost**| ~$850.00 USD | Managed MQTT, Time-series DB, and autoscaled compute |

---

## 3. Navigation Index

Click on any sub-directory link below to navigate to the respective system artifact:

* [📁 Architecture Design](./architecture/) — System topology diagrams, pattern justifications, and Architectural Decision Records (ADRs).
* [📁 Model Lifecycle & Registry](./lifecycle/) — Continuous training loops, operational promotion gates, and deployment lineage rules.
* [📁 Containerization & Packaging](./container/) — Production Multi-stage Dockerfile and container payload footprints.
* [📁 API Contracts](./api/) — Complete OpenAPI 3.1 schema specs with synchronous, asynchronous, and batch endpoints.
* [📁 Capacity & Performance Planning](./serving/) — Hardware sizing mathematics, SLO targets, and targeted load-testing strategies.
* [📁 Deployment CI/CD](./cicd/) *(Note: Configured at root `.github/workflows/`)* — Automated testing, security scanners, and deployment workflows.
* [📁 Observability & Alerts](./monitoring/) — Multi-window alert rules, data drift signals, and version-mismatch tracking.
* [📁 Incident Runbooks](./runbooks/) — Step-by-step checklist for on-call engineers to safely roll back failing model versions.

---

## 4. Open Technical Questions
Before commencing full infrastructure provisioning on Monday, the following business and technical unknowns must be clarified with stakeholders:
1.  **Critical Sensor Ratio:** What exact percentage of the 50,000 sensors are categorized as "critical" requiring the <5-minute near-real-time alert loop? (Assumed 10% for current capacity plan).
2.  **Telemetry Payload Variability:** Are there plan variations in the MQTT packet payload structural definitions between different factory sensor hardware generations, or does the IoT gateway enforce a single unified schema?
3.  **Edge Pre-processing Capabilities:** Do the local factory IoT gateways support basic edge aggregation/filtering, or must the cloud layer accept raw, uncompressed raw streams under all network conditions?