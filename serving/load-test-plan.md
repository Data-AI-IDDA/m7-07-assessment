# Load Test Plan

## Objective

Validate that the Recommendation Service can sustain:

* 800 RPS peak load
* p95 latency < 120 ms
* 99.9% availability

---

## Tooling

* k6 (primary load testing tool)
* Locust (secondary validation tool)
* Prometheus (metrics collection)
* Grafana (visualization)

---

## Test Scenarios

### 1. Baseline Load Test

* Load: 200 RPS
* Duration: 10 minutes
* Goal: Validate baseline stability

---

### 2. Peak Load Test

* Load: 800 RPS
* Duration: 15 minutes
* Goal: Validate system under production load

---

### 3. Spike Test

* Load: 200 → 800 RPS sudden spike
* Duration: 5 minutes
* Goal: Test autoscaling behavior

---

### 4. Stress Test

* Load: 1000+ RPS
* Duration: until failure
* Goal: Identify breaking point

---

### 5. Endurance Test

* Load: 500 RPS
* Duration: 2 hours
* Goal: Detect memory leaks / degradation

---

## Success Criteria

| Metric            | Requirement  |
| ----------------- | ------------ |
| p95 Latency       | < 120 ms     |
| Error Rate        | < 1%         |
| Availability      | > 99.9%      |
| Auto Scaling Time | < 60 seconds |

---

## Observability During Tests

Monitored via:

* Prometheus metrics
* Grafana dashboards
* Kubernetes HPA logs

Key metrics:

* RPS per replica
* CPU utilization
* memory usage
* inference latency
* error rate

---

## Summary

The load test ensures that the system is production-ready and can handle real-world traffic patterns including spikes and sustained load.
