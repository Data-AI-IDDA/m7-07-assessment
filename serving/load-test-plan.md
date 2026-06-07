# Load Test Plan: Healthcare Triage

## Objective
Validate that the asynchronous processing pipeline can maintain a p95 end-to-end latency of < 4 seconds under a peak load of 100 studies/minute (1.67 RPS) with 80MB payloads.

## Test Environment
- **Infrastructure:** Pre-production cluster (isolated VPC).
- **Nodes:** 8x `g4dn.xlarge`.
- **Data:** Synthetic DICOM studies (randomized pixel data to prevent compression artifacts) in 10MB, 40MB, and 80MB sizes.

## Scenarios
### 1. Baseline (30 RPM)
- **Duration:** 30 minutes.
- **Goal:** Establish "happy path" latency and resource utilization.
- **Success Criteria:** p95 latency < 2.5s.

### 2. Peak Burst (100 RPM)
- **Duration:** 1 hour.
- **Pattern:** Ramp up from 30 to 100 RPM over 5 minutes; sustain for 50 minutes; ramp down.
- **Goal:** Verify that the 8-node cluster handles peak without queue buildup.
- **Success Criteria:** p95 latency < 4s; 0% 5xx errors.

### 3. Stress & Failure (150 RPM)
- **Duration:** 20 minutes.
- **Goal:** Identify the "breaking point" and verify graceful degradation (queue length growth vs. dropping requests).
- **Observation:** Monitor worker CPU/GPU saturation and SQS `ApproximateAgeOfOldestMessage`.

### 4. Cold Start / Registry Recovery
- **Goal:** Measure time for nodes to pull the 450MB model from the registry and begin processing.
- **Success Criteria:** Model download + load < 30 seconds.

## Tooling
- **Locust** (for request generation).
- **Custom DICOM Generator** (Python).
- **Grafana Dashboard** (p95 latency, GPU utilization, SQS depth).
