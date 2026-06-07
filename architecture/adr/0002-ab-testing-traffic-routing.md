# ADR 0002: Dynamic A/B Traffic Routing at API Gateway Layer

## Status
Approved

## Context
The retail product team runs continuous A/B tests to optimize recommending models. The systems must route a specific percentage of traffic (e.g., 90% control, 10% candidate) to different model versions. 

We need to choose where to split this traffic:
1. **Application-level routing**: The FastAPI service loads multiple models in memory, hashes the `user_id` in Python code, and routes requests internally.
2. **Gateway-level routing**: The API Gateway (Envoy) hashes the `user_id`, splits traffic, and routes the request to separate Kubernetes deployments, each running a specific model version.

## Decision
We will use **Gateway-level routing** using Envoy.

The API Gateway will hash the client's `user_id` (or fall back to a session cookie) to guarantee sticky sessions for A/B tests. Based on the target percentages, Envoy will route requests to distinct Kubernetes deployment groups representing the respective model versions. 

Envoy will inject a request header (`X-Model-Version-Target`) specifying the target version, and the serving pods will return the actual model version in the `X-Model-Version` response header, allowing the gateway to verify routing and detect version mismatches.

## Consequences
- **Memory Optimization**: Inference pods only load one model version (120 MB) into memory rather than multiple models, saving cluster resources and preventing CPU thrashing during concurrent requests.
- **Independence**: Product managers can modify routing splits directly in Envoy via virtual service definitions without restarting inference pods or redeploying code.
- **Infrastructure Overhead**: Requires maintaining separate Kubernetes deployments (e.g., `rec-service-v1-2`, `rec-service-v1-3`) or using a dynamic multi-tenant mounting system. Given our model size (~120MB), running distinct deployments is simpler and provides isolated CPU/memory quotas.
- **Drift Alerting**: If Envoy routes a request to a pod that does not contain the target model version, a mismatch occurs. The service logs this, and a Prometheus alert monitors the difference between `X-Model-Version-Target` and `X-Model-Version`.
