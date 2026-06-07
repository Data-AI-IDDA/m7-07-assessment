# Capacity Plan — SensorGuard

## Overview

SensorGuard has two distinct serving tracks with separate sizing requirements:

| Track | Workload | SLO |
|---|---|---|
| **RT Scorer** | ~500 critical sensors, near-continuous scoring | p95 alert latency < 5 min (target: < 4 min) |
| **Batch Job** | 50,000 sensors, once daily at 02:00 UTC | Report in DB by 04:00 UTC (2-hour budget) |

---

## Track 1: CriticalSensor Scorer (RT Path)

### Throughput Assumptions

Critical sensor count: **500** (1% of fleet — see Open Questions in README.md).
Each sensor emits a reading every **10 seconds** via MQTT.
Readings are batched by the Kafka consumer into **10-minute windows** before scoring.

```
Scoring events/minute = 500 sensors × (1 event per 10-min window) = 50 score calls/min
Scoring events/second = 50 / 60 ≈ 0.83 RPS (sustained)
Peak (burst of anomalies, all sensors scoring simultaneously) ≈ 8 RPS
```

This is a **low-RPS, latency-sensitive** workload. Throughput is not the constraint —
**end-to-end latency** is.

### Latency Budget Breakdown (p95, target < 4 min total)

| Hop | Budget | Notes |
|---|---|---|
| MQTT → IoT Core → Kafka publish | 5 s | IoT Core SLA |
| Kafka consumer lag (rt-scorer group) | 30 s | Alert: KafkaConsumerLagHigh if > 60 s |
| Feature extraction (rolling window, in-memory) | 45 s | Pandas rolling on 10-min window |
| Model inference (LightGBM, single call) | 10 s | Typically < 5 ms; budget includes contention |
| Alert dispatch (SNS → PagerDuty) | 10 s | SNS p99 < 1 s; PagerDuty delivery < 10 s |
| **Total p95 target** | **100 s (~1.7 min)** | Well within 4-min target |
| Headroom to 5-min SLO | ~3.3 min | Absorbs Kafka lag spikes |

### Replica Sizing

Single `c6g.large` instance (2 vCPU, 4 GB RAM) can handle:
- Inference: ~200 RPS single-threaded LightGBM (load tested; see `load-test-plan.md`)
- Memory: 180 MB model + ~500 MB working set = ~680 MB — well within 4 GB

At 8 RPS peak, **1 replica is sufficient** for throughput. We run **3 replicas** for:
- High availability (one per AZ)
- Zero-downtime rolling restarts during model updates
- Headroom for sensor fleet growth to ~5,000 critical sensors without resizing

| Dimension | Value |
|---|---|
| Replicas | 3 (1 per AZ) |
| Instance type | c6g.large (2 vCPU, 4 GB RAM, ARM) |
| CPU request | 0.5 vCPU |
| CPU limit | 1.5 vCPU |
| Memory request | 800 MB |
| Memory limit | 2 GB |
| HPA trigger | CPU > 70% for 2 min → scale to max 6 replicas |
| Max replicas (HPA) | 6 |

### Monthly Cost (RT Scorer)

```
3 × c6g.large @ $0.0680/hr × 730 hr/month = $148.92/month
```

---

## Track 2: Batch Score Job (Batch Path)

### Throughput Assumptions

Total sensors: **50,000**
Feature window: **7 days** of telemetry per sensor
Average readings per sensor per day: **144** (1 per 10 min)
Total rows to process: 50,000 × 7 × 144 = **50.4 million rows**

Estimated compressed Parquet size: ~12 GB (assuming 240 bytes/row uncompressed → 30:1 ratio)

### Time Budget

```
Job must start:    02:00 UTC (Airflow cron)
Report SLO:        04:00 UTC (data in PostgreSQL)
Available budget:  2 hours = 7,200 seconds
```

### Spark Cluster Sizing

| Stage | Time estimate |
|---|---|
| S3 read (12 GB Parquet) | ~8 min |
| Feature engineering (50k × 7-day window) | ~40 min |
| LightGBM inference (50k rows, batched) | ~15 min |
| Write results to PostgreSQL | ~10 min |
| Overhead (startup, shuffle, retries) | ~15 min |
| **Total** | **~88 min** — within 2-hour budget |

```
Cluster: 1 driver + 8 workers
Instance: r6g.xlarge (4 vCPU, 32 GB RAM) — memory-optimised for feature window joins
Spark executor memory: 24 GB (leaving 8 GB for OS + overhead)
Parallelism: 8 workers × 4 cores = 32 parallel tasks
```

### Monthly Cost (Batch Job)

```
EMR on-demand: 9 × r6g.xlarge @ $0.2520/hr
Daily job runtime: ~1.5 hours
Monthly runs: 30
Monthly hours: 30 × 1.5 × 9 = 405 node-hours
Cost: 405 × $0.2520 = $102.06/month
```

---

## Supporting Infrastructure

| Component | Monthly Cost Estimate |
|---|---|
| Kafka (MSK kafka.m5.large × 3 brokers) | ~$480 |
| RT Scorer (3 × c6g.large) | ~$149 |
| Batch EMR (on-demand, 30 runs/month) | ~$102 |
| RDS PostgreSQL db.r6g.large (report DB) | ~$280 |
| RDS PostgreSQL t3.medium (MLflow metadata) | ~$60 |
| S3 storage (~500 GB telemetry + artifacts) | ~$12 |
| MLflow server (t3.medium EKS pod) | ~$15 |
| Prometheus + Grafana (t3.small/medium) | ~$30 |
| AWS IoT Core (~50k sensors × 144 msg/day) | ~$65 |
| **Total estimated monthly** | **~$1,193** |

> Note: Does not include data transfer costs, support tiers, or reserved instance discounts.
> With 1-year reserved instances on stable components (RDS, MSK, RT scorer), savings of
> ~30–35% are achievable (~$800–850/month).

---

## Scaling Triggers

| Trigger | Action |
|---|---|
| Critical sensor count grows to > 2,000 | Increase RT scorer HPA `maxReplicas` to 12; review Kafka partition count |
| Critical sensor count grows to > 10,000 | Re-evaluate architecture; RT scorer becomes throughput-limited |
| Batch job duration > 100 min (3 consecutive runs) | Add 4 more Spark workers (12 total) |
| Kafka consumer lag (rt-scorer) > 60 s | Alert `KafkaConsumerLagHigh` fires; investigate RT scorer CPU |
| Report DB storage > 80% | Increase RDS storage or archive old scores to S3 |
