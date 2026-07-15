# Architecture Justification

## Pattern Chosen

**Monolithic in-process retrieval + ranking service, deployed as a
stateless container behind an API gateway, backed by an external Redis
feature/embedding store, with a separate async/batch path for non-latency-critical
work.**

## Why

The binding constraint is the 120ms p95 end-to-end latency budget at 800
RPS peak. Working backward from that budget (see `serving/capacity-plan.md`
for the full breakdown):

- Network + gateway: 10ms
- Feature fetch: 15ms
- Candidate retrieval (ANN): 20ms
- Ranking inference: 35ms
- Business rules / post-processing: 15ms
- Serialization + buffer: 15ms
- **Total: 110ms, 10ms headroom**

Every one of these stages is already close to its floor. A network hop
between "candidate generation service" and "ranking service" — a common
pattern when the two use very different compute profiles — would add
10-20ms of round-trip latency we don't have. That drove ADR 0002: keep
retrieval and ranking in one process, accept the coupling cost.

The model artifact (~200MB) is small enough to bake directly into the
container image rather than mount from an external store at startup. That
removes cold-start artifact-fetch latency from the deploy path and makes
each container image a fully self-contained, reproducible deployable unit
— important for the canary/rollback story in `cicd/` and
`runbooks/rollback.md`. That trade-off is ADR 0001.

Stateless horizontal scaling (HPA on CPU, min 6 / max 20 replicas) fits the
traffic shape: 800 RPS peak vs. ~250 RPS average is a ~3x swing that's
cheap to absorb with autoscaling rather than fixed capacity.

The async/batch path is split onto a separate SQS-backed worker fleet
rather than reusing the sync replica pool. Cold-start users needing deeper
candidate generation, and nightly batch precompute for push notifications,
have fundamentally different latency requirements (seconds to minutes, not
milliseconds) — mixing them into the sync pool would either blow the p95
budget under load or waste sync capacity provisioned for a latency SLO the
batch work doesn't need.

## Trade-offs Accepted

- **Coupling over latency**: retrieval and ranking can't be scaled,
  deployed, or owned independently. If the retrieval logic becomes far
  more expensive than ranking (e.g., a future multi-stage retrieval
  cascade), this will need revisiting.
- **Image size over runtime flexibility**: baking the model in means every
  model update requires a full image rebuild and redeploy, not just an
  artifact swap. At ~200MB and a build pipeline already gated by CI, this
  is acceptable; it would not be if models were multi-GB or updated
  hourly.
- **CPU-only inference over GPU**: at ~35ms per ranking call on a 4 vCPU
  instance (see capacity plan), GPU wasn't justified — the model is small
  (LightGBM ranker), and CPU horizontal scaling is cheaper to operate than
  a GPU fleet at this RPS.
- **Redis as both feature store and ANN index**: consolidating reduces
  operational surface area but means a Redis outage takes down retrieval,
  feature lookup, *and* the fallback popularity list simultaneously unless
  the popularity list is cached locally in each replica (which it is — see
  `container/README.md`).

## Alternatives Considered

- **Split candidate-generation and ranking microservices**: rejected on
  latency grounds above; would be revisited if ranking model complexity
  grows enough to need independent GPU scaling.
- **Feature store as a managed service (e.g., a dedicated feature-store
  product)** instead of Redis: rejected for this iteration to keep the
  operational surface small; Redis already covers the ANN + KV needs and
  the team has existing operational experience with it. Worth revisiting
  if feature complexity grows past simple windowed aggregates.
- **Synchronous-only API** (no batch/async): rejected because the product
  team explicitly needs nightly batch precompute for push notifications,
  which don't share the sync path's latency profile.
