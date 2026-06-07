# Stage 1: Build and dependency fetching environment
FROM ubuntu:22.04 AS builder

ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && apt-get install -y --no-install-recommends \
    curl \
    python3-pip \
    python3-dev \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /build

# Copy only requirements to leverage Docker cache
COPY requirements.txt .
RUN pip3 install --no-cache-dir --target=/build/dependencies -r requirements.txt

# Stage 2: Final minimal runtime image
FROM nvcr.io/nvidia/tritonserver:24.04-py3

WORKDIR /opt/tritonserver

# Copy installed dependencies from the builder stage
COPY --from=builder /build/dependencies /usr/local/lib/python3.10/dist-packages

# Copy custom local model logic and config templates
COPY ./config/model_repository /opt/tritonserver/model_repository
COPY ./src /opt/tritonserver/src

# Set security guardrails: Run container as non-root user
RUN useradd -m tritonuser && chown -R tritonuser:tritonuser /opt/tritonserver
USER tritonuser

EXPOSE 8000 8001 8002

ENV TRITON_SERVER_PORT=8000
ENV MODEL_VERSION_TRACK="v2.4.0"

ENTRYPOINT ["tritonserver"]
CMD ["--model-repository=/opt/tritonserver/model_repository", "--allow-grpc=true", "--allow-http=true"]