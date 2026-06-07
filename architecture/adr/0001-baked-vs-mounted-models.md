# Architectural Decision Record (ADR) 0001: Baked-In Model Artifacts vs. Runtime Mounting

## Status
Approved

## Context
Our recommendation engine uses an optimized Two-Tower Neural Network (~250 MB). At a peak load of 800 RPS, our system must scale rapidly to absorb sudden traffic spikes. We need to decide how the model weights are made available to the inference service containers running inside our cluster.

* **Option A (Baked-in):** Build the model weights directly into the Docker image layer during the CI/CD pipeline phase.
* **Option B (Dynamic Mount):** Pull weights dynamically from an S3 bucket or model registry at container startup.

## Decision
We choose **Option A: Baked-In Model Artifacts**.

## Justification
1. **Ultra-Fast Autoscaling:** Containers have zero external dependencies at startup. They do not have to wait to pull a 250 MB file over the network from an object store, lowering cold-start container initialization time from minutes to seconds.
2. **Immutability and Traceability:** The Docker image SHA directly maps to a specific model version. There is zero risk of a "configuration drift" where a container restarts and accidentally pulls a modified or corrupted artifact from an object store.
3. **Simplified Local Debugging:** Engineers can pull down the exact image version locally and run it immediately without setting up AWS S3 credentials or volume mounts.

## Consequences
* **Image Size:** The production container image will grow by ~250 MB, resulting in a total image size of ~350–400 MB. This is completely acceptable and well within production registry limits.
* **CI/CD Build Times:** Every new model promotion requires a new Docker image build and push. We will mitigate this using Docker multi-stage builds and layer caching to ensure only the final layer containing the weights changes.