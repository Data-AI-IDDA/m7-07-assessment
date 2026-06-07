# ADR-0001: Bake the model artifact into the container image

- **Status:** Accepted
- **Date:** 2026-06-07
- **Deciders:** ML Platform, Serving on-call lead
- **Scenario:** X — Personalized in-app recommendations

## Context

The ranking service needs a model artifact (compact neural/GBDT ranker + compressed item-embedding table), ~**850 MB**, available at startup. Two delivery models are common:

- **Bake:** copy the artifact into the image at build time. Image becomes immutable and self-contained.
- **Mount:** ship a thin image, pull the artifact at pod startup from object storage / a model volume.

The scenario requires continuous A/B testing across model versions and fast, safe rollback.

## Decision

**Bake the model artifact into the image.** One image = exactly one model version. The image tag encodes the model version (`recsys-ranker-<modelVersion>-<gitSha>`, see `lifecycle/model-registry.yaml` and `cicd/`). Running multiple A/B variants means running multiple deployments, each from its own immutable image.

## Consequences

### Positive
- **Immutability & reproducibility.** What passed CI is byte-for-byte what runs. No "the bucket changed under us" class of incident.
- **Rollback = redeploy a previous tag.** No artifact-pull step that can fail mid-rollback. This is exactly what `runbooks/rollback.md` relies on.
- **No hot-path or cold-start dependency on object storage.** Pod startup needs no network artifact fetch, so autoscaling adds capacity fast under the 800 RPS peak.
- **Version provenance is unambiguous** — the tag *is* the version that the `X-Model-Version` header reports.

### Negative
- **Larger images (~1.4 GB final).** Slower builds and pushes; more registry storage. Mitigated by multi-stage builds, layer caching, and registry lifecycle/retention policies.
- **Every model update is a full image build + deploy.** Accepted: it aligns model releases with the CI/CD gates and image-tagging scheme rather than creating a second, ungated release path.
- **Rapid model iteration is bounded by build time** (~minutes), not seconds. Acceptable for a recommender; A/B variants are pre-built, not built on demand.

## Coherence notes
- `container/Dockerfile` and `container/README.md` both implement **bake**, with a size estimate matching the ~1.4 GB here.
- `serving/capacity-plan.md` assumes no startup artifact pull when computing scale-up time.
- The image tag scheme here is the one the registry expects and the CI/CD pipeline produces.
