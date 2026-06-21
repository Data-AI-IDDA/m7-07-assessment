# System Architecture — Medical Imaging Triage Assistant

## Overview

The system follows an **async-first, audit-by-default** pattern. Every study goes through the same pipeline regardless of urgency. Critical studies additionally trigger a near-real-time alert path (target: < 60 seconds from score to radiologist notification).

---

## Full Architecture Diagram

```mermaid
graph TD
    subgraph Ingestion
        A[RIS / DICOM Worklist] -->|DICOM files + study UID| B[API Gateway\nnginx + TLS termination]
    end

    subgraph Triage API  eu-west-1
        B --> C[POST /studies/sync\np95 < 4 s]
        B --> D[POST /studies/batch\nasync job]
        B --> E[POST /studies/async\nwebhook callback]
        C --> F[DICOM Pre-processor\ncpu-pool  2 pods min]
        D --> F
        E --> F
        F -->|normalised tensor| G[Inference Worker\ngpu-pool  2 pods min]
    end

    subgraph Storage  eu-west-1
        G -->|urgency score + metadata| H[Audit Log\nimmutable S3 + object lock]
        G -->|model version + input hash| I[Prediction Store\nPostgres]
        J[Model Registry\nMLflow] --> G
    end

    subgraph Delivery
        G -->|score + study UID| K[Radiologist Dashboard]
        G -->|score >= CRITICAL threshold| L[Alert Service\nPagerDuty / email]
    end

    subgraph Ops
        M[CI/CD Pipeline\nGitHub Actions] --> J
        N[Prometheus + Grafana] --> C
        N --> G
        O[Drift Monitor] --> N
    end
```

---

## Component Responsibilities

### API Gateway
- TLS termination, auth token validation (OAuth 2.0 / mTLS for B2B clients)
- Rate limiting: 120 req/min per client (20 % headroom above peak)
- Routes to three endpoints: sync, batch, async

### DICOM Pre-processor (CPU pool)
- Decompresses and validates DICOM slices
- Normalises pixel data to float32 tensors
- Rejects studies that fail DICOM conformance; logs rejection to audit store
- Stateless; scales horizontally

### Inference Worker (GPU pool)
- Loads EfficientNet-B4 ONNX model from mounted volume (model not baked into image)
- Returns urgency score (0.0 – 1.0) + confidence interval
- Attaches `X-Model-Version` header to every response
- Writes prediction record to Postgres and audit log before returning score

### Audit Store (immutable S3)
- S3 Object Lock (COMPLIANCE mode, 7-year retention)
- Every record contains: study UID, input hash (SHA-256), model version, score, timestamp, requesting user ID
- Read-only after write; no delete permission granted to any service account

### Model Registry (MLflow)
- Stages: `staging` → `awaiting-clinical-sign-off` → `production` → `archived`
- Promotion from `awaiting-clinical-sign-off` to `production` requires explicit approval from named clinical reviewer
- Registry is the single source of truth for which model version the inference worker loads

### Alert Service
- Score >= 0.85 triggers CRITICAL alert (< 60 s to radiologist)
- Score 0.60–0.84 triggers URGENT flag (surfaced in dashboard, no page)

---

## Data Flow (single study, sync path)

```
1. Client POSTs multipart/form-data (DICOM slices + study UID)
2. API Gateway validates auth, checks rate limit, assigns request-id
3. Pre-processor decompresses slices, runs conformance check, builds tensor
4. Inference Worker runs forward pass (ONNX Runtime, GPU)
5. Score + metadata written to audit store and Postgres (transactional)
6. Response returned to client with X-Model-Version and X-Request-Id headers
7. If score >= 0.85: alert dispatched to radiologist on-call
Total budget: 4 000 ms p95
```

---

## Deployment Topology

| Node pool | Instance type | Count (steady) | Count (peak) | Purpose |
|-----------|--------------|----------------|--------------|---------|
| gpu-pool | g4dn.xlarge (T4) | 2 | 4 | Inference |
| cpu-pool | c5.large | 2 | 4 | Pre-processing |
| system | t3.medium | 2 | 2 | API gateway, registry, monitoring |

All nodes in `eu-west-1`. No cross-region data transfer.