# ADR 0001: Bake the Model Artifact Into the Container Image

## Status

Accepted

## Context

The `rec-ranker` model artifact (ranker + embedding table) is ~200MB. At
deploy time, we need this artifact available to every replica before it can
serve traffic. Two options:

1. **Bake**: copy the artifact into the image at build time (multi-stage
   Docker build), so the image is a complete, self-contained deployable
   unit.
2. **Mount**: ship a generic runtime image and fetch the artifact from an
   external store (S3, the model registry's artifact store) at container
   startup or via a sidecar/init-container.

## Decision

**Bake the model into the image.**

## Rationale

- **Latency budget has no slack for startup fetches.** New replicas spun
  up by the HPA during a traffic spike (peak 800 RPS vs. average 250 RPS,
  see `serving/capacity-plan.md`) must be ready to serve within the
  autoscaler's scale-up window. A 200MB S3 fetch adds tens of seconds to
  pod readiness, during which the replica can't take traffic — worsening
  exactly the burst behavior autoscaling exists to handle.
- **Reproducibility and rollback simplicity.** A baked image tag is a
  complete, immutable, deployable unit: `recsys-api:2.3.1-<gitsha>` is
  *the* thing that was tested, canaried, and promoted. Rollback
  (`runbooks/rollback.md`) is "redeploy the previous image tag" — no risk
  of a runtime mismatch between code version and model version fetched at
  startup.
- **Model size is small enough that this doesn't hurt.** At ~200MB, baking
  adds a proportionate but manageable amount to image size (final image
  ~470MB, see `container/README.md`). This decision would flip for a
  multi-GB model or one updated more than daily.
- **Cost**: slightly larger images (more registry storage, marginally
  slower pulls on cold nodes) is a fair trade for the latency and
  reproducibility wins above.

## Consequences

- Every model update requires a full CI/CD image build and redeploy, not
  a lightweight artifact swap. This is already how `cicd/deploy-model.yml`
  is structured, so it's not additional process — but it does mean model
  updates and code updates share a release train.
- Image registry storage and pull times grow with model size. If future
  model versions grow substantially (e.g., a move to a neural ranker with
  a much larger embedding table), this ADR should be revisited — the
  mount approach may become necessary, likely via an init-container that
  pre-warms a local volume before the main container reports ready.
