# Architectural Decision Record: 0002-baked-in-models

## 1. Context and Problem Statement
For the **Near-Real-Time Alerting Pipeline**, inference engines must start up reliably, autoscale rapidly during load spikes, and remain completely deterministic. We must decide whether to dynamically load model weights from a remote server when a container boots up (`dynamic mount`), or include the model files directly inside the immutable container image during the build phase (`baked-in model`).

## 2. Considered Options
* **Option A:** Dynamic volume mounting/downloading weights from an external Object Store at runtime.
* **Option B:** Baking the ~45 MB model weights directly into the multi-stage Docker image layers.

## 3. Decision Outcome
**Chosen Option: Option B (Baking model weights into the container image)**

### Positive Consequences
* **Instantaneous Autoscaling:** Container startup times are not bottlenecked by network latency while pulling a 45 MB file from an S3 bucket. Pods can spin up and achieve readiness in seconds.
* **High Reliability:** Eliminates a critical runtime dependency. If the remote object storage goes down, the serving containers can still scale up and process data successfully.
* **Immutability:** Each container tag represents a precise, locked combination of code and model weights, making rollback operations entirely safe and predictable.

### Negative Consequences
* **Larger Image Footprint:** Every model update requires compiling and pushing a new container image through the CI/CD pipeline, increasing image storage requirements.