# ADR 0001 — Bake FAISS Index into Container Image vs. Mount at Runtime

**Status:** Accepted  
**Date:** 2026-06-07  
**Deciders:** ML Platform Lead, Infrastructure Lead, Product ML Engineer

---

## Context

The recommendation service requires an ANN index to score candidates at query time. The index is derived from the item tower embeddings and must be updated whenever the model is retrained or the item catalog changes significantly. We must decide whether to bake the index file into the container image at build time or mount it from shared storage (EFS / S3) at pod startup.

The index for ~1 M SKUs with FAISS IVF256, flat quantization, 512-dim float32 embeddings is approximately 800 MB on disk.

## Decision

**Bake the FAISS index into the container image.**

The multi-stage Dockerfile builds the index during the `builder` stage and copies the resulting `.faiss` file into the final image. The image is tagged with the model version (`v{SEMVER}-{SHORT_SHA}`) so the image tag is the single source of truth for which model and index are deployed.

## Consequences

### Positive
- No runtime dependency on external storage; pod startup succeeds in a fully air-gapped environment.
- Image tag = model version = index version. Rolling back the deployment rolls back the index automatically.
- No cold-start penalty from downloading a large index file after pod scheduling.
- Simpler Kubernetes manifests — no PVC, no EFS CSI driver, no init container.

### Negative
- Image size is ~1.2 GB (base + model weights + FAISS index). ECR push/pull takes ~90 s on the CI runner; pod scheduling takes ~60 s on a warm node.
- Every catalog refresh triggers a full image rebuild and rolling deployment, even if model weights did not change.
- If the catalog grows beyond 10 M SKUs, the index will exceed 8 GB, making this approach impractical.

## Alternatives Considered

### Mount from EFS
- Image stays small (~200 MB).
- Requires EFS CSI driver in the cluster and a PVC per pod.
- Index download at pod startup adds 30–60 s to scaling latency.
- Index version is decoupled from image tag, creating a surface for version mismatch.
- **Rejected** at current catalog scale; revisit at > 5 M SKUs.

### Mount from S3 (s5cmd at startup)
- Faster download than EFS for large files (~15 s for 800 MB).
- Same version-mismatch risk as EFS option.
- Requires IAM role attachment and S3 VPC endpoint.
- **Rejected** for the same reasons as EFS.

## Review Trigger

Re-evaluate this decision when:
- Item catalog exceeds 5 M active SKUs, OR
- CI image build time exceeds 15 minutes, OR
- Pod cold-start latency (image pull + index load) exceeds 3 minutes.
