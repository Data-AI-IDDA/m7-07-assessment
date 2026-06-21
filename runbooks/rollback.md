# Rollback Runbook — Medical Imaging Triage Assistant

**Audience:** On-call MLOps engineer  
**Target completion time:** < 10 minutes from decision to stable traffic  
**Last updated:** 2026-06-07

---

## When to Roll Back

Roll back immediately if **any** of the following are true.
These thresholds match the alerts defined in `monitoring/alerts.yaml`.

| Signal | Threshold | Alert name |
|--------|-----------|------------|
| 5xx error rate | > 1 % for 5 minutes | `AvailabilityFastBurn` |
| p95 latency (sync endpoint) | > 6 000 ms for 5 minutes | `LatencyFastBurn` |
| Audit write failure | Any failure (zero tolerance) | `AuditWriteFailure` |
| Model version mismatch | Unexpected version in traffic for 5 min | `ModelVersionMismatch` |
| On-call judgment | Radiologist reports scoring errors | — |

Do **not** wait to investigate root cause before rolling back. Stabilise first, investigate after.

---

## Pre-Rollback Check (30 seconds)

```bash
# 1. Confirm which model version is currently live
kubectl get deployment triage-inference -n triage \
  -o jsonpath='{.spec.template.spec.containers[0].env[?(@.name=="MODEL_VERSION")].value}'

# 2. Confirm the previous stable version from the registry
# (check MLflow UI or run:)
python3 -c "
import mlflow
client = mlflow.MlflowClient()
versions = client.search_model_versions(\"name='triage-assistant'\")
for v in versions:
    print(v.version, v.current_stage, v.tags.get('deployed_at',''))
"
```

Note the **previous production version** before proceeding. You will need it in Step 3.

---

## Rollback Steps

### Step 1 — Notify the team (1 minute)

Post in `#mlops-incidents` Slack channel:

```
🚨 ROLLBACK IN PROGRESS
Reason: [paste alert name or describe symptom]
Current model: [version]
Rolling back to: [previous version]
ETA: ~8 minutes
```

### Step 2 — Restore traffic to stable deployment (2 minutes)

If the canary is still active (partial rollout), restore 100 % traffic to the stable deployment immediately:

```bash
kubectl patch virtualservice triage-vs \
  -n triage \
  --type=merge \
  -p '{"spec":{"http":[{"route":[{"destination":{"host":"triage-stable"},"weight":100}]}]}}'
```

Verify traffic is restored:

```bash
kubectl get virtualservice triage-vs -n triage -o yaml | grep weight
# Expected: weight: 100 on triage-stable
```

### Step 3 — Roll back the stable deployment to previous model version (3 minutes)

Replace `PREVIOUS_VERSION` and `PREVIOUS_IMAGE_TAG` with the values from the pre-rollback check.

```bash
# Roll back serving image
kubectl set image deployment/triage-inference \
  inference=123456789.dkr.ecr.eu-west-1.amazonaws.com/triage-serving:PREVIOUS_IMAGE_TAG \
  -n triage

# Roll back model version env vars
kubectl set env deployment/triage-inference \
  MODEL_VERSION=PREVIOUS_VERSION \
  MODEL_ARTIFACT_URI=s3://mlops-models-eu-west-1/triage-vPREVIOUS_VERSION/model.onnx \
  -n triage

# Wait for rollout to complete
kubectl rollout status deployment/triage-inference -n triage --timeout=120s
```

### Step 4 — Update the model registry (2 minutes)

```bash
python3 -c "
import mlflow
client = mlflow.MlflowClient()

# Archive the bad version
client.transition_model_version_stage(
    name='triage-assistant',
    version='BAD_VERSION',
    stage='archived'
)

# Restore previous version to production stage
client.transition_model_version_stage(
    name='triage-assistant',
    version='PREVIOUS_VERSION',
    stage='production'
)

# Tag the rollback for audit trail
client.set_model_version_tag(
    name='triage-assistant',
    version='BAD_VERSION',
    key='rolled_back_at',
    value='$(date -u +%Y-%m-%dT%H:%M:%SZ)'
)
print('Registry updated.')
"
```

### Step 5 — Verify system is stable (2 minutes)

```bash
# Check error rate (should be < 0.1%)
curl -s "$PROMETHEUS_URL/api/v1/query" \
  --data-urlencode 'query=sum(rate(http_requests_total{job="triage-api",status_code=~"5.."}[5m])) / sum(rate(http_requests_total{job="triage-api"}[5m]))' \
  | jq '.data.result[0].value[1]'

# Check p95 latency (should be < 4000ms)
curl -s "$PROMETHEUS_URL/api/v1/query" \
  --data-urlencode 'query=histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket{job="triage-api",endpoint="/v1/studies/sync"}[5m])) by (le))' \
  | jq '.data.result[0].value[1]'

# Confirm model version in responses matches registry
curl -si https://triage-api.internal.example.com/v1/healthz | grep X-Model-Version
```

All three checks must pass before closing the incident.

---

## Post-Rollback Actions

Complete within **24 hours**:

- [ ] Open a post-mortem issue in GitHub with label `incident`
- [ ] Record timeline: when alert fired, when rollback started, when stable
- [ ] Identify root cause of the bad model version (offline evaluation gap? integration test miss?)
- [ ] Update offline evaluation gates in `lifecycle/lifecycle.md` if the root cause was an undetected regression
- [ ] Notify clinical team lead if any CRITICAL studies were scored during the incident window

---

## Escalation

If rollback does not stabilise the system within 10 minutes:

1. Page clinical informatics lead (`j.park@hospital.example.com`)
2. Consider taking the sync endpoint offline temporarily (return 503) to protect radiologists from bad scores
3. Engage platform engineering for infrastructure-level investigation

```bash
# Emergency: take sync endpoint offline (returns 503 to all clients)
kubectl scale deployment triage-inference --replicas=0 -n triage
# Re-enable once root cause is confirmed:
kubectl scale deployment triage-inference --replicas=2 -n triage
```
