# Rollback Runbook — recsys-api

**Audience**: on-call SRE, paged at 3am with no prior context. If you're
reading this because you got paged, start at "Trigger Conditions" and go.

## Trigger Conditions

Roll back if **any** of these fire (thresholds copied verbatim from
`monitoring/alerts.yaml` — do not eyeball a "close enough" number, check
the actual alert):

- [ ] `RecsysAvailabilityFastBurn` — 5xx rate > 1.44% sustained over both
      1h and 5m windows (14.4x burn rate)
- [ ] `RecsysLatencyP95Breach` — p95 latency on `/v1/recommendations` >
      120ms sustained for 5+ minutes
- [ ] `RecsysModelVersionMismatch` — more than 2 distinct
      `X-Model-Version` values in production responses for 10+ minutes
- [ ] Canary bake-window watcher (`scripts/watch_canary_burn_rate.py` in
      `cicd/deploy-model.yml`) reports a failure during the 30-min canary
      bake

If only `RecsysAvailabilitySlowBurn` or `RecsysFeatureDrift` fired
(ticket-severity, not page-severity in `alerts.yaml`), **do not roll
back** — investigate first. These indicate a slower-developing issue,
not an active incident.

## Rollback Steps

1. **Confirm the current production image tag.**
   ```
   kubectl get deployment recsys-api -n production -o jsonpath='{.spec.template.spec.containers[0].image}'
   ```
   Note the tag — this is what you're rolling back *from*.

2. **Identify the last known-good tag.**
   The registry always retains at least the last 3 production versions
   (`lifecycle/model-registry.yaml` retention policy). Check:
   ```
   python scripts/mlflow_promote.py --list-production-history --limit 3
   ```
   The tag immediately prior to the current one is almost always correct
   unless a previous rollback is already in progress — if unsure, check
   `#recsys-deploys` Slack channel for the last "full-rollout" message
   from `deploy-model.yml`.

3. **If a canary is active, kill it first — don't roll back the stable
   deployment.**
   ```
   helm uninstall recsys-api-canary --namespace production
   ```
   This alone resolves most `RecsysModelVersionMismatch` and canary
   burn-rate pages, since it removes the second model version from the
   traffic mix. Re-check the alert after this step before proceeding.

4. **If the stable deployment itself is bad (not just a canary), roll it
   back:**
   ```
   helm upgrade recsys-api ./deploy/helm/recsys-api \
     --namespace production \
     --set image.tag=<last-known-good-tag> \
     --set hpa.minReplicas=6 --set hpa.maxReplicas=20
   kubectl rollout status deployment/recsys-api -n production --timeout=180s
   ```

5. **Revert the model registry stage.**
   ```
   python scripts/mlflow_promote.py --version <last-known-good-version> --stage production --note "rollback: <alert name>, <timestamp>"
   ```
   This keeps `lifecycle/model-registry.yaml`'s registry state consistent
   with what's actually deployed — skipping this step is how you get a
   registry that lies about what's in production.

6. **Verify recovery.**
   - [ ] `X-Model-Version` header on live traffic shows only the rolled-back
         version — spot check:
         `curl -sI -X POST https://api.retailco.example/recsys/v1/recommendations ...`
   - [ ] p95 latency back under 120ms (Grafana: `recsys-api / latency`
         dashboard)
   - [ ] 5xx rate back under baseline (Grafana: `recsys-api / availability`
         dashboard)
   - [ ] Fast-burn alert (`RecsysAvailabilityFastBurn` or
         `RecsysLatencyP95Breach`) has cleared in Alertmanager

7. **Write the incident note.** One paragraph: what fired, what you did,
   what the last-known-good tag was, timestamp. Post in
   `#recsys-deploys`. Full postmortem is a separate process, not part of
   this runbook.

## What This Runbook Does NOT Cover

- Redis outages (feature store down) — that's a dependency failure, not a
  model rollback; see the (separate) infra on-call runbook.
- Feature drift retraining triggers — these are ticket-severity, feed
  back into `lifecycle/lifecycle.md` step 12, and are not an on-call
  rollback action.
