# Predictive Maintenance for Industrial Sensors

## Executive Summary
This repository contains the MLOps architecture and operational specifications for a predictive maintenance system (Scenario Y). The system ingests vibration and temperature telemetry from 50,000 industrial IoT sensors via MQTT. It applies an XGBoost model to predict failures within a 72-hour window. The architecture utilizes a dual-serving pattern: a high-throughput daily batch job for maintenance schedulers, and a near-real-time asynchronous queue consumer providing <5 minute alerting for a designated subset of critical sensors.

## Architecture Diagram
See [architecture.md](architecture/architecture.md) for the end-to-end system diagram.

## Key Numbers
| Metric | Value |
|--------|-------|
| Target RPS (Async) | 50 RPS (peak, critical sensors) |
| Target Throughput (Batch) | 72M predictions/day (~10k rec/sec) |
| p95 Latency Budget | < 5 mins (end-to-end), < 200 ms (inference) |
| Model Size | ~150 MB (XGBoost) |
| Hardware Choice | AWS c6i.xlarge (CPU optimized) |
| Estimated Monthly Cost | ~$850 (Compute + MLOps infra) |

## Navigation
- **Architecture**: [Justification](architecture/JUSTIFICATION.md) | [ADR 0001](architecture/adr/0001-serving-pattern.md) | [ADR 0002](architecture/adr/0002-async-vs-sync.md)
- **Lifecycle**: [Lifecycle Diagram](lifecycle/lifecycle.md) | [Model Registry Spec](lifecycle/model-registry.yaml)
- **Container**: [Dockerfile](container/Dockerfile) | [Image Plan](container/README.md)
- **API Contract**: [OpenAPI Spec](api/openapi.yaml) | [Examples](api/examples/request.json)
- **Serving & Capacity**: [Capacity Plan](serving/capacity-plan.md) | [SLOs](serving/slos.yaml) | [Load Test](serving/load-test-plan.md)
- **CI/CD & Monitoring**: [Deploy Workflow](cicd/.github/workflows/deploy-model.yml) | [Alerts](monitoring/alerts.yaml)
- **Operations**: [Rollback Runbook](runbooks/rollback.md)

## Open Questions
1. **MQTT Payload Schema:** Does the MQTT payload contain pre-aggregated features, or does the inference service need to maintain stateful windows (e.g., sliding window variance) for raw telemetry?
2. **Critical Sensor Definition:** Is the list of "critical" sensors static, or can customers update this list dynamically? If dynamic, we need an efficient way to route their MQTT messages to the async processing queue.
3. **Actionability:** Are there specific error types or root causes the schedulers need extracted from the model, or is a generic probability of failure sufficient?
