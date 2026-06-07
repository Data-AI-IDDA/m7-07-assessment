# Containerization & Image Packing Strategy

## Image Architecture Blueprint: Baked-In vs Runtime Mounting
Per the core design decision made in **ADR 0001**, the model artifact (`model.onnx`, ~250 MB) is explicitly **baked directly into the container image** at compilation time. 

### Justification Matrix
* **Scale-Out Performance:** Eliminating network downloads (`aws s3 cp`) during Kubernetes Pod horizontal scaling reduces container startup time from over 2 minutes down to ** under 4 seconds**.
* **Immutability Assurance:** The container image tag represents a complete, immutable unit of execution where code, dependencies, runtime engine, and model parameters are locked together permanently.

## Footprint Profile & Sizing Breakdown

| Layer Component | Estimated Size | Optimization Strategy |
| :--- | :--- | :--- |
| **Base OS Layer** | ~120 MB | `python:3.11-slim` debian-based minimal image |
| **Python Libraries** | ~110 MB | Stripped of deep learning frameworks; uses raw `onnxruntime-openmp` + `fastapi` |
| **Model Weights** | ~250 MB | Compressed via ONNX float16 quantization |
| **Application Layer** | ~2 MB | Lightweight Python files and routing configuration |
| **Total Target Size** | **~482 MB** | Optimized, easily cached by container registries |

## Security Hardening Profiles
1. **Least-Privilege Execution:** The image completely ditches root operations. The process runs under an explicitly defined user (`appuser`, UID 10001) with no login shell capability, mitigating system-level container breakout vulnerabilities.
2. **Multi-Stage Separation:** The final layer contains zero compilers, `build-essential` packages, header files, or debugging tools. This vastly reduces the available attack surface for remote code execution vectors.
3. **Immutability:** The file system permissions prevent the execution user from overwriting or injecting malicious scripts into the `/app/src` or `/app/models` directories.