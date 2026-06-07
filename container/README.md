# Container Image Plan — recsys-ranker

## Bake vs. mount: **BAKE** (decided in [ADR-0001](../architecture/adr/0001-bake-model-into-image.md))

The model artifact is copied into the image at build time. One image = one model version. This gives immutability, trivial rollback (redeploy a previous tag), and no hot-path/startup dependency on object storage. The trade-off — larger images and a full build per model update — is accepted because it aligns model releases with the CI/CD gates.

## Base image

| Layer | Choice | Why |
|---|---|---|
| Base | `python:3.12-slim` (Debian slim) | Small, well-supported, glibc (needed by native ranker/embedding libs). Not `alpine` — musl breaks many numeric wheels. |
| Build tooling | isolated in `builder` stage | Compilers never reach the runtime image. |
| Runtime user | non-root `app` (uid 10001) | Least privilege. |

## Multi-stage layout

1. **builder** — installs Python deps with hash-pinned `requirements.txt` (`--require-hashes`) into a venv.
2. **model** — pulls the exact artifact for `MODEL_VERSION` from the registry's artifact store and verifies `MODEL_SHA256`. Build fails on integrity mismatch.
3. **runtime** — slim, non-root; copies only the venv and the model artifact + app code. No build tools, no curl/zstd in the final layer.

## Size estimate

| Component | Approx size |
|---|---|
| `python:3.12-slim` base | ~150 MB |
| Python deps (fastapi, uvicorn, numpy, ranker runtime) | ~350 MB |
| Model artifact (ranker + compressed item embeddings) | ~850 MB |
| App code | ~5 MB |
| **Final image (uncompressed)** | **≈ 1.35 GB** |

Matches the ~1.4 GB figure quoted in ADR-0001, the root README, and the capacity plan.

## Build arguments (supplied by CI from the registry)

| Arg | Example | Source |
|---|---|---|
| `MODEL_VERSION` | `v2.3.1` | registry `model_version` → also the `X-Model-Version` value |
| `MODEL_ARTIFACT_URI` | `s3://recsys-models/recsys-ranker/v2.3.1/model.tar.zst` | registry artifact pointer |
| `MODEL_SHA256` | `9f1c...` | registry integrity field |

Resulting image tag (CI): `recsys-ranker-v2.3.1-<gitSha7>` — the scheme the registry expects (`lifecycle/model-registry.yaml`).

## Runtime behavior

- Reads `MODEL_VERSION` env var to stamp the `X-Model-Version` response header.
- Loads the model from `/model` at startup (no network fetch).
- Exposes `/healthz` (liveness) and `/readyz` (readiness, returns 200 only after the model is loaded). k8s probes use these.
- 2 uvicorn workers per pod; per-pod concurrency further bounded by k8s CPU limits (see `serving/capacity-plan.md`).

## Security posture

- Non-root, no shell tooling in runtime layer.
- Hash-pinned dependencies (`--require-hashes`).
- Image scanned with Trivy in CI; **build fails on HIGH/CRITICAL** (see `cicd/`).
- Distro and base pinned; rebuilt on base CVEs.
