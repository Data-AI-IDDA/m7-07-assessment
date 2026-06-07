# Load Test Plan

## Objective
Validate that the asynchronous inference workers can sustain a peak load of 120 RPS while maintaining an end-to-end processing latency of < 5 minutes (300 seconds).

## Environment
- **Staging Cluster:** Identical hardware to production (AWS c6i.xlarge node group).
- **Queue:** Staging Kafka/SQS topic.

## Tooling
- We will use **Locust** integrated with a Kafka producer plugin to simulate MQTT ingestion bursts.

## Scenarios
1. **Sustained Peak (120 RPS):**
   - Push 120 messages per second to the queue for 1 hour.
   - *Expected Result:* The queue depth should remain stable (consumers process as fast as producers). P95 processing latency < 2 seconds.
2. **Burst / Backlog Recovery:**
   - Stop the consumers. Inject 50,000 messages into the queue.
   - Start the consumers (initially 3 replicas).
   - *Expected Result:* HPA (Horizontal Pod Autoscaler) should trigger based on queue depth, scaling up to 10 replicas. The queue should drain completely within 5 minutes.
3. **Model Version Mismatch:**
   - Inject a payload that triggers a known exception (e.g., negative vibration).
   - *Expected Result:* The error rate alert should fire, but the worker pod should not crash.
