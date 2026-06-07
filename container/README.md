# Container Image Plan

## Image Strategy: Bake vs. Mount
We employ a **Bake-in Strategy**. The `industrial-sensor-xgboost` model artifact is downloaded during the CI/CD pipeline and copied directly into the Docker image (`COPY models/ /app/models/`).

### Justification
- **Immutability:** Each container image tag (e.g., `v1.2.0`) corresponds exactly to the code and the model weights evaluated at that time. There is no risk of the model changing out from under the code at runtime.
- **Fast Startup:** Inference pods can scale up instantly without waiting to download 150 MB from an external object store. This is critical for our async queue workers to handle sudden MQTT bursts.

## Base Image
We use `python:3.11-slim` as the base image.
- **Why not Alpine?** Python packages with C-extensions (like `xgboost`, `numpy`, `pandas`) often lack `musl` wheels, meaning Alpine requires compiling them from source. This slows down builds and introduces instability. The `slim` Debian-based image uses standard `glibc`, ensuring compatibility with pre-compiled `manylinux` wheels.

## Size Estimate
- **Base image (Python 3.11-slim):** ~45 MB (compressed)
- **Dependencies (XGBoost, FastAPI, Uvicorn, Pandas):** ~200 MB
- **Model weights:** ~150 MB
- **Application code:** < 1 MB
- **Estimated Total Size:** ~400 MB compressed. This is well within acceptable limits for fast container pull times on standard Kubernetes nodes.
