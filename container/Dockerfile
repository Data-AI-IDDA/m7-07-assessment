# Build Stage
FROM python:3.12-slim AS builder

WORKDIR /build

COPY requirements.txt .

RUN pip install --no-cache-dir --user -r requirements.txt

# Runtime Stage
FROM python:3.12-slim

WORKDIR /app

# Create non-root user
RUN useradd -m appuser

# Copy installed packages
COPY --from=builder /root/.local /home/appuser/.local

# Copy application code
COPY src/ ./src/

# Copy approved model
COPY models/recommendation_model.pkl ./models/

ENV PATH=/home/appuser/.local/bin:$PATH

USER appuser

EXPOSE 8000

CMD ["uvicorn", "src.main:app", "--host", "0.0.0.0", "--port", "8000"]