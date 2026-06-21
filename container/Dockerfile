# ============================================================
# Stage 1: Builder
# Install Python dependencies into a virtual environment.
# Nothing from this stage ends up in the final image except /venv.
# ============================================================
FROM python:3.11-slim AS builder

WORKDIR /build

# Install build tools (not carried into final image)
RUN apt-get update && apt-get install -y --no-install-recommends \
    gcc \
    && rm -rf /var/lib/apt/lists/*

# Copy only the requirements file first (layer caching)
COPY requirements.txt .

# Install into an isolated venv so we can copy it cleanly
RUN python -m venv /venv && \
    /venv/bin/pip install --upgrade pip && \
    /venv/bin/pip install --no-cache-dir -r requirements.txt

# ============================================================
# Stage 2: Final image
# Slim runtime — no build tools, no pip cache, no gcc.
# ============================================================
FROM python:3.11-slim AS runtime

# Security: run as non-root user
RUN groupadd --gid 1001 appgroup && \
    useradd --uid 1001 --gid appgroup --no-create-home appuser

WORKDIR /app

# Runtime system dependencies only (DICOM + ONNX GPU support)
RUN apt-get update && apt-get install -y --no-install-recommends \
    libgomp1 \
    libglib2.0-0 \
    && rm -rf /var/lib/apt/lists/*

# Copy venv from builder (no pip, no gcc)
COPY --from=builder /venv /venv

# Copy application source
COPY --chown=appuser:appgroup src/ ./src/

# Model weights are NOT baked in.
# At pod startup, the init container downloads the correct model version
# from S3 (URI read from MODEL_ARTIFACT_URI env var) into /app/model/.
# See architecture/adr/0002-model-mount.md for rationale.
RUN mkdir -p /app/model && chown appuser:appgroup /app/model

# Activate venv for all subsequent commands
ENV PATH="/venv/bin:$PATH"

# Runtime environment variables (values injected by Kubernetes)
ENV MODEL_ARTIFACT_URI=""
ENV MODEL_VERSION=""
ENV AUDIT_BUCKET=""
ENV POSTGRES_DSN=""
ENV ENVIRONMENT="production"

# Expose inference port
EXPOSE 8080

# Drop to non-root
USER appuser

# Health check (Kubernetes liveness probe also uses this)
HEALTHCHECK --interval=30s --timeout=5s --start-period=60s --retries=3 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8080/healthz')"

# Start the inference server
CMD ["/venv/bin/uvicorn", "src.main:app", "--host", "0.0.0.0", "--port", "8080", "--workers", "1"]