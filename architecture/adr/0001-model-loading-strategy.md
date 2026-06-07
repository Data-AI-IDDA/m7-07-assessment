# ADR 0001: Model Loading Strategy - Dynamic Mounting from Object Store

## Status
Approved

## Context
Our personalized B2C retail recommendation model is retrained daily to account for changing user behaviors, inventory modifications, and seasonal catalog updates. The serialized model file (LightGBM) is approximately 120 MB.

We need to choose between two model loading strategies:
1. **Baked-in Model**: Package the model file directly inside the container image during the CI build.
2. **Mounted Model**: Keep the container image model-agnostic, and mount the model file from an external store (e.g., S3/GCS or shared volume) at runtime or pod initialization.

## Decision
We will use the **Mounted Model** approach. 

During Kubernetes pod startup, an init-container will query the Model Registry (or use a configuration-defined URL) to fetch the target model weights from S3, save them to a shared memory volume (`/dev/shm` or fast local SSD storage), and make them accessible to the runner container. The runner container will load the model into memory at startup.

## Consequences
- **Build Speeds**: Container builds are decoupled from model retraining. The Docker image is only built when the API code changes, resulting in faster CI/CD run times (< 2 minutes) and lower registry storage costs.
- **Rollback Speed**: Model rollbacks do not require a container deployment. We can roll back a model version by updating the Kubernetes ConfigMap or Model Registry pointer, triggering a rolling restart or hot-reload of the pods (taking less than 15 seconds per pod).
- **Startup Overhead**: Pod startup time increases by ~5 seconds due to the model download phase from S3. This requires adjusting Kubernetes startup probes to avoid premature pod restarts.
- **Traceability**: Because the model isn't hardcoded in the image, the inference service must explicitly load the model ID from metadata and expose it via the `X-Model-Version` response header for auditability and verification.
