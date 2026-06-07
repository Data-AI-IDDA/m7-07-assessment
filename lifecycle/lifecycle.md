# Model Promotion Lifecycle & Governance Gates

The following state transition diagram illustrates the journey of a model from initial training to production retirement. Progression across each environment gate requires successful automated checks and explicit peer approvals.

```mermaid
stateDiagram-v2
    [*] --> Candidate : Training Run Complete (Git Commit Linked)
    
    state Candidate {
        [*] --> Structural_Validation
        Structural_Validation --> Performance_Evaluation : Meets Input/Output Schema
        Performance_Evaluation --> Registry_Staging : Offline Recall/Precision Target Met
    }
    
    Candidate --> Staging : Peer Code Review & Human Sign-Off
    
    state Staging {
        [*] --> Integration_Testing
        Integration_Testing --> Load_Testing : 200 RPS Smoke Test Passed
        Load_Testing --> Security_Compliance : Latency p95 <= 100ms & Vulnerability Scan Clean
    }
    
    Staging --> Production_Canary : Release Manager Approval
    
    state Production_Canary {
        [*] --> Traffic_Split_5_Percent
        Traffic_Split_5_Percent --> Operational_Audit : 24-Hour Soak Period (No Error Spikes)
    }
    
    Production_Canary --> Production_Full : Automatic Promotion Trigger
    
    state Production_Full {
        [*] --> Active_Serving
        Active_Serving --> Shadow_Mode : Superseded by Newer Model Version
    }
    
    Production_Full --> Decommissioned : Archived / Deleted from Cache
    Decommissioned --> [*]