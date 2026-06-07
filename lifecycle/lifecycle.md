# MLOps Lifecycle — Medical-Imaging Triage Assistant

## End-to-End Lifecycle Diagram

```mermaid
flowchart TD
    subgraph Data["Data Layer"]
        D1[DICOM Studies\nde-identified]
        D2[Ground Truth Labels\nradiologist sign-off]
        D3[Feature Store\nnormalized tensors]
    end

    subgraph Train["Training Phase"]
        T1[Data Validation\nGreat Expectations]
        T2[Model Training\nPyTorch · GPU cluster]
        T3[MLflow Experiment\nTracking]
        T4[Model Evaluation\nAUC · sensitivity · specificity]
    end

    subgraph Registry["Model Registry — MLflow"]
        R1[Candidate Version\nstage: None]
        R2[Staging Version\nstage: Staging]
        R3[Production Version\nstage: Production]
    end

    subgraph Approval["Regulated Promotion Gate"]
        A1[Automated Quality Gate\nCI checks pass\nAUC ≥ 0.92\nsensitivity ≥ 0.90]
        A2[Clinical Validation\nRadiologist review\non holdout set]
        A3[Manual Sign-off\nAWS CodePipeline\napproval action]
        A4[Compliance Review\nAudit trail verified\ndata lineage confirmed]
    end

    subgraph Deploy["Deployment Phase"]
        DP1[Export to ONNX\n+ TensorRT optimisation]
        DP2[Push to S3\nModel Repository\neu-west-1]
        DP3[Shadow Mode\n100% traffic mirrored\nno live predictions]
        DP4[Canary Release\n10% traffic live]
        DP5[Full Rollout\n100% traffic]
    end

    subgraph Serve["Serving — Triton on EKS"]
        S1[Triton Workers\ng4dn.xlarge × 2-4]
        S2[Model Version\nX-Model-Version header]
    end

    subgraph Monitor["Monitoring & Feedback"]
        M1[Latency · Throughput\nAUC drift detection]
        M2[Burn-rate Alerts\nPagerDuty]
        M3[Radiologist Feedback\noverride signals]
        M4[Retraining Trigger\nautomated or manual]
    end

    D1 --> T1
    D2 --> T1
    T1 --> T2
    T2 --> T3
    T3 --> T4
    T4 -->|"Register artifact"| R1
    R1 --> A1
    A1 -->|"Pass"| A2
    A1 -->|"Fail → reject"| R1
    A2 -->|"Pass"| A3
    A2 -->|"Fail → retrain"| T2
    A3 -->|"Approved"| A4
    A3 -->|"Denied → escalate"| A2
    A4 -->|"Promote to Staging"| R2
    R2 --> DP1
    DP1 --> DP2
    DP2 --> DP3
    DP3 -->|"Shadow metrics OK"| DP4
    DP3 -->|"Shadow metrics fail"| R2
    DP4 -->|"Canary metrics OK\n+ second sign-off"| DP5
    DP4 -->|"Canary degradation"| M2
    DP5 -->|"Promote to Production"| R3
    R3 --> S1
    S1 --> S2
    S2 --> M1
    M1 --> M2
    M1 --> M3
    M3 --> D3
    M2 -->|"Rollback"| R3
    M4 -->|"New training run"| T2
    D3 --> T2
```

## Stage Definitions

| Stage | MLflow Stage | Entry Gate | Exit Gate |
|-------|-------------|------------|-----------|
| Candidate | `None` | Training job completes | Automated quality gate passes |
| Staging | `Staging` | Quality gate + clinical validation + manual sign-off | Shadow mode metrics within baseline ±5% |
| Production | `Production` | Shadow mode pass + second sign-off | Model replaced by next version |
| Archived | `Archived` | Superseded by new Production version | Retained for audit (never deleted) |

## Promotion Requirements

### Candidate → Staging

All of the following must be satisfied:

1. **Automated quality gate (CI):**
   - AUC on holdout set ≥ 0.92
   - Sensitivity (recall for urgent class) ≥ 0.90
   - Specificity ≥ 0.85
   - p95 inference latency on GPU ≤ 800 ms (Triton benchmark)
   - No critical CVEs in model dependencies (Triton image scan)

2. **Clinical validation:** Named radiologist reviewer signs off on ≥ 200 holdout cases, confirming urgency scores are clinically coherent.

3. **Manual sign-off:** AWS CodePipeline approval action — approver must be a registered clinical lead or ML engineering lead. Approver identity logged in CloudTrail.

4. **Compliance review:** Data lineage confirmed (training data version logged in MLflow), no PHI in model weights (model card reviewed), data residency of training data confirmed.

### Staging → Production

1. Shadow mode for minimum 48 hours with ≥ 500 real studies processed.
2. Shadow AUC deviation from baseline < 5%.
3. No patient safety incidents flagged during shadow period.
4. Second manual sign-off (different approver from Staging sign-off).

## Rollback

See `runbooks/rollback.md`. The previous `Production` version is never deleted from MLflow or S3 — rollback is a promotion of the archived version, not a restoration from backup.

## Model Lineage Fields

Every registered model version in MLflow must carry:

```yaml
run_id: <mlflow_run_id>
training_data_version: s3://data-bucket/datasets/v{N}/manifest.json
training_data_hash: sha256:<hash>
holdout_auc: 0.94
holdout_sensitivity: 0.91
holdout_specificity: 0.87
triton_benchmark_p95_ms: 620
clinical_validator: dr.jane.smith@hospital.example
clinical_validation_date: 2026-06-01
staging_approver: alice@company.example
staging_approval_date: 2026-06-03
staging_cloudtrail_event_id: <event_id>
production_approver: bob@company.example
production_approval_date: 2026-06-07
production_cloudtrail_event_id: <event_id>
model_card_url: s3://registry-bucket/model-cards/v{N}/card.pdf
```
