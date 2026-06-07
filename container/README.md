# Container Strategy

## Containerization Approach

The recommendation service is packaged as a Docker container and deployed on Kubernetes.

The container image includes:

* FastAPI application code
* Python runtime
* Approved recommendation model
* Required dependencies

A multi-stage Docker build is used to reduce image size and improve security.

---

## Model Packaging Strategy

### Decision

The recommendation model is packaged directly inside the Docker image (Baked Model approach).

### Rationale

This approach was selected because it provides:

* Reproducible deployments
* Faster startup times
* Simpler rollback procedures
* Reduced runtime dependencies

Every production deployment is represented by a single immutable artifact containing both application code and model version.

---

## Alternatives Considered

### Mounted Model

The model would be downloaded from external storage (MLflow or S3) during container startup.

Advantages:

* Smaller image size
* Easier model replacement

Disadvantages:

* Longer startup time
* Dependency on external services
* More complex deployment workflow

Given the latency and reliability requirements of the system, the mounted approach was not selected.

---

## Security Considerations

The container follows security best practices:

* Multi-stage build process
* Minimal Python slim base image
* Non-root execution user
* Immutable container image

---

## Estimated Image Size

| Component            | Estimated Size |
| -------------------- | -------------- |
| Python Runtime       | ~80 MB         |
| Dependencies         | ~60 MB         |
| Recommendation Model | ~30 MB         |
| Application Code     | ~10 MB         |
| Total                | ~180 MB        |

The target production image size is below 200 MB.
