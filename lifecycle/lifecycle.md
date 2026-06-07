# Model Lifecycle — Scenario X

End-to-end lifecycle from data to retirement, with explicit gates and named approver *roles*. The registry schema that backs each state is in `model-registry.yaml`.

## Diagram

```mermaid
flowchart TD
    A[Data: 30d browse + purchase events] --> B[Feature pipeline + validation]
    B --> C[Offline training]
    C --> D[Offline eval: nDCG@10, recall@50,<br/>cold-start coverage]
    D -->|gate G1: metrics ≥ baseline| E[Register: status=staging]
    D -->|fail| C

    E --> F[Candidate gen / ANN index build]
    F --> G[Build image: model baked in<br/>tag = recsys-ranker-vX.Y.Z-gitSha]
    G --> H[Deploy to staging]
    H --> I[Integration + shadow + load smoke]
    I -->|gate G2: SLOs hold in staging| J{Human approval<br/>G3}
    I -->|fail| C

    J -->|ML Lead + Serving on-call sign-off| K[Promote: status=production-canary]
    K --> L[Canary 5% via A/B assignment]
    L -->|gate G4: canary KPIs + SLOs OK 24h| M[status=production, 100%]
    L -->|regress| R[Rollback: redeploy prev tag]

    M --> N[Continuous A/B + monitoring]
    N -->|drift / KPI drop / version mismatch| R
    N -->|superseded by newer prod| O[status=archived]
    R --> O
```

## Stages & gates

| # | Stage | Gate | Criteria | Approver role |
|---|---|---|---|---|
| G1 | Offline eval → staging | Quality gate | nDCG@10 and recall@50 ≥ current production baseline; cold-start coverage ≥ 95% | Automated (CI) |
| G2 | Staging validation | SLO gate | p95 ≤ 120 ms, error rate < 0.5% under load smoke; schema/contract tests pass | Automated (CI) |
| G3 | Promote to production-canary | Human sign-off | G1+G2 green; experiment design reviewed | **ML Lead** + **Serving On-call Lead** (two-person) |
| G4 | Canary → full | Online gate | Canary business KPIs not worse than control; SLOs hold 24h at 5% | **ML Lead** (with auto-rollback safety net) |

## Lineage captured per version (see `model-registry.yaml`)
- Training dataset snapshot ID + date range
- Feature pipeline version
- Training code git SHA
- Offline metrics
- Built image digest + tag
- Approvers and timestamps for G3/G4
- Supersedes / superseded-by links

## Retirement
A version moves to `archived` when superseded by a `production` version or after rollback. Archived images are retained per registry retention policy (last N + all that were ever production) so rollback targets remain pullable.
