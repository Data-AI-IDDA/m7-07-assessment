# End-to-End Model Lifecycle Flow

This document details the lifecycle stages and gates a recommendation model must pass through from training to production.

## Lifecycle Diagram

```mermaid
stateDiagram-v2
    [*] --> Training : Triggered by Airflow (Daily)
    Training --> Registry : Epochs complete & weights exported
    
    state Registry {
        [*] --> Draft : Registered with metadata
        Draft --> Candidate : Automated validation tests pass
    }

    state "Validation Gates (CI/CD)" as Val {
        Candidate --> AccuracyCheck : Meets offline F1/AUC threshold
        AccuracyCheck --> LatencyCheck : Inference latency < 40ms under simulated load
        LatencyCheck --> BiasCheck : Check user-segment fairness bias
    }

    Val --> Staging : Automated promotion
    
    state Staging {
        [*] --> ShadowTraffic : Routes 1% shadow traffic (read-only)
        ShadowTraffic --> ComplianceSignOff : Product & QA approval gate
    }

    ComplianceSignOff --> Production : Manual/Automated Gate Approved
    
    state Production {
        [*] --> CanaryDeployment : Roll out to 10% of active users
        CanaryDeployment --> FullRollout : Envoy routes 100% of target slot
        FullRollout --> ActiveServing : Live recommendations
        ActiveServing --> RollbackTriggered : Error/Latency alert fires
    }

    RollbackTriggered --> ActiveServing : Revert to previous stable version
```

## Detailed Stage Definitions

1. **Training (Offline)**: Daily retraining runs on a GPU cluster using historical logs (Parquet). The model artifacts and feature configurations are stored in an S3 bucket.
2. **Registration (Draft)**: Model metadata is logged to the Registry (e.g., MLflow) containing the S3 artifact URI, baseline F1-Score, features schema, and target code version.
3. **Automated Validation**: CI pipelines spin up a short-lived container to load the model and run test suites:
   - **Accuracy Check**: Verifies that the new model outperforms the current production baseline or a static threshold.
   - **Latency Check**: Asserts that p95 scoring time on 1000 sample requests is less than 40 ms.
   - **Bias Check**: Verifies recommendation equality across user demographics (avoiding demographic skew).
4. **Staging & Shadowing**: The model is deployed to the Staging cluster. The API Gateway duplicates 1% of production traffic and sends it to the staging pods (shadowing). Staging outputs are stored in logs but not returned to users.
5. **Promotion Sign-off**: Once the model registers no errors in shadowing for 4 hours and meets all technical thresholds, the Lead ML Engineer or Product Owner signs off on promotion.
6. **Production Canary**: The model is rolled out using a canary pattern (10% -> 50% -> 100%).
7. **Rollback**: If the error rate or latency spikes beyond SLO thresholds, a rollback is executed, immediately redirecting Envoy back to the previous stable release.
