# Architecture Diagram

```mermaid
flowchart TD
    subgraph Ingestion
        Sensors[50,000 IoT Sensors] -->|MQTT| IoTGateway(IoT Gateway / MQTT Broker)
        IoTGateway -->|All Traffic| DataLake[(Data Lake / S3)]
        IoTGateway -->|Critical Sensors| MessageQueue[Kafka / SQS Queue]
    end

    subgraph Batch Serving
        DataLake --> BatchJob(Spark/Airflow Batch Job)
        BatchRegistry[(Model Registry)] -.->|Pull Image| BatchJob
        BatchJob -->|Daily Report| Schedulers(Maintenance Schedulers)
    end

    subgraph Async Serving
        MessageQueue --> AsyncWorker(Inference Worker Pods)
        AsyncRegistry[(Model Registry)] -.->|Pull Image| AsyncWorker
        AsyncWorker -->|P(Fail) > 0.8| AlertService(Alerting Service)
        AlertService -->|PagerDuty/SMS| Operators(Plant Operators)
    end

    subgraph Telemetry & Monitoring
        AsyncWorker -->|Metrics| Prometheus(Prometheus)
        BatchJob -->|Metrics| Prometheus
        Prometheus --> Grafana(Grafana Dashboards)
        Prometheus --> Alertmanager(Alertmanager)
    end
```
