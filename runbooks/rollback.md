# Incident Response Runbook: 3-Minute Service Recovery & Rollback

## Emergency Step 1: Confirm the Operational Trigger

An automated emergency rollback is required immediately if any of the following alerts trigger via Prometheus/PagerDuty:

- **HighInferenceErrorRate:** Live 5xx errors remain above 0.5% for over 2 minutes straight.
- **LatencySLOBurnRateAlert:** Target execution speeds exceed 50ms inside the serving engine.

## Emergency Step 2: Check Active Version Mismatch

Run this quick command inside your deployment bash terminal to see what version is currently running on live cluster nodes:

```bash
curl -s http://production-inference-gateway/v1/recommendations/sync \
  -H "X-Model-Version: diagnostic-ping" | grep -i "X-Model-Version"
```
