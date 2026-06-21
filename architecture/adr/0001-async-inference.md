# ADR-0001 — Provide Both Synchronous and Asynchronous Inference Endpoints

**Status:** Accepted  
**Date:** 2026-06-07  
**Deciders:** Platform Lead, Clinical Informatics, Radiology IT  

---

## Context

The triage assistant must serve two distinct caller profiles:

1. **RIS integrations** that block on a result and render the urgency score inline in the worklist within seconds.
2. **Batch upload clients** (e.g., overnight study import jobs) where latency is irrelevant but throughput and reliability matter.

A single endpoint design forces both profiles to share the same timeout and connection model, which is a bad fit for at least one of them.

Additionally, CRITICAL studies (urgency score >= 0.85) must reach the radiologist on-call in under 60 seconds. This is incompatible with a pure polling design.

---

## Decision

Expose three endpoints on the same service:

- `POST /v1/studies/sync` — blocks until score is ready, max 4 s p95.
- `POST /v1/studies/async` — returns `202 Accepted` + `job_id`; calls a client-supplied webhook when score is ready.
- `POST /v1/studies/batch` — accepts an array of study UIDs; processes sequentially; returns a batch result object.

All three paths write to the same audit store and use the same inference worker. The difference is only in how the client receives the result.

---

## Consequences

**Positive:**
- RIS integrations get a blocking call that fits their existing integration pattern.
- Large upload jobs do not hold HTTP connections open for minutes.
- CRITICAL alerts can fire immediately after the sync or async score is produced, without waiting for a poll interval.

**Negative:**
- Three endpoints increase the API surface area and require three sets of integration tests.
- The async webhook path requires clients to expose a reachable callback URL, which adds infrastructure burden on the caller side.
- We must handle webhook delivery failures (retry with exponential backoff, dead-letter queue).

---

## Alternatives Rejected

| Alternative | Reason rejected |
|-------------|----------------|
| Sync only | Holding connections open for 4 s at 100 studies/min is fragile under network variability |
| Async only | Adds poll latency to CRITICAL alert path; RIS vendors expect a synchronous response |
| Batch only | Cannot meet the 4 s p95 SLO for individual study triage |