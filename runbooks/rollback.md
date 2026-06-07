# Rollback Runbook — SensorGuard

**Last updated:** 2026-06-07
**Owner:** ML Platform On-Call
**Estimated execution time:** 10–20 minutes

---

## When to Use This Runbook

| Trigger Alert | Severity | Section |
|---|---|---|
| `RTAlertLatencyBudgetBurn1h` | Critical | [§1 RT Latency Degradation](#1-rt-latency-degradation) |
| `RTScorerAvailabilityBurn1h` | Critical | [§2 RT Scorer Errors](#2-rt-scorer-errors) |
| `ModelVersionMismatchAlert` (> 5 min) | Warning | [§3 Model Version Mismatch](#3-model-version-mismatch) |
| `KafkaConsumerLagCritical` | Critical | [§4 Kafka Consumer Lag](#4-kafka-consumer-lag) |
| `BatchReportSLOBreach` | Critical | [§5 Batch Job Failed](#5-batch-job-failed) |
| `DriftAlertPSICritical` | Critical | [§6 Drift / Retrain](#6-drift--retrain) |
| `ModelAccuracyDegradation` | Warning | [§6 Drift / Retrain](#6-drift--retrain) |

---

## Prerequisites

```bash
# Ensure you have access:
aws eks update-kubeconfig --name sensorguard-prod --region us-east-1
kubectl get pods -n sensorguard-prod   # should list 3 rt-scorer pods
mlflow --version                       # mlflow 2.14.x
```

---

## 1. RT Latency Degradation

**Trigger:** `RTAlertLatencyBudgetBurn1h` fires (p95 alert latency > 5 min sustained)

### Diagnose First (2 min)

- [ ] Check Kafka consumer lag: is `KafkaConsumerLagHigh` or `KafkaConsumerLagCritical` also firing?
  - If yes → go to **§4 Kafka Consumer Lag** first.
- [ ] Check pod CPU: `kubectl top pods -n sensorguard-prod -l app=rt-scorer`
  - If any pod > 80% CPU → this is a capacity issue, not a model issue. Scale out:
    ```bash
    kubectl scale deployment rt-scorer --replicas=6 -n sensorguard-prod
    ```
  - Monitor for 5 min. If latency recovers → done. If not → continue to rollback.

### Rollback Steps

- [ ] **Identify previous production model version:**
  ```bash
  mlflow models search-versions \
    --filter "name='sensorguard-failure-predictor' AND tags.alias='archived'" \
    --order-by "version_number DESC" \
    --max-results 3
  ```
  Note the version number of the previous production version (`PREV_VERSION`).

- [ ] **Re-alias production to previous version:**
  ```bash
  mlflow models set-model-version-tag \
    --model-name sensorguard-failure-predictor \
    --version $PREV_VERSION \
    --key alias --value production
  ```

- [ ] **Restart RT scorer pods (picks up new model alias):**
  ```bash
  kubectl rollout restart deployment/rt-scorer -n sensorguard-prod
  kubectl rollout status deployment/rt-scorer -n sensorguard-prod --timeout=120s
  ```

- [ ] **Verify model version on running pods:**
  ```bash
  curl -s https://api.sensorguard.internal/health | jq .model_version
  # Expected: "sensorguard-failure-predictor/<PREV_VERSION>"
  ```

- [ ] **Monitor alert latency for 10 min.** If `RTAlertLatencyBudgetBurn1h` clears → done.

- [ ] **Notify ML Lead** via Slack `#ml-incidents`: rollback performed, version reverted to `PREV_VERSION`.

---

## 2. RT Scorer Errors

**Trigger:** `RTScorerAvailabilityBurn1h` fires (5xx rate > 0.1%)

### Diagnose First (2 min)

- [ ] Check pod logs: `kubectl logs -l app=rt-scorer -n sensorguard-prod --tail=100`
  - `MLflowException` or model load error → model artifact issue → go to rollback below.
  - `OOMKilled` → memory limit hit → scale instance type (requires infra change, escalate).
  - `ConnectionRefused` to downstream → SNS/alert service issue, not model issue.

### Rollback Steps

- [ ] If model artifact is the cause, follow **§1 Rollback Steps** exactly.
- [ ] If not model-related (infra/SNS issue): escalate to platform SRE, do not roll back model.

---

## 3. Model Version Mismatch

**Trigger:** `ModelVersionMismatchAlert` fires for > 5 minutes

This alert means two different model versions are serving simultaneously, which should not
persist beyond a rolling restart window (~2 min).

### Steps

- [ ] Check which pods are running which version:
  ```bash
  kubectl get pods -n sensorguard-prod -l app=rt-scorer -o jsonpath=\
    '{range .items[*]}{.metadata.name}{"\t"}{.metadata.annotations.model-version}{"\n"}{end}'
  ```

- [ ] Identify the outlier pod (the one with the wrong version).

- [ ] Delete it — EKS will reschedule and it will pull the correct model:
  ```bash
  kubectl delete pod <OUTLIER_POD_NAME> -n sensorguard-prod
  kubectl rollout status deployment/rt-scorer -n sensorguard-prod --timeout=60s
  ```

- [ ] Verify `ModelVersionMismatchAlert` clears within 5 min. If not → escalate.

---

## 4. Kafka Consumer Lag

**Trigger:** `KafkaConsumerLagCritical` fires (rt-scorer lag > 300 messages)

### Steps

- [ ] Check rt-scorer pod CPU and throughput:
  ```bash
  kubectl top pods -n sensorguard-prod -l app=rt-scorer
  ```

- [ ] If CPU > 80%: scale out immediately:
  ```bash
  kubectl scale deployment rt-scorer --replicas=6 -n sensorguard-prod
  ```

- [ ] Monitor Kafka lag metric:
  ```
  Grafana: SensorGuard → Kafka Consumer Lag panel
  Query: kafka_consumer_group_lag{group="rt-scorer"}
  ```

- [ ] If lag does not decrease within 10 min after scaling: check MSK broker health in AWS Console.
  - If MSK broker is degraded: failover to standby broker (MSK multi-AZ is automatic).

- [ ] If lag clears and `KafkaConsumerLagCritical` resolves → close incident.
  - Scale back to 3 replicas once lag is stable for 30 min:
    ```bash
    kubectl scale deployment rt-scorer --replicas=3 -n sensorguard-prod
    ```

---

## 5. Batch Job Failed

**Trigger:** `BatchReportSLOBreach` fires (report not in DB by 04:00 UTC)

### Diagnose

- [ ] Check Airflow: MWAA console → DAG `batch_score_daily` → today's run → task logs.
- [ ] Common causes:
  - EMR cluster failed to start → re-trigger DAG manually.
  - S3 read error → check S3 bucket permissions and data availability.
  - MLflow model download failed → check MLflow server health.

### Manual Re-trigger

- [ ] Re-trigger the DAG via Airflow UI or CLI:
  ```bash
  airflow dags trigger batch_score_daily \
    --conf '{"manual_trigger": true, "date": "2026-06-07"}'
  ```

- [ ] Monitor EMR Spark UI for job progress.
- [ ] Confirm `sensorguard_batch_job_completion_timestamp` metric updates when complete.
- [ ] Notify maintenance schedulers if report will be > 2 hours late.

---

## 6. Drift / Retrain

**Trigger:** `DriftAlertPSICritical` (PSI > 0.2) or `ModelAccuracyDegradation` (precision < 0.70)

### Steps

- [ ] Do **not** roll back the model — drift is a data issue, not a model issue.

- [ ] Confirm drift is real (not a monitoring pipeline bug):
  ```bash
  python scripts/compute_psi.py --feature vibration_rms_mean_10m --days 7
  ```

- [ ] If PSI > 0.2 confirmed → manually trigger retrain:
  ```bash
  airflow dags trigger retrain_sensorguard_model \
    --conf '{"trigger_reason": "drift_psi_critical", "run_id": "'$(uuidgen)'"}'
  ```

- [ ] Monitor training job in SageMaker console.
  - If new model passes eval gates (AUC-ROC ≥ 0.82, F1 ≥ 0.78) → normal promotion flow resumes.
  - If new model fails eval gates → escalate to ML Lead; investigate training data quality.

- [ ] Close incident once `DriftAlertPSICritical` clears (usually after 1–2 retrain cycles).

---

## Post-Incident Checklist

After any rollback or incident, complete the following:

- [ ] Post incident summary to `#ml-incidents` Slack channel.
- [ ] File a postmortem issue in GitHub (template: `.github/ISSUE_TEMPLATE/postmortem.md`).
- [ ] Update this runbook if a new failure mode was discovered.
- [ ] Verify the rolled-back version is aliased correctly in MLflow:
  ```bash
  mlflow models get-model-version \
    --name sensorguard-failure-predictor \
    --version <VERSION> | jq .aliases
  ```
- [ ] Confirm `ModelVersionMismatchAlert` is not firing (all pods on same version).
- [ ] Confirm error budget recovery: check Grafana SLO dashboard 24 hours post-incident.
