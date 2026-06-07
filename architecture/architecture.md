# System Architecture Diagram

This document illustrates the end-to-end data flow and infrastructure topology for the Predictive Maintenance platform (Scenario Y). It highlights the separation between the near-real-time streaming alert loop and the nightly high-throughput batch pipeline.

## 1. Mermaid Architecture Topology

```mermaid
graph TD
    %% Data Sources (Factories)
    subgraph Edge_Layers [Industrial Factory Floor]
        S1[Sensor Cluster 01] --> Broker
        S2[Sensor Cluster 02] --> Broker
        S50k[50000 Sensors] --> Broker
    end

    %% Ingestion Layer
    subgraph Ingestion_Layer [Cloud Ingestion Gateway]
        Broker[Managed MQTT Broker EMQX HiveMQ] --> StreamSplitter{Data Stream Splitter}
    end

    %% Near-Real-Time Streaming
    subgraph Hot_Path [Hot Path: Near-Real-Time Alerting]
        StreamSplitter --> MsgQueue[Asynchronous Queue RabbitMQ Celery]
        MsgQueue --> FastAPIServing[FastAPI Inference Service Container Pods]
        FastAPIServing --> AlertEngine[Alert and Notification Engine]
        AlertEngine --> MaintSchedulers[Maintenance Schedulers Team]
    end

    %% Batch Processing
    subgraph Cold_Path [Cold Path: Nightly Batch Processing]
        StreamSplitter --> TimeSeriesDB[(Time-Series Database TimescaleDB InfluxDB)]
        TimeSeriesDB --> BatchJob[Batch Inference Engine PySpark Heavy Worker]
        BatchJob --> ReportingDB[(BI and Reporting Database)]
    end

    %% Storage and Enterprise Layer
    subgraph Presentation_Layer [Enterprise Applications]
        ReportingDB --> PowerBI[Power BI Grafana Dashboard]
        PowerBI --> MaintSchedulers
    end

    %% MLOps Core Framework
    subgraph MLOps_Core [MLOps Infrastructure Foundation]
        ModelRegistry[(Central Model Registry MLflow)] --> FastAPIServing
        ModelRegistry --> BatchJob
        FastAPIServing --> ObjectStorage[(Cloud Object Storage MinIO AWS S3 Audit Logs)]
    end