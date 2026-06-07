# ML Lifecycle — SensorGuard

## End-to-End Lifecycle Diagram

```mermaid
flowchart TD
    subgraph Data["Data Plane"]
        RAW["Raw Telemetry\nS3 / sensor-telemetry Kafka topic"]
        FEAT["Feature Store\nS3 Parquet — 7-day rolling window\nPartitioned by sensor_id + date"]
    end

    subgraph Train["Training Plane"]
        TRIGGER["Retrain Trigger\nWeekly cron (Mon 01:00 UTC)\nOR drift alert (PSI > 0.2)"]
        TRAIN["Training Job\nSageMaker Training\nLightGBM + feature pipeline\nInput: FEAT, last 90 days"]
        EVAL["Evaluation Gate\nAUC-ROC ≥ 0.82\nPrecision@K ≥ 0.75\nF1 on hold-out ≥ 0.78"]
        REG_STAGING["MLflow Registry\nStage: Staging\nAuto-tagged: sha-<git-sha>-<yyyymmdd>"]
    end

    subgraph Validate["Validation Plane"]
        SHADOW["Shadow Deployment\n24-hour shadow run\nRT scorer receives live traffic\nscores logged but NOT alerted"]
        COMPARE["Performance Comparison\nShadow vs. champion scores\nDrift delta < 5% on PSI"]
        APPROVAL["Human Sign-off\nML Lead approves promotion\nvia MLflow UI or GitHub PR comment"]
        REG_PROD["MLflow Registry\nAlias: production\nStage: Production"]
    end

    subgraph Deploy["Deployment Plane"]
        DEPLOY_RT["RT Scorer Pod Restart\nEKS rolling restart\nPulls new model on startup\nReadiness probe: /health"]
        DEPLOY_BATCH["Batch Job Config Update\nAirflow Variable: MODEL_URI updated\nEffective from next DAG run"]
        CANARY["Canary Validation\n15-min window post-deploy\nAlert rate within ±10% of baseline\nError rate < 0.1%"]
    end

    subgraph Serve["Serving Plane"]
        RT_SERVE["CriticalSensor Scorer\nLive RT alerts"]
        BATCH_SERVE["Nightly Batch Job\nDaily maintenance report"]
    end

    subgraph Monitor["Monitoring Plane"]
        DRIFT["Drift Monitor\nPSI on feature distributions\nDaily after batch run"]
        PERF["Performance Monitor\nAlert precision tracked\nvs. confirmed failures (7-day lag)"]
        ROLLBACK_TRIGGER["Rollback Trigger\nSee: runbooks/rollback.md\nAlerts: alerts.yaml"]
    end

    RAW --> FEAT
    FEAT --> TRIGGER
    TRIGGER --> TRAIN
    TRAIN --> EVAL
    EVAL -->|"Pass"| REG_STAGING
    EVAL -->|"Fail — abort,\nnotify ML Lead"| TRIGGER

    REG_STAGING --> SHADOW
    SHADOW --> COMPARE
    COMPARE -->|"Pass"| APPROVAL
    COMPARE -->|"Fail — reject,\nkeep champion"| REG_STAGING

    APPROVAL --> REG_PROD
    REG_PROD --> DEPLOY_RT
    REG_PROD --> DEPLOY_BATCH

    DEPLOY_RT --> CANARY
    DEPLOY_BATCH --> CANARY
    CANARY -->|"Pass"| RT_SERVE
    CANARY -->|"Pass"| BATCH_SERVE
    CANARY -->|"Fail — auto-rollback\nto previous alias"| ROLLBACK_TRIGGER

    RT_SERVE --> DRIFT
    BATCH_SERVE --> DRIFT
    DRIFT -->|"PSI > 0.2"| TRIGGER
    PERF -->|"Precision drop > 15%"| ROLLBACK_TRIGGER
    DRIFT --> PERF
```

---

## Lifecycle Stages Summary

| Stage | Owner | Gate | SLA |
|---|---|---|---|
| Data ingestion | Data Engineering | Schema validation pass | Continuous |
| Feature materialisation | Data Engineering | Row count > 99% of expected | Daily by 01:00 UTC |
| Retrain trigger | Automated / ML Lead | Weekly cron or drift alert | Weekly |
| Training job | ML Platform | AUC-ROC ≥ 0.82 | < 4 hours |
| Staging registration | Automated | Eval gate passed | Immediate |
| Shadow validation | Automated | 24-hour shadow run | 24 hours |
| Human sign-off | ML Lead | Manual approval in MLflow | < 48 hours after shadow |
| Production promotion | Automated | Sign-off received | Immediate |
| Rolling deploy (RT) | CI/CD | Readiness probe passes | < 10 min |
| Batch config update | CI/CD | Airflow variable set | Before next 02:00 UTC |
| Canary validation | Automated | Alert rate within ±10% | 15 min post-deploy |
| Drift monitoring | Automated | PSI alert | Daily |

---

## Model Versioning Convention

```
Model name:    sensorguard-failure-predictor
Version:       <sequential integer> (MLflow auto-increments)
Image tag:     sha-<git-sha>-<yyyymmdd>
Alias:         staging | production | archived
```

The `production` alias always points to the currently deployed version.
Rolling back means re-aliasing `production` to the previous version — no rebuild required.
