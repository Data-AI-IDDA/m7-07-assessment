# Architecture Justification

## Pattern Choice: Async-First with Synchronous Fast Path

### Why not fully synchronous?

At peak load (100 studies/minute, ~1.67 studies/second) with studies up to 80 MB each, a purely synchronous design would require the client connection to stay open for up to 4 seconds while DICOM decompression and GPU inference complete. Under network variability this is fragile. We therefore provide:

- **Sync endpoint** (`POST /studies/sync`) for integrations that need an immediate score and can tolerate a 4-second blocking call (e.g., direct RIS integrations on a stable internal network).
- **Async endpoint** (`POST /studies/async`) for clients that cannot hold a long connection; they receive a `202 Accepted` with a job ID and a webhook callback when the score is ready.
- **Batch endpoint** (`POST /studies/batch`) for overnight worklist processing where latency is not a constraint.

### Why not fully async?

Clinical urgency requires that a CRITICAL score (>= 0.85) reaches the radiologist within 60 seconds. A fully async design with polling would add unnecessary latency on the alert path. The sync fast path is kept for this reason.

---

## Why ONNX Runtime over TensorFlow Serving or TorchServe?

| Factor | ONNX Runtime | TF Serving | TorchServe |
|--------|-------------|------------|------------|
| Framework lock-in | None | TF only | PyTorch only |
| GPU utilisation | Good (CUDA EP) | Good | Good |
| Container size | Small | Large | Medium |
| Regulated audit trail | Custom (we own the code) | Opaque | Opaque |
| DICOM pre-processing | Handled separately | Handled separately | Handled separately |

ONNX Runtime was chosen because it decouples the training framework from the serving runtime, making future model changes (e.g., switching from EfficientNet to a ViT) a registry update rather than a container rebuild.

---

## Why Mount the Model Rather Than Bake It In?

See [ADR-0002](adr/0002-model-mount.md) for full reasoning. Short answer: the model (~800 MB) changes on a different cadence than the serving code. Baking it into the image would mean rebuilding and pushing an 800 MB+ image on every model update. Mounting from a versioned S3 path (specified by the registry) means image builds are fast and model updates do not require a container rebuild.

---

## Trade-offs Accepted

| Decision | Upside | Downside accepted |
|----------|--------|-------------------|
| GPU nodes always-on (min 2) | No cold-start latency breach | Higher baseline cost (~$800/month vs spot) |
| Immutable audit log (S3 Object Lock) | Regulatory compliance | Cannot correct a malformed record; must append a correction record |
| Single region (eu-west-1) | Data residency compliance | No multi-region failover; DR is restore-from-backup |
| Clinical sign-off gate | Regulatory safety | Slower model promotion (days, not hours) |
| Sync + async + batch endpoints | Covers all client patterns | More surface area to maintain and test |