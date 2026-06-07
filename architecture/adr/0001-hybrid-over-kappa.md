# ADR 0001 — Hybrid Microservice over Kappa Architecture

| Field | Value |
|---|---|
| Status | Accepted |
| Date | 2026-06-07 |
| Deciders | ML Platform Lead, Data Engineering Lead, On-Call SRE |

---

## Context

SensorGuard must serve two consumers with different latency requirements from the same
telemetry stream:

- A **maintenance scheduler** needs a ranked daily report (latency: hours, not seconds).
- An **on-call engineer** needs a near-real-time alert for critical sensor anomalies
  (SLO: p95 < 5 minutes from anomaly to alert).

The question is whether to run one unified streaming pipeline (Kappa) or a hybrid that
separates the batch and RT concerns at the consumer level.

---

## Decision

**Adopt a Hybrid Microservice pattern.** A single Kafka topic (`sensor-telemetry`) fans out
to two independent consumers:

1. `rt-scorer` consumer group → CriticalSensor Scorer (FastAPI, always-on)
2. `batch-trigger` consumer group → Airflow DAG (daily cron, Spark on EMR)

Both consumers use the **same model artifact** pulled from MLflow Registry.

---

## Consequences

### Positive

- **Score consistency:** one model version is in use across both paths at any given time.
  A promotion in the registry is picked up by both consumers on their next startup/run cycle.
- **Cost efficiency:** the RT scorer only processes ~500 critical sensors. The Kafka cluster
  can be sized for the RT consumer's throughput (~500 msg/s), not the full fleet (50,000 msg/s).
- **Rollback simplicity:** one container image to roll back, one MLflow version to revert.
- **Operational familiarity:** Airflow + Spark is a standard batch stack. The team does not
  need to learn stateful stream processing (Flink, Kafka Streams) for the batch path.

### Negative

- **Two consumer groups to monitor.** Kafka consumer lag must be tracked for both
  `rt-scorer` and `batch-trigger`. See `monitoring/alerts.yaml` → `KafkaConsumerLagHigh`.
- **Airflow dependency.** If Airflow (MWAA) is unavailable at 02:00 UTC, the batch job does
  not run and the daily report is stale. Mitigation: MWAA SLA is 99.9%; manual re-trigger
  runbook exists in `runbooks/rollback.md`.
- **Feature window asymmetry.** The RT scorer uses a 10-minute rolling window; the batch
  job uses 7 days. The model was trained on the 7-day window. The RT scorer's shorter window
  is an acknowledged approximation — acceptable given the 5-minute SLO constraint.

---

## Alternatives Rejected

| Alternative | Primary rejection reason |
|---|---|
| Kappa (stream-only) | 10× higher MSK cost at rest; complex windowing for daily report |
| Lambda (separate speed + batch layers) | Two model artifacts → score inconsistency; double rollback surface |
