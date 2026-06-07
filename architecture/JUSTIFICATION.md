# Architectural Justification & Architectural Trade-offs

## Selected Architectural Pattern
We selected the **Synchronous Inference Pattern backed by a Low-Latency Remote Feature Store (Redis Cluster Cache)**. 

Because every home-screen load requires immediate, deterministic item rendering, asynchronous patterns (like event queues or background polling) would violate the user experience requirements. Recommendations must be fresh and delivered inside the web request lifecycle.

### Why This Fits Our Constraints
* **Throughput (800 RPS):** Horizontal scaling of light, statless Python workers running an optimized inference runtime (ONNX) scales predictably.
* **Latency ($p_{95} \le 120\text{ ms}$):** Network roundtrips are tightly bounded. The API gateway consumes ~10 ms, the feature retrieval takes $\le 15\text{ ms}$, leaving $\ge 95\text{ ms}$ for the optimized local model forward pass.
* **Continuous A/B Testing:** The stateless worker nodes can receive explicit traffic weights via the API Gateway or easily host two small models simultaneously within the same image footprint.

## Alternative Patterns Considered & Rejected

### 1. Completely Offline Batch Prediction (Pre-computed Recs)
* **Why Considered:** Zero real-time inference latency; reads directly from a database.
* **Why Rejected:** Scale and cost explosion. Pre-computing and saving hundreds of recommendations daily for millions of active B2C users creates massive storage overhead. Furthermore, it completely fails to react dynamically to intra-day browsing signals or sudden real-time shifts in user behavior over their past 30 days.

### 2. Micro-batching Inference (Server-side Batching)
* **Why Considered:** Maximizes CPU/GPU efficiency by grouping incoming requests.
* **Why Rejected:** Introducing a batching queue delay (e.g., waiting 20–30 ms to accumulate requests) eats directly into our tight 120 ms latency budget. Given our model size (~250 MB) and CPU target optimization, single-request execution yields superior, deterministic tail latency.