# Load Test Plan — recsys-api

## Purpose

Validate the capacity plan's core assumption — **one c6i.xlarge replica
sustains ~60 RPS while holding p95 ≤ 120ms** — and confirm the HPA
configuration (min 6 / max 20, target 60% CPU) behaves correctly under the
800 RPS peak / 250 RPS average traffic shape described in
`capacity-plan.md`.

## Tool

**k6**, run from a dedicated load-generation cluster in the same region as
staging (to avoid cross-region network latency contaminating results).

## Test Data

- 50,000 synthetic user IDs pre-seeded into the staging Redis feature
  store, distributed: 70% "warm" users (≥3 events, real feature vectors),
  20% "cool" users (1-2 events), 10% "cold" users (0 events, exercises the
  popularity fallback path) — matches production cold-start rate observed
  in the current non-personalized recommendation baseline.
- Candidate item pool sized to match production (~50,000 SKUs).

## Scenarios

### Scenario 1: Single-replica baseline
- Fixed 1 replica, HPA disabled.
- Ramp 0 → 100 RPS over 5 minutes, hold 10 minutes.
- **Goal**: find the RPS at which p95 crosses 120ms. Expected breakpoint:
  ~60 RPS. This number feeds directly back into `capacity-plan.md`'s
  replica math — if actual results differ, the capacity plan must be
  updated to match, not the other way around.

### Scenario 2: Steady-state average load
- HPA enabled (min 6 / max 20).
- Constant 250 RPS for 30 minutes.
- **Goal**: confirm the system settles near 6 replicas at ~60% CPU target
  and holds p95 ≤ 120ms with no scaling thrash.

### Scenario 3: Peak burst
- HPA enabled.
- Ramp 250 → 800 RPS over 2 minutes (simulates a flash-sale push
  notification driving a burst of home-screen opens), hold 800 RPS for 15
  minutes, ramp back down over 5 minutes.
- **Goal**: confirm HPA scales to ~18-20 replicas within the burst ramp,
  p95 stays ≤ 120ms throughout (brief excursions during the first 30-60s
  of scale-up are tolerated but must recover), and no replica
  OOMs/crashes under load.

### Scenario 4: Redis degradation
- Steady 250 RPS.
- Inject 200ms of artificial latency on the Redis feature-fetch calls via
  a fault-injection proxy for a 5-minute window.
- **Goal**: confirm the service degrades gracefully — either shedding to
  the popularity fallback path or returning 503s with `Retry-After`,
  rather than cascading timeouts. This directly exercises the
  `ServiceUnavailable` response defined in `api/openapi.yaml`.

### Scenario 5: Batch job under concurrent sync load
- Steady 250 RPS sync traffic.
- Submit a 10,000-user batch job concurrently.
- **Goal**: confirm the separate batch worker fleet (per
  `architecture/architecture.md`) doesn't compete with sync replicas for
  Redis throughput to the point of degrading sync p95 — batch job should
  complete within its 4-hour `slos.yaml` completion budget without
  measurably affecting sync latency.

## Success Criteria

| Scenario | Pass condition |
|---|---|
| 1. Single-replica baseline | Breakpoint RPS within ±15% of the assumed 60 RPS/replica |
| 2. Steady-state average | p95 ≤ 120ms for ≥99% of the 30min window; replica count stable at 6-8 |
| 3. Peak burst | p95 ≤ 120ms for ≥95% of the 800 RPS hold period; scale-up completes within 90s of ramp start |
| 4. Redis degradation | Zero unhandled 5xx spikes; fallback or 503+Retry-After observed instead |
| 5. Batch + sync concurrency | Sync p95 degradation ≤ 5ms during batch run; batch completes < 4h |

## Reporting

Results feed back into `capacity-plan.md` (replica math), `slos.yaml`
(objective values), and `monitoring/alerts.yaml` (burn-rate thresholds) —
any material deviation from the assumed 60 RPS/replica figure requires
updating all three documents together to keep the system coherent.
