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

## Component Description

### 1. Mobile App
The client application used by end users. It sends requests to the backend to fetch personalized product recommendations and collects implicit feedback such as clicks, views, and purchases. This feedback is continuously used to improve model performance.

### 2. API Gateway
The entry point for all client requests. It handles routing, authentication, rate limiting, and request validation before forwarding traffic to the Recommendation API. It ensures system security and protects backend services from overload.

### 3. Recommendation API (FastAPI)
The core online serving layer responsible for handling inference requests. It orchestrates feature retrieval, communicates with the model server, and returns ranked product recommendations to the client. It is optimized for low-latency responses (p95 < 120ms).

### 4. Feature Store
A low-latency storage system that holds precomputed user and item features (e.g., browsing history, preferences, embeddings). It eliminates the need for expensive real-time computation during inference and ensures fast response times.

### 5. Product Catalog DB
Stores product metadata such as product IDs, categories, prices, and availability. It is used during inference to enrich recommendation results with up-to-date product information.

### 6. Model Server (Inference Service)
Hosts the trained machine learning model responsible for generating recommendations. It receives feature vectors from the Recommendation API and produces ranked predictions. It is deployed independently to allow scalable inference and model version control.

### 7. Recommendation Engine
Internal logic layer within the model server that processes input features and applies the trained model to generate ranked product recommendations.

### 8. Data Lake
Central storage for raw event data collected from user interactions and system events, including browsing behavior, purchase history, catalog updates, and feedback signals. It serves as the foundation for model training and analytics.

### 9. Feature Engineering
Transforms raw data from the Data Lake into structured features suitable for machine learning models. This includes aggregation, normalization, encoding, and feature generation processes.

### 10. Model Training
Training pipeline that uses historical data to train recommendation models. It optimizes model parameters based on defined objectives such as ranking accuracy and user engagement metrics.

### 11. Model Validation
Evaluation stage where trained models are tested against validation datasets using offline metrics such as precision, recall, and NDCG. Only models that meet performance thresholds proceed to the registry.

### 12. MLflow Model Registry
Central system for managing model versions. It tracks model metadata, performance metrics, and approval status. Only approved models are promoted to production deployment.

### 13. Approved Model
The validated and production-approved model version selected from the MLflow registry. It is packaged for deployment.

### 14. Docker Image Build
Containerization step where the approved model and inference service are packaged into a Docker image. This ensures consistency across environments.

### 15. Kubernetes Deployment
Orchestration layer responsible for deploying, scaling, and managing containers in production. It ensures high availability, auto-scaling, rolling updates, and self-healing capabilities.

### 16. Prometheus
Monitoring system that collects metrics from Recommendation API, Model Server, and Kubernetes infrastructure. It tracks latency, error rates, throughput, and system health.

### 17. Grafana Dashboards
Visualization layer built on top of Prometheus metrics. It provides real-time dashboards for system performance monitoring, including latency, traffic, and resource usage.

### 18. Alerting Engine
System that triggers alerts based on predefined thresholds such as high latency (>120ms), error rate spikes, system overload, or model performance degradation.