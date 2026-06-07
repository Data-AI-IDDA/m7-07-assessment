# Architectural Pattern Justification

We chose an **Online Inference with Feature Store** approach for Scenario X.

### Why this pattern?

We can't use pre-computed batch recommendations because we need to react quickly to what the user browsed over the last 30 days. On the other hand, we can't calculate features on the client's phone because it would slow down the app.

Our hybrid setup solves this using **Redis**:

1. **Fast Lookups:** When a user opens the home screen, the server asks Redis for that `user_id`'s recent history vector. This takes less than 2 ms.
2. **Safe Background Processing:** User actions (clicks, views) are sent out-of-band to Kafka. If the tracking pipeline goes down, the core recommendations engine keeps working.

### Key Trade-offs

- **Triton vs. FastAPI:** Standard Python apps (like FastAPI) hit performance walls because of the Python GIL when running math models at high concurrency. Triton handles multi-threading and dynamic request batching out of the box, letting us get the most out of our GPU.
- **Cold-Start Handling:** If a user is new and doesn't exist in Redis, the system completely bypasses the model and returns a cached list of trending products in under 5 ms. This keeps the home screen from breaking or lagging.
