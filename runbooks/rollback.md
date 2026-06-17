\# Runbook: Model Rollback



\*\*Trigger:\*\* `HighLatencyBurnRate` alert fires continuously, or `ModelVersionMismatch` alert triggers in `monitoring/alerts.yaml`.



\## Immediate Mitigation Actions

1\. \*\*Acknowledge Alert:\*\* Claim the alert in PagerDuty so the team knows you are investigating.

2\. \*\*Verify Issue:\*\* Check the Grafana dashboard to confirm if the p95 latency is actually > 4 seconds, or if multiple `X-Model-Version` tags are present in the HTTP headers.

3\. \*\*Execute Rollback:\*\* Because the model is mounted (not baked), we do not need to revert the Docker image. 

&#x20;  Run the following command to update the PVC to the previous known-good model tag:

&#x20;  ```bash

&#x20;  kubectl set env deployment/triage-worker MODEL\_DIR=/mnt/model/v1.0.0

