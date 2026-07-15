# container/Dockerfile
# recsys-api — In-App Recommendation Service
# Multi-stage build. Model artifact is BAKED IN (see ADR 0001, architecture/adr/0001-*.md).
# This file is reviewable, not built, as part of this dossier.

# ---------- Stage 1: build dependencies ----------
FROM python:3.11-slim AS builder

WORKDIR /build

# System deps needed only to build wheels (not present in final image)
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential=12.9ubuntu3 \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --no-cache-dir --prefix=/install -r requirements.txt

# ---------- Stage 2: fetch & verify model artifact ----------
FROM python:3.11-slim AS model-fetch

WORKDIR /model

# Model artifact pulled from the promoted MLflow registry version at build
# time (build arg is set by the CI pipeline from lifecycle/model-registry.yaml's
# resolved production version — see cicd/deploy-model.yml).
ARG MODEL_VERSION
ARG MODEL_ARTIFACT_URI
ARG MODEL_SHA256

RUN pip install --no-cache-dir mlflow==2.14.1 boto3==1.34.144 && \
    python -c " \
import os, hashlib, mlflow; \
mlflow.artifacts.download_artifacts(artifact_uri=os.environ['MODEL_ARTIFACT_URI'], dst_path='/model'); \
" && \
    echo "${MODEL_SHA256}  /model/rec-ranker.onnx" | sha256sum -c -

# ---------- Stage 3: final runtime image ----------
FROM python:3.11-slim AS runtime

LABEL org.opencontainers.image.title="recsys-api" \
      org.opencontainers.image.description="In-app recommendation sync/async/batch service"

# Non-root user
RUN groupadd --gid 10001 appuser && \
    useradd --uid 10001 --gid appuser --shell /bin/false --no-create-home appuser

WORKDIR /app

COPY --from=builder /install /usr/local
COPY --from=model-fetch /model/rec-ranker.onnx /app/models/rec-ranker.onnx
COPY --from=model-fetch /model/embeddings.int8.bin /app/models/embeddings.int8.bin
COPY src/ /app/src/
COPY VERSION /app/VERSION

ARG MODEL_VERSION
ENV MODEL_VERSION=${MODEL_VERSION} \
    PYTHONUNBUFFERED=1 \
    PORT=8080

USER appuser
EXPOSE 8080

HEALTHCHECK --interval=10s --timeout=3s --start-period=15s --retries=3 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8080/v1/health', timeout=2)" || exit 1

ENTRYPOINT ["python", "-m", "src.server"]
