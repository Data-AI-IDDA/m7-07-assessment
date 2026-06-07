# ADR-0002: CPU inference with offline-precomputed candidates

- **Status:** Accepted
- **Date:** 2026-06-07
- **Deciders:** ML Platform, Recsys modeling lead
- **Scenario:** X — Personalized in-app recommendations

## Context

We must serve ranking within a 120 ms p95 budget at 800 RPS peak, with mandatory cold-start handling. Two coupled choices: (a) where candidates come from, and (b) what hardware ranks them.

## Decision

1. **Candidates are generated offline** (batch retrieval / ANN index build) and written to a candidate store, with a popularity/segment fallback set for cold-start.
2. **Ranking runs on CPU** using a compact ranker over a bounded candidate set (a few hundred items per request).

## Alternatives considered

| Option | Latency | Cost | Complexity | Verdict |
|---|---|---|---|---|
| GPU + online ANN retrieval | retrieval adds 30–80 ms; GPU helps only large models | GPUs idle at this request shape | vector DB on hot path | Rejected |
| CPU + online ANN retrieval | retrieval still on hot path | medium | vector DB on hot path | Rejected (latency risk) |
| **CPU + offline candidates (chosen)** | ranking ~50 ms, fits budget | cheapest | two stores, batch refresh | **Accepted** |

## Consequences

### Positive
- **Fits the latency budget.** Bounded candidate sets make 50 ms CPU ranking realistic; the 25/20 ms feature/candidate fetches are simple key-value reads.
- **Cost-efficient & elastic.** CPU pods autoscale cleanly; no GPU scheduling, no GPU idle cost. Drives the ~$4.2k/mo estimate in the root README and `serving/capacity-plan.md`.
- **Cold-start is handled in the data plane** (fallback candidates), keeping the hot path uniform.

### Negative
- **Candidate freshness lag** equal to the batch cadence (hourly/daily). Mitigated by injecting new arrivals into the fallback set.
- **A modeling ceiling:** very large deep models that *need* GPUs are out of scope for this serving tier. Accepted; revisit if offline metrics justify a heavier ranker.

## Coherence notes
- The 50 ms inference / 25 ms feature / 20 ms candidate split is the same one used in `JUSTIFICATION.md` and `serving/capacity-plan.md`.
- CPU instance sizing and replica math live in `serving/capacity-plan.md`.
