````md
# Model Rollback Runbook

## Purpose

This document describes the procedure to rollback the Recommendation Service to a previous stable model version in case of:

- Performance degradation
- Increased error rates
- Model drift detection
- Incorrect or unsafe recommendations
- Version mismatch between MLflow registry and production

---

## When to Trigger Rollback

Rollback MUST be triggered if any of the following alerts fire:

- HighLatencyP95 (>120ms for 5 minutes)
- ErrorRate > 1%
- ModelDriftDetected (severity: critical)
- ModelVersionMismatch (critical)
- Business KPI degradation (CTR drop > 10%)

---

## Rollback Strategy

We use **model version-based rollback via MLflow Registry + Kubernetes deployment rollback**.

---

## Step 1 — Identify Current Production Model

```bash
kubectl get deployment recommendation-api -n production
````

Check currently running image tag:

```bash
recommendation-service:1.2.0
```

---

## Step 2 — Check MLflow Registry

Verify last stable model:

```text
Model Name: recommendation-model
Approved Version: 1.1.0
```

---

## Step 3 — Rollback Kubernetes Deployment

Rollback to previous stable version:

```bash
kubectl set image deployment/recommendation-api \
recommendation-api=ghcr.io/recommendation-service:1.1.0 \
-n production
```

---

## Step 4 — Verify Rollout

```bash
kubectl rollout status deployment/recommendation-api -n production
```

Ensure pods are healthy:

```bash
kubectl get pods -n production
```

---

## Step 5 — Validate Metrics

Check Grafana dashboard:

* p95 latency < 120ms
* error rate < 1%
* CPU usage stable
* no drift alerts

---

## Step 6 — Confirm Model Version Alignment

Ensure deployed version matches MLflow:

```text
MLflow Registry: 1.1.0
Production: 1.1.0
```

---

## Step 7 — Communicate Incident

Notify:

* ML Engineering team
* DevOps / SRE team
* Product team (if KPI impact observed)

---

## Rollback Types

### 1. Quick Rollback (Preferred)

* Switch Kubernetes image tag
* No redeploy of infrastructure

---

### 2. Full Rollback (Rare)

Used if system instability persists:

* Rebuild environment from previous stable release
* Restore feature store snapshot
* Re-deploy model + API

---

## Post-Rollback Actions

After rollback:

* Run root cause analysis (RCA)
* Compare model versions (1.2.0 vs 1.1.0)
* Check feature drift logs
* Update MLflow staging gates
* Add new alert thresholds if needed

---

## Summary

Rollback must take **< 10 minutes** end-to-end.

Goal:

* minimize downtime
* restore stable recommendations
* preserve system observability

```
```
