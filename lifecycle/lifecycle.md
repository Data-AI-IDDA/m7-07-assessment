# End-to-End MLOps Lifecycle

```mermaid
flowchart TD
    subgraph Data & Training
        RawData[(Sensor Data Lake)] --> Preprocess(Feature Engineering)
        Preprocess --> Train(Model Training Pipeline)
        Train --> Eval(Evaluation & Validation)
        Eval -->|Push Model Artifacts| Registry[(Model Registry)]
    end

    subgraph CI/CD & Packaging
        Registry -->|Webhook| CI(CI/CD Pipeline)
        SourceCode[Git Repository] -->|Commit| CI
        CI --> Build(Build Docker Image)
        Build --> Scan(Security & Vuln Scan)
        Scan --> Staging(Deploy to Staging)
        Staging --> IntegrationTests(Run Integration/Load Tests)
        IntegrationTests --> ProdApproval{Manual Sign-off}
        ProdApproval -->|Approved| Prod(Deploy to Production)
    end

    subgraph Production
        Prod --> AsyncWorker[Async Inference Workers]
        Prod --> BatchJob[Daily Batch Job]
        AsyncWorker --> Monitoring(Prometheus / Grafana)
        BatchJob --> Monitoring
        Monitoring -->|Data Drift / Degradation| RetrainTrigger{Retrain?}
        RetrainTrigger -->|Yes| Train
    end
```

## Description
1. **Training:** Models are trained offline using historical sensor data and pushed to the Model Registry (e.g., MLflow) along with their metadata.
2. **Packaging:** A GitHub Actions CI pipeline is triggered. It fetches the latest model from the registry, bakes it into a Docker image, and runs security scans.
3. **Staging & Approval:** The image is deployed to a staging environment where load tests verify latency bounds. The Lead ML Engineer must approve promotion to Production.
4. **Production:** The image is deployed to both the async worker pods and the batch job runners.
5. **Monitoring:** Prometheus scrapes operational metrics (latency, error rate, queue depth) and model metrics (prediction distributions) to detect drift, which can trigger a retraining cycle.
