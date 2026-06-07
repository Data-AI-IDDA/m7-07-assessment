# Emergency Model Rollback Runbook (Scenario X)

* **Service Domain:** B2C Retail Personalization Engine
* **Target SLO Context:** Availability < 99.5% OR $p_{95}$ Latency > 100 ms
* **Execution Authorization:** On-Call SRE / MLOps Engineer (No manager approval required for immediate traffic isolation)

---

## 🚨 Step 1: Verification & Trigger Thresholds
Execute this runbook immediately if **any** of the following automated monitoring thresholds are breached in `monitoring/alerts.yaml`:
1. `RecommendationErrorBudgetBurnRapid` is firing (Critical status).
2. `ModelVersionMismatchDetected` warning persists for > 5 minutes after a deployment.
3. System error rate on `/v1/recommendations` exceeds 0.5% over a 5-minute rolling window.

---

## 🛠️ Step 2: Emergency Mitigation Steps

### Phase A: Isolate Traffic via API Gateway Split
We route traffic completely away from the broken deployment layer without waiting for a new image build.

1. Open **Git Bash** (or your production cluster bastion terminal).
2. Execute the following command to adjust the cluster ingress traffic weights, routing **100% of traffic** back to the stable, previous production version (`v2.0.0`) and dropping the current canary (`v2.1.0`) to **0%**:

```bash
kubectl patch trafficrouting recommendation-engine-router --type merge -p '{"spec":{"canary":{"weight": 0}, "stable":{"weight": 100}}}'

```

3. Clear the upstream reverse proxy cache lines to prevent stale error schemas from caching on client devices:

```bash
redis-cli -h redis-gateway-cache.internal FLUSHALL

```

### Phase B: Verify Cluster Health Recovery

1. Monitor the live system logs for a reduction in 5xx responses:

```bash
kubectl logs -f deployment/recommendation-engine-stable -n production --tail=100 | grep "HTTP/1.1 200"

```

2. Confirm that the incoming metadata response headers have safely inverted back to the designated fallback version:
* `X-Model-Version: v2.0.0`
* `X-From-Cache: true` (or false if processing a cold start)



---

## 🛑 Step 3: Post-Mortem & Lockout

1. Lock the automated CI/CD pipeline deployment environment to prevent an accidental auto-retry of the bad build:

```bash
gh api -X PUT /repos/retail/ml-service/environments/production-canary/deployment-protection-rules -f state="locked"

```

2. File an incident task ticket labeled `Type: Incident-PostMortem` containing the triggering `X-Correlation-ID` hashes for the engineering team to review on Monday morning.
