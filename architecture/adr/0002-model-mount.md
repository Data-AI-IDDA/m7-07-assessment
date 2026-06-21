# ADR-0002 — Mount Model Weights from S3 Rather Than Bake Into Container Image

**Status:** Accepted  
**Date:** 2026-06-07  
**Deciders:** Platform Lead, MLOps Engineer  

---

## Context

The EfficientNet-B4 ONNX model is approximately 800 MB. The serving container image (Python runtime + ONNX Runtime + DICOM libraries) is approximately 1.2 GB before the model is added.

Two strategies exist:
1. **Bake** — copy the model weights into the Docker image at build time. Image size: ~2 GB.
2. **Mount** — store model weights in S3, versioned and tagged by the model registry. Container downloads the correct version at pod startup.

Model weights are updated on a different cadence than serving code. In the past quarter, the serving code changed 3 times; the model was updated 7 times.

---

## Decision

Mount the model from S3 at pod startup. The model registry (`lifecycle/model-registry.yaml`) stores the S3 URI for each model version. The inference worker reads the registry at startup to determine which URI to download.

The S3 path scheme is: `s3://mlops-models-eu-west-1/triage-v{major}.{minor}.{patch}/model.onnx`

The CI/CD pipeline tags container images with the serving code version only (e.g., `serving:1.4.2`). Model version is tracked separately in the registry.

---

## Consequences

**Positive:**
- Container image stays at ~1.2 GB; CI/CD push times remain fast.
- Model updates (the frequent event) do not require a container rebuild or re-push.
- The registry remains the single source of truth for model version; no version embedded in image layers.
- Rollback to a previous model version is a registry pointer update, not a container rollback.

**Negative:**
- Pod startup time increases by ~15–30 seconds (S3 download). This is acceptable because minimum replica count is 2; a new pod starting does not affect live traffic.
- The pod requires an IAM role with `s3:GetObject` on the model bucket. This is an additional secret/permission to manage.
- If S3 is unavailable at startup, the pod will fail to start. Mitigated by keeping the previous model version cached on the node's local disk (init container writes to an emptyDir volume; subsequent pod restart reads from cache).

---

## Alternatives Rejected

| Alternative | Reason rejected |
|-------------|----------------|
| Bake model into image | ~2 GB image; every model update triggers full image rebuild and push (~8–12 min CI time) |
| NFS / EFS mount | Additional infrastructure; higher latency than S3 in the same region; more operational complexity |
| Model server sidecar | Adds network hop between sidecar and main container; complicates audit logging |