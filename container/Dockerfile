FROM python:3.11-slim AS builder

WORKDIR /app

RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    gcc \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .

RUN pip install --no-cache-dir --user -r requirements.txt


FROM python:3.11-slim AS runner

WORKDIR /app

RUN groupadd -g 10001 mluser && \
    useradd -u 10001 -g mluser -m -s /bin/bash mluser

COPY --from=builder /root/.local /home/mluser/.local
COPY --from=builder /app /app

COPY --chown=mluser:mluser app/ /app/app/
COPY --chown=mluser:mluser models/v1.0.0-scenario-y.pkl /app/models/champion_model.pkl

ENV PATH=/home/mluser/.local/bin:$PATH \
    PYTHONUNBUFFERED=1 \
    MODEL_VERSION_HEADER="X-Model-Version"

USER mluser

EXPOSE 8000

HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
  CMD curl -f http://localhost:8000/health || exit 1

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000", "--workers", "2"]