# ADR 0001: Model Packaging Strategy

**Date:** 2026-06-07
**Status:** Accepted

## Context
We need to deploy an XGBoost model (~150 MB) for predictive maintenance of industrial sensors. The service needs to start quickly to handle potential auto-scaling events when the MQTT queue backs up. We can either bake the model weights directly into the Docker image or mount them dynamically at runtime from an object store (e.g., S3) via an init container.

## Decision
We will **bake the model directly into the Docker image**.

## Rationale
1. **Predictability:** Baking the model ensures that the environment and model weights are inextricably linked and immutable. A specific image tag always corresponds to a specific model version.
2. **Startup Latency:** The container starts immediately without waiting to download 150 MB from S3, which prevents cascading failures during auto-scaling scale-out events.
3. **Size:** 150 MB is small enough that it won't bloat the image size beyond typical limits (total image size will likely be around ~400-500 MB).

## Consequences
- The CI pipeline will take slightly longer because building the Docker image requires downloading the model from the registry first.
- Every new model version requires a complete container build and deployment cycle.
