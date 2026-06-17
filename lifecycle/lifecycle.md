graph TD

&#x20;   subgraph Data \& Training

&#x20;       A\[Radiology Data Ingestion] --> B\[Model Training \& Eval]

&#x20;       B -->|Push| C\[Model Registry: Development]

&#x20;   end

&#x20;   

&#x20;   subgraph Staging \& Validation

&#x20;       C -->|CI/CD Trigger| D\[Automated Tests: Recall > 0.95]

&#x20;       D -->|Pass| E\[Model Registry: Staging]

&#x20;       E --> F\[Security \& Vulnerability Scan]

&#x20;   end

&#x20;   

&#x20;   subgraph Production \& Compliance

&#x20;       F -->|Pass| G{Manual Sign-off}

&#x20;       G -->|Approved by Compliance| H\[Model Registry: Production]

&#x20;       H -->|Webhook| I\[Deploy to K8s PVC]

&#x20;   end

&#x20;   

&#x20;   subgraph Monitoring

&#x20;       I --> J\[Production Traffic]

&#x20;       J --> K\[Metrics: Drift \& Burn Rate]

&#x20;       K -->|Alert| L\[Retrain / Rollback]

&#x20;   end

