# Runbook: Recommendation Model Rollback

This runbook describes the quick-reference procedures for an on-call engineer to roll back the B2C Recommendation Model in the event of an SLO breach or critical production anomaly.

---

## 1. Quick Diagnostics (Trigger Conditions)

Initiate this rollback checklist if any of the following alerts from [alerts.yaml](file:///c:/Users/aysum/m7-07-assessment/monitoring/alerts.yaml) are firing:
- **`SLOBurnRateCritical`** (Error rate > 1.44% for more than 2 minutes)
- **`LatencySLOBreach`** (p95 response time > 120 ms for more than 3 minutes)
- **`ModelVersionMismatch`** (Mismatch between Gateway routing version and returned `X-Model-Version` header > 1%)

---

## 2. Step-by-Step Rollback Execution

### Step 2.1: Identify the Healthy Previous Version
1. Query the Model Registry or Git deploy log to find the previous known stable version (e.g., `v1.2.0` before promoting `v1.3.0`):
   ```bash
   # View the current running model version config
   kubectl get configmap model-serving-config -o jsonpath='{.data.MODEL_VERSION}'
   ```
2. Log into the MLflow UI or run:
   ```bash
   # Retrieve list of recently promoted staging/production models
   aws ssm get-parameter --name "/ml/recommendation/production_version"
   ```

### Step 2.2: Revert the Model Version Pointer
Update the deployment config to point back to the stable version.

#### Option A: Via Kubernetes Environment Pointer (Fastest)
1. Run the following command to update the model version environment variable:
   ```bash
   kubectl set env deployment/recommend-service-production MODEL_VERSION="v1.2.0"
   ```
2. Force a rolling restart of the pod fleet to download and mount the stable model weights:
   ```bash
   kubectl rollout restart deployment/recommend-service-production
   ```
3. Monitor the deployment progress:
   ```bash
   kubectl rollout status deployment/recommend-service-production --timeout=120s
   ```

#### Option B: Via Envoy Gateway Traffic Override
If the bug is in the routing layer itself or if you need to bypass a model version immediately:
1. Revert the Envoy VirtualService configuration to send 100% of traffic to the stable production deployment:
   ```bash
   kubectl apply -f cicd/k8s/envoy-production-100pct.yaml
   ```

---

## 3. Post-Rollback Verification Checklist

Verify that recovery is complete using the following checks:
- [ ] **Error Rates**: Access the Grafana Dashboard and verify that the 5xx HTTP error rate has dropped below **0.1%**.
- [ ] **p95 Latency**: Confirm that p95 latency has stabilized below **120 ms** (typically around 90-100 ms).
- [ ] **Header Verification**: Run a manual query curl to check the returned headers:
  ```bash
  curl -I "https://api.retail.example.com/v1/recommend?user_id=usr_94810284"
  ```
  Ensure `X-Model-Version` matches the rolled-back target version (e.g., `v1.2.0`) and the HTTP status is `200 OK`.
- [ ] **Alerts Check**: Verify that `SLOBurnRateCritical` and `LatencySLOBreach` alerts have changed to `RESOLVED` in Prometheus Alertmanager.

---

## 4. Pipeline Freeze & Post-Mortem
1. Disable automated promotions in GitHub Actions:
   ```bash
   gh workflow disable "Model Deployment Pipeline" --repo AysuAnar/m7-07-assessment
   ```
2. Open a Post-Mortem issue describing the failure mode, metrics, and logs containing the correlation IDs (`X-Correlation-ID`) corresponding to the error window.
