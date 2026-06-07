```mermaid
flowchart TD
    MobileApp["Mobile App"]
    
    UserBrowsing["User Browsing Events"]
    Purchase["Purchase Events"]
    Catalog["Product Catalog Updates"]
    Feedback["User Feedback / Clicks"]

    MobileApp --> Feedback
    MobileApp --> APIGateway["API Gateway"]
    
    UserBrowsing --> DataLake["Data Lake"]
    Purchase --> DataLake
    Catalog --> DataLake
    Feedback --> DataLake

    DataLake --> FeatureEng["Feature Engineering"]
    FeatureEng --> ModelTraining["Model Training"]
    ModelTraining --> ModelValidation["Model Validation"]
    ModelValidation --> MLflow["MLflow Model Registry"]
    MLflow --> ApprovedModel["Approved Model"]
    ApprovedModel --> DockerBuild["Docker Image Build"]
    DockerBuild --> K8s["Kubernetes Deployment"]

    APIGateway --> RecAPI["Recommendation API (FastAPI)"]
    
    RecAPI --> MobileApp
    RecAPI --> FeatureStore["Feature Store"]
    RecAPI --> CatalogDB["Product Catalog DB"]
    RecAPI --> ModelServer["Model Server (Inference)"]
    RecAPI --> Prometheus["Prometheus"]
    
    ModelServer --> RecEngine["Recommendation Engine"]
    ModelServer --> Prometheus
    
    K8s --> RecAPI
    K8s --> ModelServer
    K8s --> Prometheus
    
    Prometheus --> Grafana["Grafana Dashboards"]
    Grafana --> Alerts["Alerts Engine"]
```