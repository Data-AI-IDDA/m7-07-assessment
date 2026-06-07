# Model Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Training: CI Trigger
    Training --> Registration: Accuracy > 0.85
    
    state Registration {
        [*] --> Candidate: Log Artifacts
        Candidate --> Evaluation: Automated Tests
    }
    
    state Evaluation {
        [*] --> PerformanceCheck
        PerformanceCheck --> BiasAudit
        BiasAudit --> SecurityScan
    }
    
    Evaluation --> Staging: Success
    Staging --> Review: Trigger Notification
    
    state Review {
        [*] --> RegulatoryApproval
        RegulatoryApproval --> SignOff: CMO Approval
    }
    
    SignOff --> Production: Tag 'prod-current'
    Production --> Monitoring: Live Traffic
    
    Monitoring --> Retraining: Data Drift > 0.1
    Monitoring --> Rollback: Latency > 4s
    Rollback --> Production: Tag 'prod-previous'
```
