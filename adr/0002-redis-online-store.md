# ADR 0002 — Redis as Online Feature Store vs. DynamoDB

**Status:** Accepted  
**Date:** 2026-06-07  
**Deciders:** ML Platform Lead, Data Engineering Lead

---

## Context

The inference service must retrieve a pre-computed user embedding (512-dim float32, ~2 KB) for every incoming request. At 800 RPS peak, the feature store must sustain 800 reads/s with p99 latency under 2 ms to leave sufficient headroom within the 80 ms internal inference budget. Embeddings are written once per night by the Spark batch pipeline and expire after 25 hours.

## Decision

**Use Redis Cluster (3 primary / 3 replica, `cache.r7g.large` on ElastiCache) as the online feature store.**

Each user embedding is stored under the key `embed:{user_id}` with a 25-hour TTL. The nightly Spark job writes all embeddings atomically using pipelined `SET` commands.

## Consequences

### Positive
- Sub-millisecond p99 read latency (O(1) hash key lookup, data fits in memory).
- Native TTL eliminates a separate cleanup job.
- ElastiCache managed service; no custom replication logic.
- Redis Cluster provides horizontal read scaling; read replicas absorb the 800 RPS load.

### Negative
- All data must fit in memory. At 2 KB per embedding × 50 M users, the full dataset is ~100 GB — larger than the chosen cluster. Mitigation: only store embeddings for users active in the last 30 days (~5 M users = ~10 GB, well within the cluster's 48 GB total memory).
- Redis is not durable by default. A full cluster failure would serve cold-start recommendations until the next Spark refresh. Mitigation: ElastiCache automatic failover; RDB snapshot every hour.
- Cost is higher per GB than DynamoDB for large datasets.

## Alternatives Considered

### DynamoDB
- Serverless, no capacity planning.
- Single-digit millisecond read latency (p99 typically 5–8 ms).
- At 800 RPS × 8 ms average = only 6.4 ms of feature retrieval, which is within budget but leaves less headroom.
- **Rejected** in favour of Redis because the 2 ms Redis p99 vs. 8 ms DynamoDB p99 provides a meaningful buffer against latency tail spikes during ANN search.

### Cassandra (self-managed)
- Higher operational burden.
- p99 read latency 3–10 ms.
- No managed offering that matches ElastiCache ease of use on AWS.
- **Rejected** — operational complexity not justified.

## Review Trigger

Re-evaluate this decision when:
- Active user count exceeds 15 M (memory pressure), OR
- Redis cluster cost exceeds $2,000/month, OR
- Feature store p99 read latency exceeds 5 ms in production.
