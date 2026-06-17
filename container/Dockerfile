# Stage 1 Builder
FROM python3.11-slim as builder
WORKDIR app
COPY requirements.txt .
RUN pip install --user --no-cache-dir -r requirements.txt

# Stage 2 Production
FROM python3.11-slim
# Create non-root user for securitycompliance
RUN useradd -m -s binbash appuser
USER appuser
WORKDIR app

# Copy dependencies
COPY --from=builder root.local homeappuser.local
ENV PATH=homeappuser.localbin$PATH

# Copy inference code
COPY src .

# Note Model is NOT baked in. Expected to be mounted at mntmodel
ENV MODEL_DIR=mntmodel

EXPOSE 8000
CMD [uvicorn, mainapp, --host, 0.0.0.0, --port, 8000, --workers, 4]