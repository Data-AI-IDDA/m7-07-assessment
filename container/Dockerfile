# Stage 1: Build environment
FROM python:3.11-slim as builder

WORKDIR /app
COPY requirements.txt .

# Install build dependencies
RUN apt-get update && apt-get install -y --no-install-recommends gcc libgomp1 && \
    pip install --user --no-cache-dir -r requirements.txt && \
    apt-get purge -y gcc && \
    apt-get autoremove -y && \
    rm -rf /var/lib/apt/lists/*

# Stage 2: Runtime environment
FROM python:3.11-slim

# Install runtime OpenMP library for XGBoost
RUN apt-get update && apt-get install -y --no-install-recommends libgomp1 && \
    rm -rf /var/lib/apt/lists/*

# Create non-root user
RUN groupadd -r inference && useradd -r -g inference inference
WORKDIR /app

# Copy dependencies from builder
COPY --from=builder /root/.local /home/inference/.local
ENV PATH=/home/inference/.local/bin:$PATH

# Copy application code and model weights (Bake-in pattern)
COPY src/ /app/src/
COPY models/industrial-sensor-xgboost.json /app/models/industrial-sensor-xgboost.json

# Set ownership
RUN chown -R inference:inference /app

USER inference
ENV MODEL_PATH=/app/models/industrial-sensor-xgboost.json
ENV PORT=8080
EXPOSE 8080

CMD ["uvicorn", "src.main:app", "--host", "0.0.0.0", "--port", "8080"]
