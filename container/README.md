# Container Image Plan — SensorGuard CriticalSensor Scorer

## Image Summary

| Property | Value |
|---|---|
| Base image | `python:3.11-slim` (Debian Bookworm slim) |
| Build strategy | Multi-stage (builder + runtime) |
| Model delivery | **Mounted** — downloaded from MLflow/S3 at pod startup |
| Image tag scheme | `sha-<git-sha>-<yyyymmdd>` (e.g. `sha-a3f8c21d-20260607`) |
| Estimated image size | ~420 MB (without model artifact) |
| Registry | AWS ECR — `123456789.dkr.ecr.us-east-1.amazonaws.com/sensorguard-rt-scorer` |
| Non-root user | `appuser` (UID 1001) |

---

## Bake-vs-Mount Decision

**Decision: Mount.** The model artifact (~180 MB) is downloaded from MLflow Registry
(S3 artifact store) at pod startup via `scripts/entrypoint.sh`. The pod's `/mnt/model`
directory is populated before the FastAPI server starts; the readiness probe (`/health`)
only passes once the model is loaded.

**Rationale (see also `architecture/adr/0002-mounted-vs-baked-model.md`):**

- Model is updated weekly; code is updated less frequently. Mounting decouples model
  promotion from image builds — a new model can be rolled out via an EKS rolling restart
  without a CI rebuild.
- Baking in would produce ~600 MB images, increasing push/pull time by ~30%.
- The `production` alias in MLflow is the single source of truth. Both the RT scorer and
  the batch Spark job resolve the same alias at startup.

---

## Multi-Stage Build Rationale

| Stage | Purpose | What's excluded from runtime |
|---|---|---|
| `builder` | Install Python packages with build tools | `build-essential`, `gcc`, pip cache |
| `runtime` | Lean production image | All build tools stripped; only `libgomp1` + `curl` retained |

The two-stage approach reduces the attack surface and image size. Build tools (`gcc`,
`build-essential`) are not present in the final image.

---

## Image Size Estimate

| Layer | Estimated Size |
|---|---|
| `python:3.11-slim` base | ~125 MB |
| `libgomp1` + `curl` (runtime deps) | ~8 MB |
| Python packages (FastAPI, LightGBM, MLflow client, pandas, prometheus-client) | ~280 MB |
| Application source (`src/`, `config/`, `entrypoint.sh`) | ~5 MB |
| **Total (compressed)** | **~418 MB** |
| Model artifact (mounted, not in image) | 180 MB |

---

## Required Environment Variables

| Variable | Description | Example |
|---|---|---|
| `MLFLOW_TRACKING_URI` | MLflow server URL | `http://mlflow.sensorguard.internal:5000` |
| `MLFLOW_MODEL_URI` | Model alias URI | `models:/sensorguard-failure-predictor/production` |
| `MODEL_LOCAL_PATH` | Where to download model | `/mnt/model` |
| `CRITICAL_SENSOR_CONFIG` | Path to critical sensor list YAML | `/app/config/critical_sensors.yaml` |
| `ALERT_THRESHOLD` | Score threshold above which alerts fire | `0.75` |
| `LOG_LEVEL` | Logging verbosity | `INFO` |
| `PORT` | HTTP server port | `8080` |

---

## Security Considerations

- Runs as non-root (`appuser`, UID 1001). EKS pod spec sets `runAsNonRoot: true`.
- No secrets baked into the image. AWS credentials are provided via EKS IAM role
  (IRSA — IAM Roles for Service Accounts) to access S3 at startup.
- Image is scanned by Trivy in CI before push (see `cicd/.github/workflows/deploy-model.yml`).
- Base image pinned to a digest in production CI runs (not shown in Dockerfile above for
  readability; CI overrides with `--build-arg BASE_DIGEST=sha256:...`).

---

## Startup Sequence

```
1. Pod scheduled by EKS
2. entrypoint.sh: mlflow artifacts download → /mnt/model/
   (typically 5–10 seconds for 180 MB over S3)
3. FastAPI server starts on :8080
4. /health returns 200 (model loaded + warm inference call passed)
5. EKS readiness probe passes → pod added to Service endpoints
6. Traffic begins routing to pod
```

Total time from pod start to traffic: **~25–35 seconds** (includes S3 download + server
startup + one warm inference). EKS `initialDelaySeconds: 30` is set accordingly.
