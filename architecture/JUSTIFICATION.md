## Architecture Justification

### 1. Why this architecture?
The chosen architecture follows a layered MLOps design separating data ingestion, model training, model registry, online inference, and observability. This separation is intentional to ensure:

* **Scalability:** Each layer (API, model server, feature store) can scale independently based on load.
* **Maintainability:** Training and serving pipelines are decoupled, allowing independent updates without system-wide downtime.
* **Reliability:** Failures in one component (e.g., feature pipeline) do not directly impact the serving layer.
* **Operational clarity:** Clear separation between offline (training) and online (serving) systems.

Given the system requirement of 800 RPS and p95 latency < 120ms, this architecture ensures low-latency inference by relying on precomputed features (Feature Store) and isolated model serving infrastructure. 

Additionally, the architecture supports:
* Continuous model retraining
* A/B testing of models
* Safe model promotion via registry

### 2. Why FastAPI?
FastAPI was selected as the inference API framework due to its:

* **High Performance:** FastAPI is built on ASGI and supports asynchronous request handling, making it suitable for high-throughput workloads such as 800 RPS recommendation traffic.
* **Native OpenAPI Support:** It automatically generates OpenAPI 3.1 specifications, ensuring API contract clarity and easy integration with frontend and backend services.
* **ML Ecosystem Compatibility:** Since most ML systems are Python-based, FastAPI integrates seamlessly with:
  * PyTorch / TensorFlow models
  * Pandas-based feature pipelines
  * MLflow model loading
* **Production Adoption:** FastAPI is widely used in production ML systems due to its balance of simplicity and performance.

### 3. Why Kubernetes?
Kubernetes is used as the orchestration layer to ensure production-grade reliability and scalability. Key reasons include:

1. **Horizontal Scaling:** Automatically scales Recommendation API and Model Server based on CPU/RPS load to handle peak traffic (800 RPS).
2. **Self-Healing:** Automatically restarts failed containers, ensuring high availability (99.9% SLA).
3. **Rolling Deployments:** Enables zero-downtime updates during model or service deployment.
4. **Load Balancing:** Distributes incoming traffic evenly across multiple service replicas.
5. **Industry Standard:** Kubernetes is widely adopted in companies such as Google, Netflix, and Airbnb for managing large-scale production systems.

---

## Conclusion
This architecture is designed to meet production-level requirements for low-latency, high-throughput recommendation systems while maintaining modularity, observability, and operational safety.