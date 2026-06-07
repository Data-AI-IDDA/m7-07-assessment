# =====================================================================
# STAGE 1: Builder Engine
# =====================================================================
FROM python:3.11-slim AS builder

WORKDIR /app

# Install system utilities required for compilation if any wheels need building
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    curl \
    && rm -rf /var/lib/apt/lists/*

# Prevent Python from writing .pyc files and enable unbuffered logging
ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

# Copy python dependencies and build a local wheels directory
COPY requirements.txt .
RUN pip install --no-cache-dir --user -r requirements.txt

# =====================================================================
# STAGE 2: Production Safe Runtime
# =====================================================================
FROM python:3.11-slim AS runner

WORKDIR /app

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1
ENV PATH=/root/.local/bin:$PATH
ENV PORT=8080

# Create a non-privileged system application user for security hardening
RUN groupadd -g 10001 appgroup && \
    useradd -u 10001 -g appgroup -s /bin/false appuser

# Copy installed Python packages from the builder stage
COPY --from=builder /root/.local /root/.local

# Copy application source code with explicit non-root ownership
COPY --chown=appuser:appgroup src/ /app/src/

# Bake the model artifact directly into the image (As agreed in ADR 0001)
# Create the target directory and pull the specific version tracked by the registry
RUN mkdir -p /app/models && chown appuser:appgroup /app/models
COPY --chown=appuser:appgroup artifacts/model.onnx /app/models/model.onnx

# Switch application context to the non-root user
USER appuser

# Expose network port
EXPOSE 8080

# Health check to ensure the worker pool is live and operational
HEALTHCHECK --interval=10s --timeout=3s --start-period=5s --retries=3 \
    CMD curl -f http://localhost:8080/health || exit 1

# Launch production ASGI application using Uvicorn
ENTRYPOINT ["uvicorn", "src.main:app", "--host", "0.0.0.0", "--port", "8080", "--workers", "4", "--log-level", "warning"]