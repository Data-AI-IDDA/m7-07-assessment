# Rollback Runbook — Recommendation Service

**Owner**: ML Platform On-call  
**Last updated**: 2026-06-06  
**Max execution time**: < 5 minutes to traffic restored

---

## When to Execute This Runbook

Execute **immediately** if any of the following are true within 30 minutes of a deploy:

| Trigger | Alert | Threshold |
|---|---|---|
| Error rate spike | `RecServiceErrorRateHigh` | 5xx rate > 0.5% for 1 min |
| Availability fast burn | `RecServiceAvailabilityBurnRateFast` | Burn rate > 14.4× |
| Latency fast burn | `RecServiceLatencyBurnRateFast` | p95 > 120 ms, burn rate > 14.4× |
| Model version stuck | `RecServiceModelVersionMismatch` | > 2 versions for > 10 min |

If you are unsure whether to roll back: **roll back first, investigate second**.

---

## Step 1 — Verify the problem is deploy-related (1 min)

- [ ] Open Grafana: `https://grafana.internal.example.com/d/rec-service/overview`
- [ ] Confirm error rate or latency spike correlates with the deploy timestamp
- [ ] Check `kubectl rollout history deployment/rec-service -n rec-prod` — confirm a deploy is in progress or recently completed

If the spike predates the deploy by > 10 min, this is **not** a deploy regression. Escalate to infra on-call instead.

---

## Step 2 — Roll back the Kubernetes deployment (1 min)

```bash
# Roll back to the previous revision
kubectl rollout undo deployment/rec-service -n rec-prod

# Watch the rollout complete
kubectl rollout status deployment/rec-service -n rec-prod --timeout=120s
```

Expected output: `deployment "rec-service" successfully rolled out`

---

## Step 3 — Verify traffic is healthy (1 min)

- [ ] Watch Grafana error rate panel — should return to < 0.1% within 60 s
- [ ] Watch p95 latency panel — should return to < 90 ms within 60 s
- [ ] Confirm `RecServiceErrorRateHigh` alert resolves (green) in Alertmanager
- [ ] Run a quick manual smoke test:

```bash
curl -s -X POST https://api.example.com/v1/recommendations \
  -H "Content-Type: application/json" \
  -H "X-Request-Id: rollback-check-$(date +%s)" \
  -d '{"user_id":"usr_smoketest","num_results":3}' | jq .model_version
```

Confirm the returned `model_version` matches the previous champion (not the rolled-back version).

---

## Step 4 — (Challenger only) Reset traffic split (30 s)

If the failed deploy was a **challenger** deployment (not a full champion swap):

```bash
# Set traffic back to 100% champion, 0% challenger
python scripts/set_traffic_split.py \
  --champion-weight 100 \
  --challenger-weight 0 \
  --namespace rec-prod
```

---

## Step 5 — Archive the failed model version in registry (2 min)

```bash
python scripts/promote_model.py \
  --model-name retail-rec-two-tower \
  --version <FAILED_VERSION> \
  --from-stage Production \
  --to-stage Archived \
  --reason "Rolled back: error rate spike post-deploy $(date -u +%Y-%m-%dT%H:%M:%SZ)"
```

---

## Step 6 — Create incident ticket

- [ ] Open incident in PagerDuty / Jira with:
  - Failed image tag (from `kubectl rollout history`)
  - Alert that fired (name + time)
  - Time to rollback (target: < 5 min from alert to traffic restored)
  - Link to Grafana snapshot showing the incident window
- [ ] Notify `#ml-platform-incidents` Slack channel

---

## What NOT to do

- ❌ Do not run `kubectl delete pod` — this causes unnecessary disruption. Use `rollout undo`.
- ❌ Do not manually edit environment variables on running pods to change the model version — the model is baked; you cannot hot-swap it without a new image.
- ❌ Do not archive the model version before verifying traffic is healthy (Step 3 must complete first).

---

## Recovery After Rollback

After rollback is stable (≥ 30 min clean), the ML Lead should:
1. Reproduce the failure in staging with the rolled-back image
2. Fix the root cause (model quality regression, inference bug, dependency issue)
3. Re-run the full CI/CD pipeline from `validate-registry` with a new model version
