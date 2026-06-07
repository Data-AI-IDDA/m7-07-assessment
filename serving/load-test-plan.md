# Load Testing Plan

This document establishes the benchmarking parameters and success thresholds required to validate the serving cluster under high-concurrency production spikes.

## 1. Test Objectives and Scenarios

### A. Baseline Traffic Test (Steady State)
* **Target Load:** 5,000 requests per second (RPS) distributed across the serving node instances.
* **Duration:** 60 minutes constant execution.
* **Goal:** Verify that the system handles the continuous baseline flow from the 50,000 sensors without memory degradation or connection pool exhaustion.

### B. Peak Spike Test (Stress Testing)
* **Target Load:** Sudden burst up to 15,000 requests per second (RPS).
* **Duration:** 10-minute intense burst window.
* **Goal:** Ensure the asynchronous message queue buffers traffic efficiently and the load balancer triggers rapid autoscaling without dropping critical alerts.

---

## 2. Success Criteria & SLO Performance Thresholds

| Metric Parameter | Maximum Acceptable Threshold |
| :--- | :--- |
| **p95 Latency (Real-time Endpoint)** | < 15 milliseconds |
| **p99 Latency (Real-time Endpoint)** | < 50 milliseconds |
| **Maximum HTTP Error Rate** | < 0.01% (Zero dropped alerts allowed) |
| **Target CPU Utilization (Steady State)** | < 55% average per node |
| **Target RAM Consumption (Steady State)**| < 65% utilization per active pod |

---

## 3. Tooling and Execution Script (Locust Configuration)
The performance validation suite uses Locust to simulate distributed IoT edge clients.

```python
import random
from locust import HttpUser, task, between

class SensorTelemetryTrafficSimulator(HttpUser):
    wait_time = between(1, 2)

    @task(5)
    def post_realtime_telemetry(self):
        payload = {
            "sensor_id": f"snr-baku-{random.randint(1, 50000)}",
            "vibration_hz": random.uniform(30.0, 90.0),
            "vibration_amplitude": random.uniform(0.5, 3.5),
            "temperature_celsius": random.uniform(40.0, 110.0)
        }
        headers = {"X-Model-Version": "v-1.0.0-scenario-y"}
        self.client.post("/predict", json=payload, headers=headers)

    @task(1)
    def check_infrastructure_health(self):
        self.client.get("/health")