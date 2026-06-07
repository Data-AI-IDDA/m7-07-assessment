# Runbook — Rollback the Recommendation Service

**Audience:** on-call, possibly at 3 a.m. **Goal:** restore a known-good model version fast.
Rollback works by redeploying a previous **immutable image tag** (model is baked in — ADR-0001), so there is no artifact-pull step that can fail.

---

## 1. Decide: do I roll back? (triggers)

Roll back **now** if any of these — they are the alerts in `monitoring/alerts.yaml`:

- [ ] `ErrorBudgetBurnFast` firing (≥14.4× burn, 1h & 5m) — **page**
- [ ] `ErrorBudgetBurnSlow` firing (≥6× burn, 6h & 30m) — **page**
- [ ] `LatencyP95Breach` — p95 > **120 ms** for 5m — **page**
- [ ] `ModelVersionMismatch` — an unexpected `X-Model-Version` serving prod traffic
- [ ] A deploy/canary in the **last 30 min** preceded the symptoms

If the symptom is a dependency outage (feature/candidate store down) **and** the model version is unchanged, rollback won't help → go to §5.

---

## 2. Identify current vs. last-good version

```bash
# Current production version (registry = source of truth)
./scripts/registry.sh current --model recsys-ranker --status production
# -> e.g. v2.3.1  (image tag recsys-ranker-v2.3.1-a1b2c3d)

# Confirm what is actually being SERVED (should match registry)
curl -sI https://api.example.com/v1/recommendations -X POST ... | grep -i X-Model-Version

# Last-good = previous production, kept per retention policy
./scripts/registry.sh previous --model recsys-ranker --status archived --was production
# -> e.g. v2.3.0  (image tag recsys-ranker-v2.3.0-f0e9d8c)
```

Record: BAD=`v2.3.1`  GOOD=`v2.3.0`  request-id sample=__________

---

## 3. Execute rollback

```bash
# Redeploy the previous immutable tag to 100%. No rebuild, no artifact fetch.
./scripts/deploy.sh --env production \
  --image ghcr.io/org/recsys-ranker:recsys-ranker-v2.3.0-f0e9d8c \
  --canary 100

# Stop any in-flight canary of the bad version
./scripts/deploy.sh --env production --abort-canary
```

Expected: new pods reach `/readyz` in ~20 s (model baked in). Rolling replace of all pods ≈ 2–3 min.

---

## 4. Verify recovery (within ~10 min)

- [ ] Served `X-Model-Version` now == GOOD on sampled responses
- [ ] `LatencyP95Breach` cleared (p95 back ≤ 120 ms)
- [ ] Error-budget burn alerts clearing (error ratio falling)
- [ ] `ModelVersionMismatch` cleared — only GOOD version serving
- [ ] HPA stable within 8–12 pods at current load

```bash
./scripts/registry.sh promote --model recsys-ranker \
  --image-tag recsys-ranker-v2.3.0-f0e9d8c --status production   # re-mark GOOD as production
./scripts/registry.sh set-status --model recsys-ranker \
  --version v2.3.1 --status rejected                              # quarantine BAD
```

---

## 5. If rollback does NOT recover

1. Confirm it's not a dependency: check `DependencyLatencyHigh`, feature/candidate store health.
2. If a store is down → fail over / scale the store; the service already degrades to popularity fallback.
3. If still broken → declare incident, page secondary, consider shedding load (lower HPA traffic / enable static fallback recommendations).

---

## 6. After action (next business day)

- [ ] File incident with timeline + request-id samples
- [ ] Keep BAD version `rejected` in registry; link root cause
- [ ] Add a regression test / load-test case that would have caught it (feeds G2)
- [ ] Review whether canary-watch thresholds should have auto-rolled-back sooner

---

**Cross-references:** triggers ↔ `monitoring/alerts.yaml` · versions/tags ↔ `lifecycle/model-registry.yaml` · latency budget ↔ `serving/capacity-plan.md` · auto-rollback ↔ CI `canary-watch` step in `cicd/.github/workflows/deploy-model.yml`.
