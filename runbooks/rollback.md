# Runbook: Model Rollback (Medical Triage)

## Overview
This runbook describes the procedure to revert the production model version to the last known stable version. Use this when `AvailabilityBurnRateHigh` or `TriageLatencyExceeded` alerts are triggered following a model deployment.

## Trigger Criteria
- **Alert:** `AvailabilityBurnRateHigh` (>10x burn)
- **Alert:** `TriageLatencyExceeded` (p95 > 4s for more than 5 minutes)
- **Manual:** Clinical report of significant degradation in urgency score accuracy.

## Immediate Actions (Checklist)

### 1. Identify Target Version
Check the Model Registry for the version tagged as `prod-previous`.
```bash
# Example command to check registry
ml-registry-cli get-tags --model x-ray-triage-cnn
```

### 2. Update Production Tag
Re-point the `prod-current` tag to the stable version identified in step 1.
```bash
# Force update the prod-current tag
ml-registry-cli tag --version <STABLE_VERSION> --tag prod-current --force
```

### 3. Restart Inference Workers
Force a rolling restart of the worker nodes to ensure they pull the correct model artifact from the registry.
```bash
# K8s example
kubectl rollout restart deployment/triage-worker -n production
```

### 4. Verify Rollback
Monitor the `ModelVersionMismatch` alert and check the `X-Model-Version` header in the logs.
- [ ] Confirm `worker_process_duration_seconds` returns to < 3s.
- [ ] Confirm `urgency_score` distribution matches historical baseline.

## Post-Mortem
- Do **NOT** delete the failing model version; keep it for clinical audit and bias analysis.
- Update the Incident Report with the specific `job_id` and `correlation_id` ranges impacted during the incident.
- Notify the Chief Medical Officer (CMO) that the system has reverted to version `<STABLE_VERSION>`.
