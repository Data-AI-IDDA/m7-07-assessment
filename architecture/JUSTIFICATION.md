# Architecture Justification

## Overview
The Predictive Maintenance (Scenario Y) system handles 50,000 sensors, but only a small subset requires near-real-time alerting (<5 minutes). The remaining sensors can be processed daily for scheduled maintenance. This dichotomy strongly favors a **Lambda-like Architecture** that separates the fast path (streaming/async) from the slow path (batch).

## Design Choices

1. **Dual Serving Pattern (Batch + Async)**
   - *Why:* Running sync inference for 50,000 sensors continuously would require massive compute resources. Since only a fraction are critical, we route critical sensor telemetry to a message queue (Kafka/SQS) for immediate processing. The rest are dumped to a data lake for a cost-efficient, high-throughput daily Spark/Airflow job.
   - *Trade-offs:* Increases system complexity by maintaining two inference execution environments (worker pods vs. batch runners). However, it dramatically reduces compute costs.

2. **Asynchronous Queue for Real-Time**
   - *Why:* The <5 minute SLA does not require strict millisecond-level synchronous HTTP responses. An asynchronous queue smooths out traffic spikes from MQTT bursts and provides natural retries and dead-lettering for failed predictions.
   - *Trade-offs:* Adds message broker infrastructure. The model must process events slightly faster than the arrival rate to prevent queue backlog.

3. **Baked-in Model Container**
   - *Why:* Given the model is a tree-based algorithm (~150 MB), baking the model directly into the Docker image simplifies the deployment. 
   - *Trade-offs:* Slower CI/CD builds compared to dynamic mounting, but guarantees immutability and instant startup times without relying on an external blob store at boot.

4. **Stateless Inference Service**
   - *Why:* The inference workers are completely stateless. Any feature aggregation (e.g., sliding window of last 1 hour) is assumed to be handled upstream by a stream processing engine (e.g., Flink) before it hits the inference queue, or the features are passed directly in the MQTT payload.
   - *Trade-offs:* Shifts the complexity of stateful feature engineering to the data engineering pipeline.
