# Architecture Patterns & Trade-offs Justification

This document details the critical design decisions made for the Personalized In-App Recommendation system (Scenario X) and evaluates their trade-offs.

---

## 1. Inference Pattern: Online Inference vs. Batch Pre-computation

We selected **Online (Real-time) Inference** over batch pre-computation of recommendations.

| Architecture Option | Pros | Cons |
| :--- | :--- | :--- |
| **Batch Inference** (Pre-compute daily) | - Sub-10ms response (simple database read)<br>- Cheap compute (predict off-peak using spot instances)<br>- Zero operational risk during peak traffic | - Stale recommendations (cannot react to items viewed 5 minutes ago)<br>- High storage costs (pre-computing top 100 items for 20M active users = 2B rows)<br>- Poor cold-start handling for new/returning users |
| **Online Inference** (Real-time scoring) | - **Highly dynamic** (uses user's real-time 30-day browsing updates)<br>- Fresh recommendation catalog based on active inventory<br>- Scales with actual traffic | - **High latency requirements** (must score candidates in <120 ms)<br>- Requires low-latency feature lookup infrastructure (Redis)<br>- Complex failure modes (fallback needed) |

### Justification:
For a B2C retail application, user conversion rates degrade heavily if recommendations are stale. Real-time recommendation updates based on browsing behavior within the active session yield a higher CTR (Click-Through Rate). The latency risk of online inference is mitigated by using a low-latency feature store (Redis) and caching candidates.

---

## 2. Feature Store Pattern: Redis Online Feature Store

We selected a dedicated **Redis Cluster** as our Online Feature Store to aggregate browsing/purchase features.

### Rationale:
- **Sub-millisecond Latency**: Redis reads average 1-3 ms, leaving more than 80 ms of the 120 ms budget for inference.
- **Write-Through Ingestion**: The streaming pipeline (Flink) continuously calculates rolling aggregates (e.g., categories browsed, purchase counts) and writes them to Redis using a key structure of `user:features:<user_id>`.
- **TTL Support**: By setting a 30-day TTL on user keys, we automatically clean up stale features without running manual pruning scripts.

---

## 3. Deployment Pattern: Model Mounting vs. Container Baking

We chose to **mount model weights dynamically** from an Object Store (S3) at container startup rather than baking them into the Docker image.

- **Baking Pros & Cons**: Baking weights directly into the container is excellent for reproducibility, but since the product team updates the recommendation model daily based on new user activity, rebuilding and scanning a 120MB+ image daily slows down the CI/CD pipeline and bloats the registry.
- **Mounting Pros & Cons**: Mounting weights from S3 at container startup using an init container keeps the runner image slim (~250MB without model weights). On-call engineers can roll back a model by updating a registry pointer or configuration variable in seconds, rather than waiting 15 minutes for a full image rollout.

---

## 4. A/B Testing: Gateway-Level Traffic Splitting

To facilitate continuous A/B testing by the product team, traffic splitting is implemented at the **API Gateway (Envoy)** level rather than inside the application code.

### Rationale:
- **Decoupled Logic**: The recommendation application code is stateless and model-agnostic. It simply loads the weights corresponding to the model version specified via the `X-Model-Version` header or fallback configuration.
- **Dynamic Controls**: Product managers can adjust traffic weights (e.g., 90/10 split) in Envoy dynamically without requiring a deployment or code change.
- **Granular Control**: Gateway routing parses user ID hashes or cookie values, ensuring session stickiness (users always see the same model version during their session).
