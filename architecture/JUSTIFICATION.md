# Architecture Justification

## Pattern Choice: Two-Tower Retrieval + ANN Index with Online Feature Store

### Why Two-Tower Retrieval

The business constraint is 120 ms end-to-end at 800 RPS. A cross-encoder (re-ranking every user-item pair at request time) cannot meet this budget at catalog scale. The two-tower pattern pre-computes item embeddings offline and performs fast approximate nearest-neighbor search at serving time, reducing per-request compute to a single forward pass through the query tower plus an ANN lookup.

Alternatives considered:

| Pattern | Latency Profile | Why Rejected |
|---|---|---|
| Matrix factorization (batch only) | No online serving | Cannot respond to intra-session signals |
| Cross-encoder at request time | 500+ ms at catalog scale | Exceeds latency budget by 4× |
| LLM-based ranking | 1–5 s per request | Far outside budget; costly |
| Two-tower + ANN (chosen) | 40–60 ms inference | Fits within 80 ms internal budget |

### Why FAISS (baked into image) vs. Managed Vector DB

At ~1 M active SKUs, a FAISS IVF index fits in ~800 MB of RAM. Baking it into the container image eliminates a network hop and external dependency at query time. The trade-off is a larger image (~1.2 GB) and a full image rebuild on every catalog refresh. This is acceptable given a daily refresh cadence and a CI pipeline that can parallelize the build.

If the catalog exceeds 10 M SKUs, mounting from EFS or switching to a managed service (Pinecone, Weaviate) becomes the preferred path — captured in ADR 0001.

### Why CPU Inference (c6i.2xlarge) vs. GPU

The query tower is a shallow MLP (3 layers, 512-dim embeddings). GPU overhead (CUDA kernel launch latency, batch assembly wait time) would dominate at low batch sizes. CPU inference with ONNX Runtime achieves the latency target at a fraction of the cost. GPU instances would be necessary only if the model architecture grows to transformer-scale (> 100 M parameters) or if batch sizes exceed 64 consistently.

### Why Redis for the Online Feature Store

Redis satisfies three requirements simultaneously:
1. Sub-2 ms read latency at p99 (O(1) key lookup).
2. Native TTL for stale embedding expiry (25 h).
3. Atomic write during nightly refresh (MSET with pipeline).

Alternatives (DynamoDB, Cassandra) add 5–15 ms read latency and operational complexity that is not justified at this scale.

### Why A/B Routing at the Gateway Layer

Placing experiment assignment in the gateway (rather than in the inference service) gives the product team the ability to add, modify, and terminate experiments without redeploying inference pods. The `X-Experiment-ID` header propagates end-to-end, enabling per-variant metric attribution in Prometheus and Grafana.

## Trade-Offs Accepted

1. **Stale embeddings during the day** — User behavior between the nightly refresh and request time is not reflected. The business accepted this in exchange for simplicity. If personalization quality degrades, the remediation path is a streaming feature pipeline.
2. **Image rebuild on catalog change** — Rebuilding a 1.2 GB image on every FAISS refresh adds ~8 min to CI. Acceptable today; revisit if rebuild frequency increases.
3. **No cross-session personalization for cold-start** — Cold-start users get popularity-based recommendations. The product team accepted this as the baseline experience until a session-signal model is built.
