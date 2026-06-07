# Stage 1: Build DICOM preprocessing dependencies
FROM python:3.11-slim AS builder

WORKDIR /build

RUN apt-get update && apt-get install -y --no-install-recommends \
    gcc \
    g++ \
    libgdcm-dev \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --no-cache-dir --prefix=/install -r requirements.txt


# Stage 2: Triton runtime with preprocessing sidecar
# Model weights are NOT baked in — loaded from S3 at startup (see container/README.md)
FROM nvcr.io/nvidia/tritonserver:24.04-py3

# Install AWS CLI for S3 model sync at startup
RUN apt-get update && apt-get install -y --no-install-recommends \
    awscli \
    curl \
    && rm -rf /var/lib/apt/lists/*

# Copy Python preprocessing libraries from builder
COPY --from=builder /install /usr/local

# Copy preprocessing handlers and startup scripts
WORKDIR /app
COPY src/preprocessing/ ./preprocessing/
COPY src/handlers/      ./handlers/
COPY scripts/entrypoint.sh .
COPY scripts/sync_model.sh .

RUN chmod +x entrypoint.sh sync_model.sh

# Triton model repository is populated at runtime from S3
# Layout after sync: /models/{model_name}/{version}/model.onnx + config.pbtxt
ENV MODEL_REPOSITORY=/models
ENV AWS_REGION=eu-west-1

# Triton HTTP and gRPC ports
EXPOSE 8000 8001 8002

# Non-root user for CIS compliance
RUN groupadd -r triton && useradd -r -g triton triton
RUN mkdir -p /models && chown -R triton:triton /models /app
USER triton

ENTRYPOINT ["/app/entrypoint.sh"]
