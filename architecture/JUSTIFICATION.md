# Architecture Justification & Trade-offs

Scenario X: ~800 RPS peak, p95 120 ms end-to-end, 30-day personalization signals, mandatory cold-start handling, continuous A/B testing.

## The core constraint drives everything: 120 ms p95 at 800 RPS

A 120 ms end-to-end budget is small. It rules out doing expensive work synchronously. Our budget allocation (see `serving/capacity-plan.md` for the authoritative table):

| Stage | Budget |
|---|---|
| Ingress + auth + routing | 15 ms |
| Feature fetch (user 30d signals) | 25 ms |
| Candidate fetch | 20 ms |
| Ranking inference | 50 ms |
| Serialization + response | 10 ms |
| **Total p95 target** | **120 ms** |

The 50 ms inference budget is only achievable if the model ranks a *bounded candidate set* (a few hundred items), not the full catalog. That forces the two-stage split.

## Pattern choice: two-stage retrieval→ranking, with retrieval pushed offline

**Chosen:** Offline candidate generation (batch retrieval / ANN index) writes a per-user candidate set to a candidate store. The online service only ranks.

**Alternatives considered:**

1. **Fully online (retrieve + rank per request).** Online ANN search over millions of items adds 30–80 ms and a vector-DB dependency on the hot path. Rejected: blows the latency budget and adds a hard runtime dependency.
2. **Fully precomputed recommendations (no online model).** Compute top-K per user in batch, serve as a lookup. Cheapest and fastest, but cannot react to *current-session* signals and makes A/B testing of ranking logic awkward. Rejected: the scenario emphasizes continuous experimentation and recency.
3. **Two-stage with offline retrieval + online ranking (chosen).** Best balance: recency via online features, experimentation via the online ranker, latency safety via bounded candidates.

## Cold-start

Cold-start is a *data* problem, not a model problem. The candidate store always contains a fallback set (global + segment popularity). A user with no history receives the fallback candidate set and is ranked by a popularity-aware ranker. No code branch in the hot path special-cases "new user" beyond "no personalized features → ranker uses defaults." This keeps the request path uniform and testable.

## A/B testing

Continuous A/B is a first-class requirement, so model version is a **runtime selection**, not a deploy. The assignment service maps each user to a variant; the service serves the corresponding model version and stamps every response with `X-Model-Version`. This is why the model-version header propagates into monitoring (`monitoring/alerts.yaml`) — we must detect when a variant serves an unexpected version.

> Note: multiple concurrently-serving versions are realized as multiple deployments (one image per version), routed by the gateway/assignment layer. Each image still bakes exactly one model (see ADR-0001), preserving immutability.

## Serving substrate: Kubernetes, stateless, CPU

- **Stateless pods** → trivial horizontal autoscaling to absorb the 300→800 RPS daily swing.
- **CPU inference** is sufficient for ranking a few hundred candidates with a gradient-boosted / compact neural ranker (ADR-0002). GPUs would be idle-expensive at this request shape and add scheduling complexity.
- **HPA on RPS + CPU**, 8 pods floor (N+2 over the 6 needed at peak) for AZ redundancy, 20 ceiling.

## Build-vs-buy

- **Feature store:** managed key-value (Redis/DynamoDB) — buy. Building a low-latency store is not where the value is.
- **Model registry:** lightweight YAML-spec'd registry over object storage + metadata DB (see `lifecycle/model-registry.yaml`). The CI/CD pipeline is the only writer of "production" status.
- **Ranker + candidate generation:** build — this is the product's differentiator.

## Trade-offs we are explicitly accepting

- **Candidate freshness lag.** Candidates are regenerated in batch (hourly/daily), so brand-new catalog items take up to one cycle to appear. Accepted; mitigated by injecting "new arrivals" into fallback candidates.
- **Two stores to operate** (feature + candidate). Accepted for the latency win.
- **Model size bloats the image** (ADR-0001). Accepted for immutability and rollback simplicity.
