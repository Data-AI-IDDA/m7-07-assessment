# ML Lifecycle

## End-to-End Diagram

```mermaid
flowchart LR
    subgraph Data
        RAW[S3 Raw Events\nclicks / purchases]
        FT[Feature Pipeline\nSpark on EMR]
        TRAIN_DATA[Training Dataset\nS3 Parquet]
    end

    subgraph Training
        TR[Model Training\nSageMaker Training Job]
        EVAL[Evaluation\nOffline Metrics Gate]
        REG[MLflow Registry\nStaging]
    end

    subgraph Validation
        SHADOW[Shadow Deployment\n5 % traffic, no A/B effect]
        ONLINE_EVAL[Online Metrics Gate\nCTR delta vs Champion]
        APPROVE[Human Approval\nML Lead sign-off]
    end

    subgraph Promotion
        CHAMP[MLflow Registry\nChampion]
        CI[CI/CD Pipeline\nImage Build + Push]
        DEPLOY[Rolling Deployment\nKubernetes]
    end

    subgraph Monitoring
        DRIFT[Feature Drift Monitor\nevery 6 h]
        PERF[Performance Monitor\nlatency + error rate]
        ROLLBACK[Rollback Trigger]
    end

    RAW -->|nightly| FT
    FT --> TRAIN_DATA
    TRAIN_DATA --> TR
    TR --> EVAL
    EVAL -->|NDCG@10 ≥ baseline| REG
    EVAL -->|NDCG@10 < baseline — reject| TR
    REG --> SHADOW
    SHADOW --> ONLINE_EVAL
    ONLINE_EVAL -->|CTR delta ≥ +2 % over 48 h| APPROVE
    ONLINE_EVAL -->|CTR delta < +2 % — reject| REG
    APPROVE --> CHAMP
    CHAMP --> CI
    CI --> DEPLOY
    DEPLOY --> DRIFT
    DEPLOY --> PERF
    DRIFT -->|PSI > 0.2| ROLLBACK
    PERF -->|error_rate > 1 % or p95 > 120 ms| ROLLBACK
    ROLLBACK -->|re-pin previous Champion| DEPLOY
```

## Stage Definitions

### 1. Data Ingestion & Feature Engineering
- **Trigger:** Daily at 02:00 UTC (cron).
- **Input:** Raw click and purchase events in S3 (`s3://data-lake/events/dt=YYYY-MM-DD/`).
- **Process:** Spark job computes 30-day rolling user embeddings via the query tower and item embeddings via the item tower. Writes Parquet training snapshots and Redis embedding updates.
- **SLA:** Complete by 06:00 UTC.
- **Owner:** Data Engineering squad.

### 2. Model Training
- **Trigger:** Manual or scheduled weekly (Saturday 06:00 UTC).
- **Environment:** SageMaker Training Job, `ml.p3.2xlarge`, PyTorch 2.x.
- **Outputs:** Model artifacts uploaded to S3 artifact store, run logged to MLflow Tracking Server.
- **Duration:** ~90 min for full retrain on 30-day data.

### 3. Offline Evaluation Gate
- **Metrics required to pass:**
  - NDCG@10 ≥ current Champion NDCG@10 (must not regress).
  - Recall@50 ≥ 0.35.
  - Cold-start coverage ≥ 95 % of items in catalog.
- **Failure action:** Run is logged as `FAILED` in MLflow; training team is notified via Slack `#ml-alerts`.
- **Passing action:** Model registered in MLflow at `Staging` stage.

### 4. Shadow Deployment
- **Duration:** 48 hours minimum.
- **Traffic:** 5 % of production requests mirrored; responses not shown to users.
- **Purpose:** Validate latency, error rate, and embedding hit rate under real traffic without A/B user exposure.
- **Gate:** p95 latency < 100 ms, error rate < 0.1 %.

### 5. Online Evaluation Gate
- **Metric:** CTR (click-through rate) delta ≥ +2 % vs. Champion over the shadow period (statistically significant at p < 0.05).
- **Failure action:** Model demoted to `Archived` in MLflow registry. Incident logged.
- **Passing action:** Proceeds to human approval.

### 6. Human Approval
- **Approver:** ML Lead (primary), Senior ML Engineer (secondary).
- **Checklist:**
  - Offline metrics reviewed.
  - Shadow latency P95 within budget.
  - No anomalies in drift monitor during shadow period.
  - Rollback plan confirmed.
- **Tooling:** MLflow registry UI promotion button triggers a GitHub Actions workflow via repository dispatch.

### 7. Promotion & Deployment
- Model stage set to `Champion` in MLflow.
- CI/CD pipeline builds new image tagged `v{SEMVER}-{SHORT_SHA}`.
- Kubernetes rolling update: `maxSurge=2`, `maxUnavailable=0`.
- Deployment completes when all new pods pass readiness probe.

### 8. Production Monitoring
- Continuous: latency, error rate, RPS, Redis embedding hit rate.
- Every 6 hours: feature drift check (PSI on user embedding distribution).
- Weekly: NDCG@10 computed on logged impressions vs. purchases (offline proxy).
- Automatic rollback if alert thresholds breach (see `monitoring/alerts.yaml`).
