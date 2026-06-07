FROM python:3.11-slim AS base

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1

RUN apt-get update && apt-get install -y --no-install-recommends \
    libgomp1 \
    && rm -rf /var/lib/apt/lists/*

FROM base AS builder

RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /build

COPY requirements.txt .
RUN pip install --prefix=/install -r requirements.txt

COPY src/ ./src/
COPY scripts/build_faiss_index.py .

ARG MODEL_ARTIFACT_URI
ARG FAISS_INDEX_URI

RUN python scripts/build_faiss_index.py \
    --model-uri "${MODEL_ARTIFACT_URI}" \
    --index-uri "${FAISS_INDEX_URI}" \
    --output /build/assets/index.faiss

FROM base AS final

RUN groupadd --gid 1001 appgroup && \
    useradd --uid 1001 --gid appgroup --no-create-home appuser

WORKDIR /app

COPY --from=builder /install /usr/local
COPY --from=builder /build/assets/index.faiss ./assets/index.faiss
COPY --from=builder /build/src ./src

ARG MODEL_VERSION
ARG GIT_SHA
ENV MODEL_VERSION=${MODEL_VERSION} \
    GIT_SHA=${GIT_SHA} \
    FAISS_INDEX_PATH=/app/assets/index.faiss \
    REDIS_URL=redis://redis-cluster:6379 \
    PORT=8080 \
    WORKERS=1

USER appuser

HEALTHCHECK --interval=10s --timeout=3s --start-period=60s --retries=3 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:${PORT}/healthz')"

EXPOSE 8080

CMD ["uvicorn", "src.main:app", "--host", "0.0.0.0", "--port", "8080", "--workers", "1"]
