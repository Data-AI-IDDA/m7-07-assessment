# Rollback Runbook — Recommendation Service

**Estimated time to complete:** 5–10 minutes  
**Last reviewed:** 2026-06-07  
**Owner:** ML Platform on-call

---

## Trigger Conditions

Initiate this runbook immediately when ANY of the following alerts fire and do not self-resolve within **5 minutes**:

| Alert | Threshold | Severity |
|---|---|---|
| `RecommendationSLO_AvailabilityFastBurn` | Error budget burn rate ≥ 14.4× | P1 — page |
| `RecommendationSLO_LatencyFastBurn` | Latency budget burn rate ≥ 14.4× | P1 — page |
| `RecommendationHighErrorRate` | 5xx rate > 1 % for 2 min | P1 — page |
| `RecommendationFeatureDriftCritical` | PSI > 0.4 | P1 — page |
| `RecommendationModelVersionMismatch` | > 1 model version in traffic for > 15 min | Warning — escalate if business impact confirmed |

---

## Step 1 — Confirm the Incident

- [ ] Open the [SLO dashboard](https://grafana.internal/d/rec-slo-dashboard) and confirm the alert is not a false positive (scrape gap, deployment rollout in progress).
- [ ] Check `#ml-alerts` Slack for related alerts (Redis outage, upstream data pipeline failure).
- [ ] Note the currently deployed image tag: `kubectl get deployment recommendation-service -n recommendation -o jsonpath='{.spec.template.spec.containers[0].image}'`

---

## Step 2 — Identify the Previous Stable Image

```bash
kubectl rollout history deployment/recommendation-service -n recommendation
```

The previous revision is `REVISION - 1`. Confirm its image tag corresponds to the last known good `Champion` model in MLflow.

```bash
kubectl rollout history deployment/recommendation-service -n recommendation --revision=<PREVIOUS_REVISION>
```

Expected image pattern: `v{MODEL_VERSION}-{GIT_SHA}` matching a `Champion` entry in the MLflow registry.

---

## Step 3 — Execute Rollback

```bash
kubectl rollout undo deployment/recommendation-service -n recommendation
```

Monitor rollout:

```bash
kubectl rollout status deployment/recommendation-service -n recommendation --timeout=300s
```

All pods should report `Running` and pass readiness probe within **3 minutes**. The readiness probe blocks traffic until the FAISS index and model weights are loaded.

---

## Step 4 — Verify Recovery

- [ ] Run smoke test:

```bash
curl -s -o /dev/null -w "%{http_code}" \
  -X POST https://api.internal/v1/recommend \
  -H "Content-Type: application/json" \
  -d '{"user_id":"rollback-verify","context":{"surface":"home_screen"}}' \
```

Expected: `200`

- [ ] Confirm `X-Model-Version` header matches the previous stable version.
- [ ] Confirm 5xx rate on [SLO dashboard](https://grafana.internal/d/rec-slo-dashboard) returns below 0.1 % within 5 minutes.
- [ ] Confirm p95 latency returns below 120 ms within 5 minutes.

---

## Step 5 — Demote Faulty Model in MLflow

```bash
python scripts/demote_model.py \
  --model-name retail-recommendation-two-tower \
  --version <FAULTY_VERSION> \
  --stage Archived \
  --reason "Rolled back due to production incident <INCIDENT_ID>"
```

This prevents the faulty version from being accidentally re-promoted.

---

## Step 6 — Annotate the Incident in Grafana

```bash
curl -X POST https://grafana.internal/api/annotations \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $GRAFANA_API_KEY" \
  -d '{"tags":["rollback","recommendation-service"],"text":"Rollback to <PREVIOUS_IMAGE_TAG> — <INCIDENT_ID>"}'
```

---

## Step 7 — Post-Incident

- [ ] Open incident ticket and link to this runbook execution.
- [ ] Post rollback summary to `#ml-platform-team`: version rolled back from, version rolled back to, time to recovery.
- [ ] Schedule root-cause analysis within 48 hours.
- [ ] Block re-promotion of faulty version until RCA is complete.

---

## Escalation

If rollback does not resolve the alert within **10 minutes**:

1. Escalate to ML Platform Lead (PagerDuty secondary on-call).
2. Consider disabling the personalization layer entirely: route 100 % of traffic to the cold-start fallback pod:

```bash
kubectl scale deployment recommendation-service --replicas=0 -n recommendation
kubectl scale deployment recommendation-fallback --replicas=8 -n recommendation
```

This eliminates model-related failures at the cost of non-personalized recommendations.
