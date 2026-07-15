# ADR 0002: Single In-Process Service for Retrieval + Ranking

## Status

Accepted

## Context

Serving a recommendation requires two logically distinct steps: candidate
retrieval (ANN lookup against the item embedding index) and ranking
(scoring candidates with the `rec-ranker` model). These could be:

1. **One service**: both steps run in-process inside a single container,
   sharing a request lifecycle.
2. **Two services**: a candidate-generation service and a ranking service,
   communicating over the network, independently deployable and scalable.

## Decision

**One service.** Retrieval and ranking run in-process.

## Rationale

- **The latency budget doesn't have room for a network hop.** The p95
  budget is 120ms end-to-end (see `serving/capacity-plan.md`). The
  allocated latency for retrieval (20ms) plus ranking (35ms) already
  assumes in-process calls with no serialization/network round-trip
  between them. A second network hop (even intra-cluster) typically adds
  10-20ms of p95 latency once queuing and connection overhead are
  accounted for — that would consume most or all of our 10ms headroom by
  itself, before accounting for tail latency variance.
- **Both steps have similar compute profiles today.** Retrieval is a Redis
  ANN query (network-bound, not compute-heavy on our side); ranking is a
  CPU-bound ONNX inference call. Neither currently needs independent GPU
  scaling or a wildly different replica count, which is the usual
  justification for splitting services.
- **Operational simplicity.** One deployable unit, one set of SLOs, one
  rollback target, one image to scan and promote. This directly
  simplifies the CI/CD pipeline and the rollback runbook.

## Consequences

- Retrieval and ranking cannot be scaled, deployed, or owned
  independently. If retrieval logic grows significantly more expensive
  (e.g., a multi-stage retrieval cascade, or a move to a much larger
  candidate pool), this service will need to be split, and the latency
  budget renegotiated to accommodate the extra hop.
- On-call and ownership: a single team owns the whole request path, which
  is simpler today but could become a bottleneck if retrieval and ranking
  logic diverge in complexity or release cadence.
- This decision should be revisited if p95 latency measurements in
  production show consistent headroom beyond the current 10ms buffer,
  which would make a split more affordable.

## Alternatives Considered

Splitting into a dedicated candidate-generation service (owning the ANN
index and ranking service (owning the model) was considered, matching a
common two-tower retrieval architecture. Rejected for now on latency
grounds above; the ADR should be revisited if scenario/traffic
characteristics change materially.
