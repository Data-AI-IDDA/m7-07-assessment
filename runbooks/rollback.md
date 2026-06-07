# Emergency Rollback Procedures (Runbook)

This document provides immediate remediation protocols for on-call engineers when the active production model breaches safety parameters or causes cascading API failures.

## 1. Triage & Incident Verification
When a critical Prometheus alert triggers, immediately check the active status dashboard:
1. Verify the current failure blast radius via the API gateway error logs.
2. Check if the p95 latency spike correlates exactly with the timestamp of the latest model container rollout.

## 2. Fast Rollback Execution Sequence
If the active champion model is identified as the root cause, execute an immediate version rollback using the following command hierarchy.

### Step A: Revert Container Image Tag via Git/CLI
```bash
docker pull ghcr.io/zarifa-m/sensor_serving_api:previous_stable_champion
docker tag ghcr.io/zarifa-m/sensor_serving_api:previous_stable_champion ghcr.io/zarifa-m/sensor_serving_api:latest
```

### Step B: Force Kubernetes Cluster Deployment Update
kubectl rollout undo deployment/sensor-inference-api-deployment --namespace=production

### Step C: Verify Canary Stability Post-Rollback
kubectl get pods --namespace=production -w
curl -f -H "X-Model-Version: fallback" http://localhost:8000/health