# Container Image Plan

## Bake vs. Mount

**Decision: bake the model artifact into the image.** Full rationale in
[`architecture/adr/0001-bake-model-into-image.md`](../architecture/adr/0001-bake-model-into-image.md).
Summary: at ~200MB, the artifact is small enough that baking doesn't bloat
the image meaningfully, and baking removes cold-start fetch latency that
the 120ms p95 budget can't absorb during HPA scale-up events.

## Base Image

`python:3.11-slim` (Debian-based slim variant). Chosen over `python:3.11`
(full) to avoid ~700MB of unneeded build tooling in the runtime layer, and
over an Alpine base to avoid musl-libc compatibility issues with
`onnxruntime` and `lightgbm` wheels, which ship glibc-linked binary
wheels on PyPI.

## Multi-Stage Layout

1. **`builder`**: installs Python dependencies into an isolated prefix
   using build-essential (needed for a couple of packages with native
   extensions). This stage and its `build-essential` layer never reach the
   final image.
2. **`model-fetch`**: pulls the promoted model artifact from the MLflow
   registry at build time, using build args set by CI from the resolved
   production version, and verifies its SHA-256 checksum before it's
   allowed into the final stage. This stage's MLflow/boto3 tooling also
   never reaches the final image.
3. **`runtime`**: copies only the installed Python packages, the verified
   model artifact, and application source into a fresh `python:3.11-slim`
   layer. Runs as a non-root user (`appuser`, uid 10001). No build
   tooling, no package manager cache, no MLflow client.

## Size Estimate

| Layer | Estimated size |
|---|---|
| `python:3.11-slim` base | ~120 MB |
| Python dependencies (onnxruntime, lightgbm, redis client, fastapi/uvicorn, prometheus client) | ~145 MB |
| Model artifact (`rec-ranker.onnx` 45MB + `embeddings.int8.bin` 155MB) | ~200 MB |
| Application source | <5 MB |
| **Total (estimated)** | **~470 MB** |

This is a sane size for a container carrying a baked-in model of this
scale — well under the point where pull latency on cold nodes would
meaningfully hurt scale-up responsiveness (multi-GB images are where that
starts to bite). If a future model version grows substantially past this,
revisit ADR 0001.

## What's In-Process vs. External

Per ADR 0002, retrieval and ranking run in the same container/process —
there is no separate retrieval sidecar. What *is* external:

- **Redis** (feature store, embedding table, ANN index) — not in the
  image; connected to at runtime via the `REDIS_ENDPOINT` env var.
- **Popularity fallback list** for cold-start users — cached locally in
  each replica's memory at startup (small, <1MB) and refreshed on a
  15-minute pull from Redis, so a transient Redis blip doesn't take down
  the cold-start fallback path along with everything else.

## Security Notes

- Runs as non-root (`appuser`, uid 10001), no shell in the final `CMD`
  path.
- Trivy scan runs in CI against this image before any promotion gate
  (`cicd/deploy-model.yml`); CRITICAL/HIGH findings block the pipeline.
- No secrets baked into the image; Redis credentials and API gateway
  shared secrets are injected via Kubernetes secrets at deploy time.
