# ADR-0001: Event-Driven Architecture with Kafka Backbone

**Status:** Accepted  
**Date:** 2026-06-07  
**Deciders:** Platform Engineering, Clinical Compliance, MLOps  

---

## Context

We are building a medical imaging triage assistant that routes chest X-ray studies to radiologists based on an ML model's urgency score. The system operates in a regulated environment (HIPAA / GDPR) where **every prediction must be auditable**: who requested it, which model version produced it, what the result was, and when.

The system must handle 30 studies/minute average, 100/minute peak, with a p95 latency budget of 4 seconds for urgent (sync) requests. Each study is up to 80 MB of DICOM data.

Two architectural patterns were seriously considered:

1. **Synchronous microservices** — services call each other via REST/gRPC, each service is responsible for forwarding audit data to an audit API.
2. **Event-driven architecture with Kafka** — all state transitions are published as durable events; an independent Audit Logger consumes every topic.

---

## Decision

We will use an **event-driven architecture with Amazon MSK (Kafka) as the event backbone**.

All significant state transitions emit a Kafka event:
- `dicom.ingested` — study received and validated
- `inference.requested` — study dispatched to Triton workers
- `inference.completed` — urgency score produced
- `audit.events` — cross-cut consumer from all topics

An independent Audit Logger service subscribes to all topics and writes immutable records to RDS PostgreSQL. No service is responsible for calling an audit API directly.

---

## Consequences

### Positive

**Structural audit guarantee.** Audit records are a side-effect of the event topology, not an API call that any service might omit. If an inference happened, the Kafka event was emitted. If the Kafka event was emitted, the Audit Logger consumed it. There is no code path that produces a prediction without an audit record.

**Independent scalability.** Triton inference workers, the Audit Logger, and the Notification Service scale independently based on their own consumer lag, not coupled to each other's throughput.

**Replayability.** With 7-day retention on inference topics and 365-day retention on `audit.events`, we can replay any time window to reconstruct what happened — critical for incident investigations and regulatory audits.

**Decoupled latency.** The sync endpoint's 4-second budget covers the critical path (Ingestion → Kafka → Triton → RDS → response). Audit logging and notifications happen off the critical path without adding latency.

### Negative

**Operational complexity.** Amazon MSK requires broker configuration, topic management, and consumer group monitoring. We accept this cost because MSK is managed and CloudTrail captures all administrative actions.

**Eventual consistency.** Audit records are written asynchronously. In the event of a Kafka broker failure, there is a window where an inference result exists in RDS but the audit record has not yet been written. We mitigate this with a reconciliation job (see `runbooks/rollback.md`) and MSK's three-broker HA configuration.

**Debugging overhead.** Tracing a single request requires correlating events across multiple Kafka topics using `X-Request-ID`. All services must propagate this header; enforced via shared middleware in the Ingestion Service.

### Rejected Alternative: Synchronous RPC Chain

A chain of REST calls (Ingestion → Audit → Inference → Audit → Notify) would place audit responsibility on each service individually. In a team of multiple engineers, this creates the risk of a service being deployed without the audit call — a compliance failure that would not be caught until an audit. Audit-as-side-effect is structurally safer.

---

## Compliance Note

Amazon MSK's CloudTrail integration logs all management API calls (topic creation, broker configuration changes, access policy changes) with actor identity and timestamp. This satisfies the requirement that infrastructure changes affecting regulated data flows are themselves auditable.
