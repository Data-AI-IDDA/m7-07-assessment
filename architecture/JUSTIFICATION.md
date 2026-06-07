# Architecture Justification — SensorGuard

## Pattern Chosen: Hybrid Microservice (Decoupled Scorer + Scheduler)

### What the pattern is

A single Kafka topic fans out to two independent consumers:

1. **CriticalSensor Scorer** — a long-running FastAPI service that consumes messages for
   flagged sensors in near-real time and fires alerts when scores exceed threshold.
2. **Batch Scheduler** — an Airflow DAG triggered on a daily cron that pulls the full 7-day
   telemetry window from S3 and scores all 50,000 sensors via a Spark job.

Both consumers read from the **same Kafka topic** and use the **same model artifact** from
MLflow Registry. There is no separate "speed layer" model or "serving layer" model — one
artifact, two consumers.

---

## Alternatives Considered

### Option A: Lambda Architecture

**What it is:** Two entirely separate pipelines — a batch layer (Hadoop/Spark) for the daily
report, and a speed layer (Flink/Kafka Streams) for RT alerts. Results are merged in a
"serving layer."

**Why rejected:**
- Two model versions in flight simultaneously creates score inconsistency: the batch score
  for sensor X on Tuesday may differ from the RT score for the same sensor at the same time.
- Double the deployment surface: two model-serving stacks to monitor, version, and roll back.
- The "serving layer merge" logic is non-trivial and poorly standardised.
- Operational complexity far exceeds the marginal latency benefit for a 5-minute SLO.

### Option B: Kappa Architecture (Stream-only)

**What it is:** All 50,000 sensors flow through Kafka continuously. The "batch report" is just
a windowed aggregation over the stream. No separate batch job.

**Why rejected:**
- Kafka cluster must sustain ~50,000 msg/s continuously (assuming 1 msg/s per sensor), even
  overnight when no alerts fire. This is ~10× the traffic of the hybrid approach.
- Significantly higher MSK cost at rest (larger cluster, more partitions).
- The daily report requires a full 7-day feature window per sensor. Materialising this in a
  stream processor is possible but complex; Spark on demand is simpler and cheaper for a
  once-daily workload.
- The 5-minute SLO does not require sub-second latency. Kappa's streaming infrastructure is
  over-engineered for this requirement.

---

## Key Trade-offs of the Chosen Pattern

| Dimension | Hybrid Microservice | Lambda | Kappa |
|---|---|---|---|
| Score consistency | ✅ One model artifact | ❌ Two models | ✅ One model |
| Infra cost at rest | ✅ Low | ✅ Low | ❌ High |
| Operational complexity | ✅ Medium | ❌ High | ✅ Medium |
| Latency (RT path) | ✅ Meets 5-min SLO | ✅ Meets SLO | ✅ Sub-second possible |
| Batch flexibility | ✅ Full Spark power | ✅ Full Spark power | ❌ Complex windowing |
| Rollback surface | ✅ One image to roll | ❌ Two images | ✅ One image |

---

## Critical Assumptions

1. **Critical sensor list is small.** The RT scorer is sized for ~500 critical sensors (1% of
   fleet). If the customer designates >5,000 critical sensors, the RT scorer replica count
   and Kafka partition assignment must be revisited (see `serving/capacity-plan.md`).

2. **Model artifact fits in memory.** At ~180 MB, the LightGBM model fits comfortably in
   the c6g.large instance (2 vCPU, 4 GB RAM). If the model grows beyond ~1.5 GB, instance
   type must be upgraded.

3. **7-day feature window is sufficient.** The batch job reads 7 days of telemetry per sensor.
   If the data science team determines that longer windows improve accuracy, the S3 read volume
   and Spark cluster sizing will need adjustment.
