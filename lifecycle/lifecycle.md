# ML Lifecycle — Medical Imaging Triage Assistant

## End-to-End Lifecycle Diagram

```mermaid
graph LR
    A[Data Ingestion\nDICOM + labels from RIS] --> B[Data Validation\nGreat Expectations]
    B -->|schema pass| C[Feature Engineering\nDICOM normalisation]
    B -->|schema fail| X1[Alert: data engineer]
    C --> D[Model Training\nEfficientNet-B4\nGPU cluster]
    D --> E[Offline Evaluation\nAUROC  sensitivity  specificity]
    E -->|AUROC >= 0.92\nsensitivity >= 0.95| F[Register to staging\nMLflow]
    E -->|below threshold| X2[Reject: back to training]
    F --> G[Integration Tests\nsync + async + batch endpoints]
    G -->|all pass| H[Promote to awaiting-clinical-sign-off]
    G -->|any fail| X3[Reject: fix and re-register]
    H --> I[Clinical Reviewer Sign-Off\nnamed radiologist approval\nmax 48 h SLA]
    I -->|approved| J[Promote to production\nMLflow registry]
    I -->|rejected| X4[Reject + mandatory incident note]
    J --> K[Canary Deploy\n10 % traffic  30 min]
    K -->|error rate < 0.1 %\np95 < 4 s| L[Full Production\n100 % traffic]
    K -->|breach| M[Auto-rollback to previous version]
    L --> N[Production Monitoring\ndrift  latency  error rate]
    N -->|drift detected| O[Trigger retraining pipeline]
    N -->|model retired| P[Archive in registry]
```

---

## Stage Definitions

### 1. Data Ingestion
- Source: RIS (Radiology Information System) exports DICOM studies nightly + real-time during business hours
- Labels: radiologist reports linked to study UIDs
- Ingestion job runs in `eu-west-1`; raw data never leaves the region
- Data versioned with DVC; dataset hash stored in registry alongside model

### 2. Data Validation
- Tool: Great Expectations
- Checks: DICOM conformance, pixel value range, minimum slice count, label completeness
- Gate: pipeline halts and alerts data engineer if any expectation fails
- Validation report stored in audit store alongside training run metadata

### 3. Feature Engineering
- DICOM decompression → float32 normalisation → resize to 512×512
- Same preprocessing code as production pre-processor (shared library, version-pinned)
- Ensures training/serving consistency

### 4. Model Training
- Framework: PyTorch → exported to ONNX after training
- Hardware: 4× A100 GPU nodes (training cluster, separate from serving cluster)
- Experiment tracking: MLflow (same instance as registry)
- Every training run logs: dataset version, hyperparameters, random seed, environment hash

### 5. Offline Evaluation Gates

| Metric | Threshold | Rationale |
|--------|-----------|-----------|
| AUROC | >= 0.92 | Minimum clinical acceptability |
| Sensitivity (recall @ 0.5 threshold) | >= 0.95 | Missing a critical finding is the worst failure mode |
| Specificity | >= 0.70 | Avoid alert fatigue |
| p95 inference latency (batch benchmark) | <= 600 ms | Leaves budget for pre-processing and network |

### 6. Staging Registration
- Model registered in MLflow with stage `staging`
- S3 URI, dataset version, evaluation metrics, and training run ID recorded
- Image tag for the serving container recorded alongside model version

### 7. Integration Tests
- Deploy to staging environment (mirrors production, no real patient data)
- Run full suite: sync endpoint, async endpoint, batch endpoint, auth rejection, oversized study rejection
- Performance test: 100 studies/min for 5 minutes; verify p95 < 4 s

### 8. Clinical Sign-Off
- Model promoted to `awaiting-clinical-sign-off` in registry
- Email notification sent to named clinical reviewer (Dr. [name], Consultant Radiologist)
- Reviewer has 48 hours to approve or reject via the model registry UI
- Rejection requires a written reason; triggers mandatory post-mortem

### 9. Production Promotion & Canary Deploy
- On approval, model promoted to `production` in registry
- CI/CD pipeline executes canary: routes 10 % of traffic to new model version
- Canary runs for 30 minutes; automated gate checks error rate and p95
- Full rollout on pass; auto-rollback on breach (see `runbooks/rollback.md`)

### 10. Production Monitoring
- Drift detection: input pixel distribution vs training baseline (PSI weekly)
- Performance proxy: radiologist override rate (weekly review meeting)
- Latency and error rate: continuous (see `monitoring/alerts.yaml`)

### 11. Retraining Trigger
- Automatic: PSI drift score > 0.2 on two consecutive weekly checks
- Manual: radiologist override rate > 15 % in any 7-day window
- Retraining restarts the lifecycle from Step 3

### 12. Archival
- Retired models moved to `archived` stage in registry
- Model weights retained in S3 for 7 years (regulatory requirement)
- Audit logs referencing the model version remain readable