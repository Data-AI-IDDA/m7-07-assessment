# ADR 0002: Using Redis as a Feature Store

## Status

Accepted

## Context

The model needs a user's 30-day browsing and shopping history to personalize results. Passing this whole history back and forth from the mobile app to the server inside the network request creates too much data overhead and slows things down.

## Decision

We will use a **Redis Cluster** as an in-memory feature cache directly in front of our inference service.

## Consequences

- **Pros:** Sub-millisecond data lookups for user profiles using basic key-value structures.
- **Pros:** Removes heavy data aggregation work from the direct, live user request path.
- **Cons:** Profiles might be slightly outdated (by a few minutes) since data is updated asynchronously in the background.
- **Cons:** Running a Redis Cluster entirely in memory is more expensive than standard database storage.
