# Container Image Plan — Triton Inference Worker

## Base Image

`nvcr.io/nvidia/tritonserver:24.04-py3`

- NVIDIA-maintained, updated monthly
- Includes CUDA 12.4, cuDNN 9, ONNX Runtime GPU, TensorRT 10
- Size: ~8 GB (compressed ~4 GB) — large but unavoidable for GPU inference
- Scan with `trivy` on every build; critical CVEs block deployment (see CI/CD pipeline)

## Bake vs Mount Decision: **Mount**

Model weights are **not** baked into the Docker image. They are loaded from S3 at container startup via `scripts/sync_model.sh`:

```bash
aws s3 sync \
  s3://xray-triage-model-artifacts-eu-west-1/triton-repo/${MODEL_VERSION}/ \
  /models/ \
  --region eu-west-1
```

### Rationale

| Factor | Bake | Mount (chosen) |
|--------|------|----------------|
| Image size | +1–3 GB per model version | No change |
| Model update | Requires full image rebuild + push | `sync_model.sh` only |
| Rollback | Redeploy previous image | Rollback env var + pod restart |
| Registry size growth | Every model version = new large image | Image reused across model versions |
| Audit trail | Model version in image tag | Model version in env var + CloudTrail S3 access log |

Chest X-ray urgency models (e.g., CheXNet-based ONNX) are typically 200–500 MB. Baking this into an 8 GB base image is wasteful and slows CI/CD. The Triton model repository pattern (S3 sync at startup) is the standard approach and aligns with how Triton expects to manage model versions.

The model version is passed via environment variable `MODEL_VERSION` (e.g., `1.0.0`) and verified at startup against the MLflow registry before serving begins.

## Multi-Stage Build

| Stage | Base | Purpose |
|-------|------|---------|
| `builder` | `python:3.11-slim` | Compile DICOM preprocessing libraries (pydicom, gdcm) |
| Final | `nvcr.io/nvidia/tritonserver:24.04-py3` | Runtime with preprocessing handlers + Triton |

The builder stage exists because GDCM (DICOM compression library) requires GCC at compile time. We do not ship GCC in the final image — only the compiled libraries are copied across.

## Size Estimate

| Component | Size |
|-----------|------|
| Triton base image | ~8 GB |
| Python preprocessing libs (pydicom, numpy, pillow) | ~180 MB |
| Application code + scripts | ~5 MB |
| **Total image** | **~8.2 GB** |
| Model weights (mounted, not baked) | ~300 MB (not in image) |

The 8 GB image size is driven entirely by CUDA + cuDNN + TensorRT. There is no meaningful optimisation available without abandoning GPU inference. The image is cached in ECR and pulled to GPU nodes; pull time on first scheduling is ~90 seconds on a `g4dn.xlarge` with a 10 Gbps network interface.

## Security Controls

- **Non-root user**: container runs as `triton` (UID from `useradd -r`)
- **Read-only filesystem**: Kubernetes pod spec sets `readOnlyRootFilesystem: true`; `/models` and `/tmp` are ephemeral volumes
- **No new privileges**: pod spec sets `allowPrivilegeEscalation: false`
- **Image scanning**: `trivy` scans on every CI build; HIGH/CRITICAL CVEs block push to ECR
- **ECR lifecycle policy**: images older than 90 days and not tagged `production` are expired

## Image Tagging Scheme

```
{ECR_REGISTRY}/xray-triage-triton:{git_sha}-{model_version}
```

Example: `123456789.dkr.ecr.eu-west-1.amazonaws.com/xray-triage-triton:a3f9c21-1.0.0`

The `{model_version}` suffix is the MLflow model version (semantic version). The `{git_sha}` is the short commit SHA of the inference code. This scheme allows the CI/CD pipeline and the model registry to independently verify that the correct code version is paired with the correct model version — see `lifecycle/model-registry.yaml` (`image_tag_format`).
