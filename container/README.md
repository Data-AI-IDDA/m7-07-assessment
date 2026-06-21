# Container Plan — Inference Service

## Base Image

`python:3.11-slim` (Debian Bookworm slim)

Chosen over `python:3.11-alpine` because ONNX Runtime and pydicom have native dependencies that are easier to satisfy on glibc than on musl. Chosen over a full Debian image to keep size down.

For GPU inference the pod spec adds the NVIDIA device plugin; the image itself does not include CUDA libraries (they are provided by the node's container runtime via the nvidia-docker2 shim).

---

## Multi-Stage Build

| Stage | Base | Purpose | What it adds to final image |
|-------|------|---------|----------------------------|
| `builder` | python:3.11-slim | Install Python deps | Nothing (only /venv is copied) |
| `runtime` | python:3.11-slim | Run the server | /venv, /app/src, runtime apt libs |

The builder stage installs gcc and other build tools to compile any C extensions. These are **not** present in the final image.

---

## Bake vs Mount Decision

**Model weights are mounted, not baked.**

See [architecture/adr/0002-model-mount.md](../architecture/adr/0002-model-mount.md) for full reasoning.

At pod startup, a Kubernetes init container runs:

```bash
aws s3 cp $MODEL_ARTIFACT_URI /app/model/model.onnx
```

The `MODEL_ARTIFACT_URI` environment variable is injected by the deployment manifest and is set to the S3 URI recorded in the model registry for the currently active model version.

---

## Image Size Estimate

| Layer | Estimated size |
|-------|---------------|
| python:3.11-slim base | ~130 MB |
| Runtime apt packages (libgomp1, libglib2.0) | ~15 MB |
| Python dependencies (onnxruntime, fastapi, pydicom, boto3, etc.) | ~450 MB |
| Application source code | ~5 MB |
| **Total (without model weights)** | **~600 MB** |

Model weights (~800 MB) are mounted at runtime, not included in the image.

---

## Security Measures

- Runs as non-root user (`appuser`, UID 1001)
- No build tools (gcc, pip) in the final image
- No secrets in the image; all secrets injected via Kubernetes secrets at runtime
- Image scanned with Trivy in CI before push (see `cicd/.github/workflows/deploy-model.yml`)
- Base image pinned to a specific digest in production builds (not shown here for readability)

---

## Required Environment Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `MODEL_ARTIFACT_URI` | S3 URI of the ONNX model to load | `s3://mlops-models-eu-west-1/triage-v3.2.1/model.onnx` |
| `MODEL_VERSION` | Human-readable version string (used in `X-Model-Version` response header) | `3.2.1` |
| `AUDIT_BUCKET` | S3 bucket for immutable audit logs | `mlops-audit-eu-west-1` |
| `POSTGRES_DSN` | Connection string for prediction store | `postgresql://user:pass@host/db` |
| `ENVIRONMENT` | Deployment environment | `production` |