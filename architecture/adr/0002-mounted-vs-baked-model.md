# ADR 0002 — Mounted Model Artifact over Baked-In Model

| Field | Value |
|---|---|
| Status | Accepted |
| Date | 2026-06-07 |
| Deciders | ML Platform Lead, DevOps Lead |

---

## Context

The SensorGuard model artifact (LightGBM + feature pipeline, ~180 MB) must be delivered to
two runtime environments:

1. The **CriticalSensor Scorer** container (always-on EKS pod)
2. The **Spark batch job** (EMR, launched on demand)

The question is whether to bake the model into the container image at build time, or mount
it from an external store (S3 / MLflow artifact store) at startup.

---

## Decision

**Mount the model at container/job startup from MLflow Registry (S3 artifact store).**

The RT scorer downloads the model to a local path (`/mnt/model/`) on pod startup using the
`MLFLOW_MODEL_URI` environment variable. The batch Spark job fetches the same artifact at
DAG run start via `mlflow.artifacts.download_artifacts()`.

The image tag scheme (`sha-<git-sha>-<yyyymmdd>`) identifies the **serving code version**,
not the model version. Model version is tracked separately in the registry under a
`model_version` label (see `lifecycle/model-registry.yaml`).

---

## Consequences

### Positive

- **Decouple model updates from code deployments.** A new model can be promoted in the
  registry and picked up on the next pod restart without rebuilding or redeploying the image.
  This is critical for a weekly retrain cadence.
- **Image size stays small.** Without the 180 MB artifact, the runtime image is ~420 MB
  (base + dependencies). Baking it in would produce ~600 MB images, slowing CI push/pull by
  ~30%.
- **Single source of truth.** Both the RT scorer and the batch job pull from the same
  MLflow artifact URI, eliminating the risk of serving different model versions across paths.
- **Rollback is a registry operation.** To revert to a previous model, transition the
  registry alias `production` to the previous version — no image rebuild required.

### Negative

- **Startup latency increases by ~8 seconds** (S3 download of 180 MB at ~25 MB/s). EKS
  readiness probe must account for this. Pods are not exposed to traffic until the model
  is loaded and the `/health` endpoint returns 200.
- **S3 / MLflow availability is a hard startup dependency.** If MLflow Registry is
  unavailable when a pod restarts, the pod will fail its readiness probe and EKS will not
  route traffic to it. Mitigation: existing healthy pods continue serving; MLflow has its
  own RDS-backed HA setup.
- **Model artifact must be pre-staged.** CI/CD pipeline must ensure the model artifact
  is registered and aliased `production` before deploying the serving image. See
  `cicd/.github/workflows/deploy-model.yml` → `register-model` job.

---

## Alternatives Rejected

| Alternative | Primary rejection reason |
|---|---|
| Bake model into image | Couples model cadence to code deployment; larger images; two-step rollback |
| Shared NFS/EFS volume | Higher latency than S3; more complex EKS volume config; no versioning |
