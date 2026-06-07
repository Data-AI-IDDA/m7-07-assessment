# Container Plan

## Base Image

`python:3.11-slim` (Debian Bookworm slim variant)

Chosen over `python:3.11-alpine` because faiss-cpu wheels require glibc. Alpine would require compiling FAISS from source, adding ~20 min to CI build time with no meaningful size reduction after the index is included.

## Multi-Stage Build

| Stage | Purpose | Key Output |
|---|---|---|
| `base` | Shared runtime deps (libgomp1 for OpenMP FAISS threads) | Layer cached across builds |
| `builder` | pip install + FAISS index build script | `/install` (packages), `index.faiss` |
| `final` | Minimal runtime image | Deployed image |

The `builder` stage installs build-essential but it does not appear in the final image. The final stage copies only:
- `/install` (Python packages)
- `index.faiss` (~800 MB)
- `src/` (application code, ~5 MB)

## Bake vs. Mount Decision

**The FAISS index is baked into the image.** See [ADR 0001](../architecture/adr/0001-cpu-inference-faiss.md) for full rationale.

Summary: baking gives us a single artifact (the image tag) that unambiguously identifies model weights + index version, enabling zero-ambiguity rollbacks. The cost is a larger image and a full CI rebuild on catalog refresh.

## Image Size Estimate

| Layer | Estimated Size |
|---|---|
| python:3.11-slim base | ~130 MB |
| Runtime system libs (libgomp1) | ~2 MB |
| Python packages (torch ONNX runtime, faiss-cpu, fastapi, redis, etc.) | ~280 MB |
| FAISS index (1 M SKUs, IVF256, float32, 512-dim) | ~800 MB |
| Application source code | ~5 MB |
| **Total (uncompressed)** | **~1.22 GB** |
| **Total (compressed, ECR)** | **~680 MB** |

ECR pull time on `c6i.2xlarge` (10 Gbps NIC): ~55 s for a cold pull. Warm nodes use the cached layer; only changed layers are pulled (~5 MB for code-only changes).

## Security Posture

- Non-root user (`appuser`, UID 1001) created and set as `USER` in final stage.
- No `sudo`, no `setuid` binaries in final image.
- `pip install --no-cache-dir` prevents pip cache from inflating the image.
- Image scanned by Trivy in CI pipeline; HIGH/CRITICAL CVEs block promotion.
- `ARG MODEL_VERSION` and `ARG GIT_SHA` injected at build time and set as env vars; no secrets in image layers.
- Redis URL and other runtime config injected via Kubernetes `env` from Secrets/ConfigMap; not in Dockerfile.

## Build Arguments

| Argument | Description | Example |
|---|---|---|
| `MODEL_ARTIFACT_URI` | S3 URI of ONNX model weights | `s3://ml-artifacts/.../model.onnx` |
| `FAISS_INDEX_URI` | S3 URI of serialised FAISS index | `s3://ml-artifacts/.../index.faiss` |
| `MODEL_VERSION` | Semantic version | `1.4.2` |
| `GIT_SHA` | Short git SHA (8 chars) | `a1b2c3d4` |

Final image tag: `v{MODEL_VERSION}-{GIT_SHA}` e.g. `v1.4.2-a1b2c3d4`

## Pod Resource Limits (Kubernetes)

```yaml
resources:
  requests:
    cpu: "3"
    memory: "3Gi"
  limits:
    cpu: "6"
    memory: "4Gi"
```

FAISS index loads into process memory at startup (~1.0 GB). The remaining headroom covers the ONNX Runtime inference graph and Redis client connection pool.
