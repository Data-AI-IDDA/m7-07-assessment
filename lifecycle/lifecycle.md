# Model Lifecycle — `rec-ranker`

## Diagram

```mermaid
flowchart LR
    A[Offline training<br/>out of scope for this dossier] --> B[Register candidate<br/>in MLflow, stage=staging]
    B --> C{Offline eval gate<br/>NDCG@10, calibration<br/>vs. current prod}
    C -- fail --> X[Rejected, logged]
    C -- pass --> D[Build & scan image<br/>bake model, Trivy scan]
    D --> E[Deploy to staging cluster<br/>smoke tests]
    E --> F{Shadow traffic eval<br/>24h, compare vs. prod<br/>on live traffic, no user impact}
    F -- fail --> X
    F -- pass --> G[Manual sign-off<br/>ML lead approves promotion]
    G --> H[Registry stage=production<br/>tag: rec-ranker-<semver>]
    H --> I[Canary deploy, 10% traffic<br/>30 min bake, auto-rollback<br/>on burn-rate alert]
    I -- healthy --> J[Full production rollout]
    I -- unhealthy --> K[Auto-rollback to previous<br/>production tag]
    J --> L[Continuous monitoring<br/>drift, latency, version mismatch]
    L --> M{Retrain trigger:<br/>PSI > 0.2 on key features,<br/>OR NDCG drop > 5%,<br/>OR 90 days elapsed}
    M -- triggered --> A
```

## Stages

1. **Offline training** (out of scope for this dossier) — produces a
   candidate model artifact (LightGBM ranker + embedding table) and an
   offline eval report.
2. **Registration** — candidate is registered in MLflow with
   `stage=staging`, tagged with training data snapshot ID, feature-view
   version, and training code commit SHA (see `model-registry.yaml` for
   the exact lineage schema).
3. **Offline eval gate (automated)** — candidate's NDCG@10 and calibration
   error are compared against the current production model on a held-out
   evaluation set. Must beat production or match within a defined
   tolerance to proceed. This gate is automated and blocks progression on
   failure — no human override.
4. **Build & scan** — CI builds the multi-stage image (model baked in per
   ADR 0001), tags it `recsys-api:<semver>-<gitsha7>`, runs a Trivy
   container scan. Critical/high vulnerabilities block the pipeline.
5. **Staging deploy & smoke test** — deployed to the staging cluster,
   automated smoke tests validate the API contract (schema conformance,
   `X-Model-Version` header present and correct).
6. **Shadow traffic eval** — staging receives a mirrored copy of live
   production traffic for 24 hours. Responses are logged but never served
   to users. Compares live-traffic NDCG proxy signal (click-through
   correlation) and latency distribution against production.
7. **Manual sign-off** — the ML lead reviews the offline eval report and
   shadow eval report and approves promotion in MLflow. This is a named,
   auditable approval step — not a rubber stamp automated gate.
8. **Promotion** — registry stage set to `production`; the corresponding
   image tag becomes the deploy target for the CI/CD pipeline
   (`cicd/deploy-model.yml`).
9. **Canary rollout** — 10% of production traffic for 30 minutes, with
   automated rollback if burn-rate alerts fire (see
   `monitoring/alerts.yaml` and `runbooks/rollback.md` — thresholds match
   exactly).
10. **Full rollout** — remaining traffic shifted if canary is healthy.
11. **Continuous monitoring** — drift detection (PSI on key input
    features), latency/availability SLO burn-rate, and model-version
    mismatch monitoring run continuously against the live model.
12. **Retrain trigger** — feeds back into step 1 when PSI exceeds 0.2 on
    any tracked feature, NDCG proxy drops more than 5% from the
    registered baseline, or 90 days have elapsed since the last
    production promotion (whichever comes first).

## Named Roles

| Role | Responsibility |
|---|---|
| ML Lead (rotating, currently on-call roster) | Approves offline eval + shadow eval before production promotion |
| On-call SRE | Executes rollback per `runbooks/rollback.md` if paged |
| Data Platform owner | Owns the Flink feature pipeline and Redis feature store SLA (10 min max staleness) |
