# syntax=docker/dockerfile:1.7
# Multi-stage build for the recommendation ranking service.
# Decision: the model artifact is BAKED IN (see architecture/adr/0001-bake-model-into-image.md).
# This image will not be built for the assessment, but is meant to be reviewable.

############################
# Stage 1 — builder
############################
FROM python:3.12-slim AS builder

ENV PIP_NO_CACHE_DIR=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1 \
    PYTHONDONTWRITEBYTECODE=1

WORKDIR /build

# Build deps only; not carried into the final image.
RUN apt-get update && apt-get install -y --no-install-recommends \
        build-essential \
    && rm -rf /var/lib/apt/lists/*

# Install into an isolated prefix so we can copy just the site-packages forward.
COPY requirements.txt .
RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"
RUN pip install --require-hashes -r requirements.txt

############################
# Stage 2 — model fetch
############################
# Pulls the exact artifact for the model version being built. The build arg is
# supplied by CI from the registry; the resulting image is immutable.
FROM python:3.12-slim AS model

ARG MODEL_VERSION                  # e.g. v2.3.1  (== X-Model-Version, == registry model_version)
ARG MODEL_ARTIFACT_URI            # e.g. s3://recsys-models/recsys-ranker/v2.3.1/model.tar.zst
ARG MODEL_SHA256                  # integrity check; fail build on mismatch

RUN apt-get update && apt-get install -y --no-install-recommends \
        ca-certificates curl zstd \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /model
RUN curl -fsSL "${MODEL_ARTIFACT_URI}" -o model.tar.zst \
    && echo "${MODEL_SHA256}  model.tar.zst" | sha256sum -c - \
    && tar --use-compress-program=unzstd -xf model.tar.zst \
    && rm model.tar.zst
# /model now contains: ranker.bin, item_embeddings.bin, model_card.json

############################
# Stage 3 — runtime (slim, non-root)
############################
FROM python:3.12-slim AS runtime

ARG MODEL_VERSION
LABEL org.opencontainers.image.title="recsys-ranker" \
      org.opencontainers.image.version="${MODEL_VERSION}" \
      org.opencontainers.image.source="https://github.com/ORG/recsys-ranker"

ENV PATH="/opt/venv/bin:$PATH" \
    PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1 \
    MODEL_DIR=/model \
    MODEL_VERSION=${MODEL_VERSION}     # service reads this to stamp the X-Model-Version header

# Minimal runtime; no compilers, no shell tooling beyond what's needed.
RUN apt-get update && apt-get install -y --no-install-recommends \
        libgomp1 \
    && rm -rf /var/lib/apt/lists/* \
    && groupadd -r app && useradd -r -g app -u 10001 app

# Python deps from builder, model artifact from model stage.
COPY --from=builder /opt/venv /opt/venv
COPY --from=model   /model    /model

WORKDIR /app
COPY --chown=app:app app/ ./app/

USER app
EXPOSE 8080

# Readiness/liveness handled via HTTP probes against the API (see api/openapi.yaml).
HEALTHCHECK --interval=10s --timeout=2s --start-period=20s --retries=3 \
    CMD ["python", "-c", "import urllib.request,sys; sys.exit(0 if urllib.request.urlopen('http://localhost:8080/readyz').status==200 else 1)"]

# uvicorn workers tuned in capacity plan; concurrency also bounded by k8s CPU limits.
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8080", "--workers", "2"]
