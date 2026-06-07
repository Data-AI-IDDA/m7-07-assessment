# SensorGuard MLOps System — Predictive Maintenance (Scenario Y)

## Executive Summary

SensorGuard is a dual-mode machine-learning system that predicts sensor failures across a fleet
of ~50,000 industrial sensors. A nightly batch job scores the full fleet and writes a prioritised
maintenance report for schedulers; a continuously running CriticalSensor Scorer monitors a
designated subset of high-risk sensors and fires a near-real-time alert within 5 minutes of
detecting an anomaly. Both modes share a single model artifact — a time-series gradient-boosted
classifier trained on vibration and temperature telemetry — promoted through a versioned model
registry with explicit human sign-off gates. The architecture is a Hybrid Microservice design:
MQTT telemetry flows into Kafka, where two independent consumers (RT scorer and batch
scheduler) fan out, eliminating the score-inconsistency risk of a Lambda architecture while
keeping infrastructure cost lower than a full Kappa stream-everything approach.

---

## Architecture Diagram

```mermaid
flowchart TD
    S["50k Sensors\n(MQTT)"] --> ING["Cloud MQTT Broker\n(AWS IoT Core)"]
    ING --> K["Kafka\nmsensor-telemetry topic"]

    K --> CS["CriticalSensor Scorer\n(RT Consumer)"]
    K --> BS["Batch Scheduler\n(Airflow DAG — 02:00 UTC)"]

    CS --> AD["Alert Engine\n(PagerDuty / SNS)"]
    BS --> BJ["Batch Score Job\n(Spark on EMR)"]
    BJ --> RDB["Report DB\n(PostgreSQL)"]
    RDB --> UI["Maintenance Dashboard"]

    MR["Model Registry\n(MLflow)"] -->|mounted at startup| CS
    MR -->|pulled at job start| BJ

    MON["Prometheus + Grafana\n+ Alertmanager"] -.->|scrapes| CS
    MON -.->|scrapes| BJ
```

_Full diagram with deployment topology: [architecture/architecture.md](architecture/architecture.md)_

---

## Key Numbers

| Parameter | Value |
|---|---|
| Fleet size | 50,000 sensors |
| Prediction window | 72-hour failure forecast |
| Batch cadence | Daily at 02:00 UTC |
| RT alert SLO (p95) | < 4 min (budget: 5 min) |
| Batch freshness SLO | Report available by 04:00 UTC |
| Model type | LightGBM time-series classifier |
| Model artifact size | ~180 MB (pickled + feature pipeline) |
| Model delivery | Mounted at container startup (not baked) |
| RT scorer replicas | 3 (active/active, AZ-spread) |
| Batch cluster | 1 driver + 8 workers (r6g.xlarge) |
| Estimated monthly cost | ~$1,450 (RT infra + batch EMR + Kafka) |
| Hardware (RT scorer) | c6g.large × 3 (ARM, CPU-only) |

---

## Navigation

| Artifact | Path |
|---|---|
| Architecture diagram & justification | [architecture/architecture.md](architecture/architecture.md) |
| Pattern justification & trade-offs | [architecture/JUSTIFICATION.md](architecture/JUSTIFICATION.md) |
| ADR 0001 — Hybrid over Kappa | [architecture/adr/0001-hybrid-over-kappa.md](architecture/adr/0001-hybrid-over-kappa.md) |
| ADR 0002 — Mounted vs baked model | [architecture/adr/0002-mounted-vs-baked-model.md](architecture/adr/0002-mounted-vs-baked-model.md) |
| ML lifecycle diagram | [lifecycle/lifecycle.md](lifecycle/lifecycle.md) |
| Model registry spec | [lifecycle/model-registry.yaml](lifecycle/model-registry.yaml) |
| Dockerfile | [container/Dockerfile](container/Dockerfile) |
| Container image plan | [container/README.md](container/README.md) |
| OpenAPI 3.1 spec | [api/openapi.yaml](api/openapi.yaml) |
| API payload examples | [api/examples/](api/examples/) |
| Capacity plan | [serving/capacity-plan.md](serving/capacity-plan.md) |
| SLO definitions | [serving/slos.yaml](serving/slos.yaml) |
| Load test plan | [serving/load-test-plan.md](serving/load-test-plan.md) |
| CI/CD pipeline | [cicd/.github/workflows/deploy-model.yml](cicd/.github/workflows/deploy-model.yml) |
| Monitoring & alerts | [monitoring/alerts.yaml](monitoring/alerts.yaml) |
| Rollback runbook | [runbooks/rollback.md](runbooks/rollback.md) |

---

## Open Questions

1. **Critical sensor designation** — Who owns the list of sensors flagged as "critical" (eligible
   for RT alerting)? Is it static config, or can factory operators promote/demote sensors
   dynamically? This affects the RT scorer's routing logic and capacity sizing.

2. **Model retraining trigger** — The lifecycle assumes a time-based weekly retrain. If sensor
   failure rates are seasonal or tied to production runs, a drift-triggered retrain may be
   necessary. We need access to historical failure labels to validate the current drift threshold
   (PSI > 0.2).

3. **Data residency** — The README is silent on whether sensor telemetry crosses national
   borders. If the factory is in the EU, raw MQTT payloads may not be routable to us-east-1.
   Confirm jurisdiction before finalising the Kafka cluster region.
