# Image Plan: Medical Triage Assistant

## Image Strategy: Mount-at-Runtime
For this scenario, we have chosen a **mount-at-runtime** strategy for the model artifacts.

### Justification
1. **Agility:** The model size is ~450MB. Baking the model into the image would result in ~1.2GB images, slowing down CI/CD and autoscaling performance.
2. **Regulatory Compliance:** By pulling the model from a signed S3 bucket at startup using a `job_id` or `model_version`, we ensure that the runtime environment only uses approved, immutable artifacts tracked in the Model Registry.
3. **Decoupling:** We can update the model without rebuilding the application code container, allowing for faster response to clinical feedback.

## Base Image Selection
- **Build Stage:** `python:3.11-slim` with necessary build-essential packages for C-extensions.
- **Runtime Stage:** `python:3.11-slim` for a minimal attack surface and reduced image size.

## Security Controls
- **Non-Root Execution:** The application runs as a `triage-user` (UID 10001).
- **Read-Only Root FS:** The container is designed to run with a read-only root filesystem; only `/tmp` and the model mount point are writable (if necessary for caching).
- **Multi-Stage Build:** Prevents compiler tools and intermediate credentials from leaking into the production image.

## Size Estimate
- **Base Image:** ~120MB
- **Dependencies (PyTorch, NumPy, etc.):** ~600MB
- **Application Logic:** ~10MB
- **Total estimated image size:** **~730MB** (excluding model artifact).
