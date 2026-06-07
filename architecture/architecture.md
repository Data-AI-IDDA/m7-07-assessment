# Architecture — SensorGuard Predictive Maintenance

## System Context Diagram

```mermaid
C4Context
    title SensorGuard — System Context

    Person(scheduler, "Maintenance Scheduler", "Reviews daily failure-risk report")
    Person(oncall, "On-Call Engineer", "Receives RT anomaly alert")

    System(sg, "SensorGuard", "Predicts 72-hour sensor failures; alerts on anomalies")

    System_Ext(sensors, "Industrial Sensors (×50,000)", "Emit vibration + temp via MQTT")
    System_Ext(cmms, "CMMS / Work Order System", "Consumes maintenance report")
    System_Ext(pd, "PagerDuty / SNS", "Delivers RT alert to on-call")

    Rel(sensors, sg, "MQTT telemetry")
    Rel(sg, scheduler, "Daily maintenance report")
    Rel(sg, oncall, "RT anomaly alert < 5 min")
    Rel(sg, cmms, "Report export (CSV/API)")
    Rel(sg, pd, "Alert webhook")
```

---

## Container Diagram

```mermaid
flowchart TD
    subgraph Ingestion
        MQTT["AWS IoT Core\n(MQTT Broker)"]
        KAFKA["Apache Kafka\nTopic: sensor-telemetry\nPartitions: 50\nRetention: 48 h"]
    end

    subgraph RT Path
        CS["CriticalSensor Scorer\nPython / FastAPI\n3 replicas — c6g.large\nModel: mounted /mnt/model"]
        AE["Alert Engine\nAWS SNS → PagerDuty"]
    end

    subgraph Batch Path
        AIRFLOW["Airflow Scheduler\nDAG: batch_score_daily\nCron: 0 2 * * *"]
        EMR["Spark on EMR\n1 driver + 8 × r6g.xlarge\nModel: pulled from S3/MLflow"]
        RDB["Report DB\nPostgreSQL RDS\nTable: sensor_scores"]
        DASH["Maintenance Dashboard\nGrafana / internal UI"]
    end

    subgraph Model Plane
        REG["MLflow Model Registry\nS3 artifact store\nPostgres metadata DB"]
    end

    subgraph Observability
        PROM["Prometheus"]
        GRAF["Grafana"]
        ALERT["Alertmanager"]
    end

    MQTT --> KAFKA
    KAFKA -->|"Consumer group: rt-scorer"| CS
    KAFKA -->|"Consumer group: batch-trigger"| AIRFLOW
    CS --> AE
    AIRFLOW --> EMR
    EMR --> RDB
    RDB --> DASH

    REG -->|"Mount at pod startup"| CS
    REG -->|"Pull at job start"| EMR

    CS -->|"/metrics"| PROM
    EMR -->|"job metrics"| PROM
    KAFKA -->|"consumer lag"| PROM
    PROM --> GRAF
    PROM --> ALERT
```

---

## Deployment Topology

| Component | Where | Count | Instance |
|---|---|---|---|
| MQTT Broker | AWS IoT Core | managed | — |
| Kafka | MSK (managed) | 3 brokers | kafka.m5.large |
| CriticalSensor Scorer | EKS (us-east-1, 3 AZs) | 3 pods | c6g.large |
| Airflow | MWAA (managed) | managed | — |
| Spark batch job | EMR on-demand | 1+8 nodes | r6g.xlarge |
| Report DB | RDS PostgreSQL | 1 primary + 1 replica | db.r6g.large |
| MLflow Registry | EKS + S3 + RDS | 1 pod | t3.medium |
| Prometheus | EKS | 1 pod | t3.medium |
| Grafana | EKS | 1 pod | t3.small |

---

## Data Flow — RT Path (Critical Sensors)

```
Sensor → MQTT → IoT Core → Kafka [sensor-telemetry]
  → CriticalSensor Scorer (consumer group: rt-scorer)
    → feature extraction (rolling window, 10-min)
    → model inference (LightGBM)
    → if score > threshold: POST /alert → SNS → PagerDuty
    → emit metrics to Prometheus
  → response logged to audit table (PostgreSQL)
```

**End-to-end latency budget (p95 < 5 min):**

| Hop | Budget |
|---|---|
| MQTT → IoT Core → Kafka | 5 s |
| Kafka consumer lag | 30 s |
| Feature extraction | 45 s |
| Model inference | 10 s |
| Alert dispatch (SNS) | 10 s |
| **Total** | **~100 s (~1.7 min)** |
| Headroom to 5-min SLO | ~3.3 min |

---

## Data Flow — Batch Path (All Sensors)

```
Airflow DAG (02:00 UTC)
  → pull latest model from MLflow Registry
  → read last 7 days telemetry from S3 (Parquet)
  → Spark job: score all 50,000 sensors
  → write ranked results to PostgreSQL (sensor_scores)
  → notify dashboard; export to CMMS
  → emit job metrics to Prometheus
```

**Batch completion SLO:** results in `sensor_scores` by 04:00 UTC (2-hour budget).
