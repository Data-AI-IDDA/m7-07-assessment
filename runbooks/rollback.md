# Rollback Runbook — Medical-Imaging Triage Assistant

**Audience:** On-call engineer  
**Trigger alerts:** `XrayTriageAvailabilityBurnRatePage`, `XrayTriageLatencyBurnRatePage`,
`XrayTriageModelVersionMismatch`, `XrayTriageTritonPodCrashLoop`  
**Time to execute:** < 10 minutes

---

## Step 0 — Assess before acting

Open the [Operations Dashboard](https://cloudwatch.console.aws.amazon.com/dashboards/xray-triage-ops) and answer:

- Is latency degraded, errors elevated, or both?
- Did a model deployment happen in the last 2 hours? (check `#deployments` Slack channel)
- Are all Triton pods running? (`kubectl get pods -n production -l app=triton-worker`)

If no deployment happened recently and pods are healthy, the issue is likely infrastructure — skip to **Step 3**.  
If a deployment happened, proceed to **Step 1**.

---

## Step 1 — Rollback the model (after a bad model deployment)

### 1a. Identify the previous good model version

```bash
pip install mlflow
mlflow models list --model-name xray-urgency-scorer
# Look for the most recent version in stage "Archived" — that is the previous production version
```

Note the version number, e.g. `0.9.2`.

### 1b. Redeploy previous image to EKS

The previous image tag is `{git_sha}-{previous_version}`. Find it in ECR:

```bash
aws ecr describe-images \
  --repository-name xray-triage-triton \
  --region eu-west-1 \
  --query 'imageDetails[?contains(imageTags, `0.9.2`)]'
```

Then roll back the Kubernetes deployment:

```bash
kubectl set image deployment/triton-worker \
  triton=<ECR_REGISTRY>/xray-triage-triton:<previous_image_tag> \
  -n production

kubectl set env deployment/triton-worker \
  MODEL_VERSION=0.9.2 \
  -n production

kubectl rollout status deployment/triton-worker -n production --timeout=300s
```

### 1c. Promote previous version back to Production in MLflow

```bash
python - <<EOF
import mlflow
client = mlflow.tracking.MlflowClient(tracking_uri="<MLFLOW_TRACKING_URI>")
client.transition_model_version_stage(
    name="xray-urgency-scorer",
    version="0.9.2",
    stage="Production",
    archive_existing_versions=True,
)
print("Rollback complete: 0.9.2 is now Production.")
EOF
```

### 1d. Verify rollback

```bash
curl -sf -H "Authorization: Bearer <token>" \
  https://api.xray-triage.example/v1/health/ready
# Expect: {"status":"ready","model_version":"0.9.2"}
```

Check CloudWatch: `XrayTriageModelVersionMismatch` metric should drop to 0 within 2 minutes.

**Threshold:** If `XrayTriageModelVersionMismatch` > 0 for more than 5 minutes after rollback, escalate — a pod may be stuck with the old image.

---

## Step 2 — Model version mismatch (stale pod) {#model-version-mismatch}

If only some pods serve the wrong `X-Model-Version`:

```bash
# Find the stale pod
kubectl get pods -n production -l app=triton-worker -o wide

# Force restart the stale pod (Kubernetes will pull the correct image)
kubectl delete pod <stale-pod-name> -n production

# Verify within 60 seconds
kubectl get pods -n production -l app=triton-worker
```

**Trigger threshold:** Alert fires when `XrayTriageModelVersionMismatch` > 0 (any mismatch).  
**Resolution threshold:** Alert clears when metric = 0 for 10 consecutive minutes.

---

## Step 3 — Infrastructure rollback (no model change)

If Triton pods are crashing or latency is elevated with no recent deployment:

```bash
# Check pod logs
kubectl logs -n production -l app=triton-worker --tail=100

# Check GPU health
kubectl exec -n production <triton-pod> -- nvidia-smi

# If GPU error detected: cordon the bad node, let HPA reschedule
kubectl cordon <node-name>
kubectl delete pod <triton-pod-on-bad-node> -n production
```

If Kafka consumer lag > 500 and pods are healthy: check MSK broker status in AWS console.  
If RDS connections exhausted: restart Audit Logger pods first (most likely source of leaks).

```bash
kubectl rollout restart deployment/audit-logger -n production
```

---

## Step 4 — Confirm SLOs recovering

After any rollback, watch the dashboard for 10 minutes:

- [ ] p95 latency returning to < 4,000 ms
- [ ] 5xx error rate < 0.1%
- [ ] GPU utilisation < 80%
- [ ] Kafka consumer lag < 50 messages
- [ ] `XrayTriageModelVersionMismatch` = 0
- [ ] `XrayTriageAuditGapCount` = 0

---

## Step 5 — Post-incident

- [ ] Open Jira postmortem ticket within 24 hours
- [ ] If audit gap was detected: notify compliance team (email + PagerDuty compliance channel)
- [ ] Run audit reconciliation query to quantify gap:

```sql
SELECT COUNT(*) as gap_count
FROM kafka_events ke
LEFT JOIN audit_records ar ON ke.prediction_id = ar.prediction_id
WHERE ke.topic = 'inference.completed'
  AND ke.created_at BETWEEN '<incident_start>' AND '<incident_end>'
  AND ar.prediction_id IS NULL;
```

- [ ] Archive the bad model version in MLflow with a note:

```bash
python - <<EOF
import mlflow
client = mlflow.tracking.MlflowClient(tracking_uri="<MLFLOW_TRACKING_URI>")
client.update_model_version(
    name="xray-urgency-scorer",
    version="<bad_version>",
    description="Rolled back <date>. Incident: <Jira ticket>. Root cause: TBD.",
)
client.transition_model_version_stage(
    name="xray-urgency-scorer",
    version="<bad_version>",
    stage="Archived",
)
EOF
```
