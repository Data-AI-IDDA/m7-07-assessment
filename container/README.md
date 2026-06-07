# Container Image Specification & Security Audit

This document outlines the operational configurations, layer dimensions, and container-level security controls designed for the Predictive Maintenance API service.

## 1. Multi-Stage Build & Layer Analysis
By splitting the container lifecycle into a temporary build stage and a clean execution stage, we separate compilation tools from production assets.

* **Base Layer OS:** `python:3.11-slim` (Debian-derived minimal distribution)
* **Build-Only Artifacts:** `build-essential`, `gcc` (pruned in Stage 1)
* **Estimated Final Image Footprint:** ~185 MB
  * Base Python OS Layer: ~120 MB
  * Installed Dependency Packages (FastAPI, Scikit-Learn, etc.): ~20 MB
  * Baked-In Champion Model Weights (`champion_model.pkl`): ~45 MB

## 2. Production Security Controls

### A. Principle of Least Privilege (Non-Root Execution)
The runtime layer creates a dedicated linux system user group and account:
* **Account Name:** `mluser`
* **UID/GID Configurations:** `10001:10001`
All files inside `/app` are explicitly assigned to this account via `--chown=mluser:mluser` layers. The container blocks root execution at startup, preventing host-level root escape vulnerabilities.

### B. Dynamic Orchestrator Health Verification
A built-in automated health check routine runs inside the runtime interface to notify cluster controllers if the process deadlocks:
* **Sampling Window:** 30 seconds
* **Process Interruption Threshold:** 5 seconds timeout across 3 failure retries.

### C. Version Header Enforcement
The application injects the static environment parameter `MODEL_VERSION_HEADER="X-Model-Version"`. This requires the internal Python API router to append the specific model registry artifact tag into the header of every outbound real-time prediction response.