# ADR 0002: Dual Serving Strategy (Batch + Async)

**Date:** 2026-06-07
**Status:** Accepted

## Context
The system processes data from 50,000 sensors. Most of the data is used for a daily report reviewed by schedulers. However, a small subset of "critical" sensors needs near-real-time alerting (within 5 minutes). Creating a strictly synchronous system to evaluate all 50,000 sensors in real-time is cost-prohibitive and unnecessary. Creating a purely batch system fails the 5-minute SLA for critical sensors.

## Decision
We will implement a **Dual Serving Strategy**. All sensor data will flow into a data lake for a massive daily batch inference job. Additionally, a routing layer at the MQTT gateway will push events from critical sensors into an asynchronous message queue (e.g., Kafka). Inference worker pods will consume from this queue.

## Rationale
1. **Cost Efficiency:** Processing 95% of the data in a highly optimized daily batch job (e.g., Apache Spark) is significantly cheaper than maintaining an always-on cluster capable of running 50,000 evaluations per minute.
2. **SLA Compliance:** The async queue allows us to meet the 5-minute SLA for critical sensors. By using a queue rather than a sync API, we decouple the ingestion rate from the inference rate, preventing traffic bursts from overwhelming the model servers.
3. **Resilience:** If the async model servers go down, messages simply back up in the queue until they are restored, rather than failing immediately (which would happen with a synchronous REST API).

## Consequences
- We must maintain two execution environments: a containerized worker for the queue, and a batch script (or Spark job).
- The definition of "critical" sensors must be maintained and synchronized at the ingestion gateway.
