# ============================================================
# SensorGuard — CriticalSensor Scorer
# Multi-stage Dockerfile
#
# Model artifact is NOT baked in. It is mounted at runtime
# from MLflow Registry (S3). See architecture/adr/0002.
#
# Build: docker build -t sensorguard-rt-scorer:local .
# Run:   docker run -e MLFLOW_MODEL_URI=... -e MLFLOW_TRACKING_URI=... \
#               -p 8080:8080 sensorguard-rt-scorer:local
# ============================================================

# ── Stage 1: dependency builder ──────────────────────────────
FROM python:3.11-slim AS builder

WORKDIR /build

# Install build tools needed for some wheels (lightgbm, numpy)
RUN apt-get update && apt-get install -y --no-install-recommends \
        build-essential \
        libgomp1 \
    && rm -rf /var/lib/apt/lists/*

# Copy and install Python dependencies into a prefix directory
COPY requirements.txt .
RUN pip install --upgrade pip \
    && pip install --prefix=/install --no-cache-dir -r requirements.txt


# ── Stage 2: runtime image ───────────────────────────────────
FROM python:3.11-slim AS runtime

# Security: run as non-root
RUN groupadd --gid 1001 appgroup \
    && useradd --uid 1001 --gid appgroup --no-create-home appuser

WORKDIR /app

# libgomp1 is required at runtime by LightGBM
RUN apt-get update && apt-get install -y --no-install-recommends \
        libgomp1 \
        curl \
    && rm -rf /var/lib/apt/lists/*

# Copy installed packages from builder stage
COPY --from=builder /install /usr/local

# Copy application source
COPY --chown=appuser:appgroup src/ ./src/
COPY --chown=appuser:appgroup config/ ./config/

# Model mount point — populated at pod startup by init container
# or directly by the entrypoint download script
RUN mkdir -p /mnt/model && chown appuser:appgroup /mnt/model

# Entrypoint script: downloads model from MLflow then starts the server
COPY --chown=appuser:appgroup scripts/entrypoint.sh ./entrypoint.sh
RUN chmod +x entrypoint.sh

USER appuser

EXPOSE 8080

# Health check — used by EKS readiness probe
# Returns 200 only after model is loaded
HEALTHCHECK --interval=10s --timeout=5s --start-period=30s --retries=3 \
    CMD curl -f http://localhost:8080/health || exit 1

# Environment variables (overridden in EKS pod spec / Helm values)
ENV MLFLOW_TRACKING_URI=""
ENV MLFLOW_MODEL_URI=""
ENV MODEL_LOCAL_PATH="/mnt/model"
ENV CRITICAL_SENSOR_CONFIG="/app/config/critical_sensors.yaml"
ENV ALERT_THRESHOLD="0.75"
ENV LOG_LEVEL="INFO"
ENV PORT="8080"

ENTRYPOINT ["./entrypoint.sh"]
