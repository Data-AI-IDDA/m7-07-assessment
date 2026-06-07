# Container Packaging Strategy

This directory contains the packaging configuration for the inference service.

## 1. Base Image Selection

We selected `python:3.11-slim` as the base image for the following reasons:
- **Alpine Avoidance**: While Alpine yields smaller images, scientific libraries like NumPy, Pandas, and LightGBM require dynamic linking to `glibc`. Compiling these on Alpine (which uses `musl libc`) is slow, prone to segmentation faults, and results in larger final binaries because wheels must be built from source.
- **Minimal Attack Surface**: The `-slim` variant strips out developer tools and non-essential libraries, significantly reducing CVE counts while preserving a stable Debian-based environment.

---

## 2. Bake vs. Mount Decision

Following **[ADR 0001](file:///c:/Users/aysum/m7-07-assessment/architecture/adr/0001-model-loading-strategy.md)**, model weights are **mounted at runtime**, not baked into the image.

- **Mount Point**: `/mnt/models` (configured via `MODEL_DIR` environment variable).
- **Dynamic Loading**: During Kubernetes deployment, an `initContainer` running a lightweight AWS CLI/gcsutil image downloads the target model file from the Object Store (matching the tag in the Model Registry) to a shared memory volume.
- **In-Memory Cache**: The FastAPI application reads the model weights from the mount at startup and keeps them cached in memory for sub-millisecond scoring performance.

---

## 3. Image Size Sizing & Breakdown

Using multi-stage builds and excluding model weights allows us to maintain a lightweight runner image:

| Component | Estimated Size | Details |
| :--- | :--- | :--- |
| **Base OS Layer** (`python:3.11-slim`) | ~120 MB | Base Debian layer |
| **System Libraries** (`libgomp1`, `curl`) | ~10 MB | OpenMP library for LightGBM parallelization |
| **Python Dependencies** (via wheels stage) | ~120 MB | FastAPI, Uvicorn, LightGBM, Redis-py, Gunicorn |
| **Application Code** | < 1 MB | FastAPI source scripts |
| **Model Weights** | **0 MB** | Excluded (mounted dynamically at runtime) |
| **Total Virtual Image Size** | **~250 MB** | High-speed registry transfers and scheduling |

---

## 4. Security Auditing & Runtime Practices

- **Non-Root Execution**: The container runs under `appuser` (UID `10001`, GID `10001`) with `/bin/false` shell access. It has no root permissions on the host.
- **Health Verification**: A container health check query `/health` runs every 30 seconds. If the application freezes or crashes (e.g., due to Redis connection loss), Kubernetes restarts the pod.
- **Read-Only Root Filesystem**: The image is configured to allow running with a read-only root filesystem. The only writeable path is the mounted `/mnt/models` directory (which uses a temporary in-memory `emptyDir` volume).
