# Container Packaging Strategy

## Image Strategy: Baked Config, Mounted Models

To keep deployment pipelines fast, we use a hybrid image setup:

- **The Image:** Contains the Triton runtime environment, Python dependencies, custom feature-fetching logic scripts, and static fallback arrays for cold-start requests.
- **The Model File:** The 1.2 GB `.onnx` model file is **not** baked into the image. Instead, it is mounted at container startup from our shared cloud storage container paths. This avoids massive, multi-gigabyte container rollouts every time a model is retrained.

## Base Image & Size Estimates

- **Base Layer:** `nvcr.io/nvidia/tritonserver:24.04-py3` (Provides optimized GPU/CUDA runtime acceleration layers).
- **Final Expected Image Size:** ~4.2 GB (Base Triton layer + lightweight custom Python scripts).
- **Startup Initialization Time:** < 30 seconds to fetch and load the 1.2 GB ONNX file into GPU VRAM over the internal cloud network backbone.
