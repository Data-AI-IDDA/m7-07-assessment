# Capacity Plan

## Overview

This document defines the capacity planning strategy for the Recommendation Service designed to handle production-level traffic with strict latency requirements.

---

## System Requirements

| Metric              | Value        |
| ------------------- | ------------ |
| Peak Traffic        | 800 RPS      |
| Latency Target      | p95 < 120 ms |
| Availability Target | 99.9%        |

---

## Replica Calculation

A single Recommendation API replica can handle approximately:

```text
200 RPS per replica
```

### Minimum Required Replicas

```text
800 / 200 = 4 replicas
```

---

## Safety Factor

To handle:

* traffic spikes
* rolling deployments
* node failures

A 2x safety factor is applied:

```text
4 × 2 = 8 replicas
```

---

## Production Configuration

| Component          | Replicas |
| ------------------ | -------- |
| Recommendation API | 8        |
| Model Server       | 8        |

---

## Resource Allocation

### Recommendation API

| Resource       | Value  |
| -------------- | ------ |
| CPU Request    | 500m   |
| CPU Limit      | 1 vCPU |
| Memory Request | 1 GiB  |
| Memory Limit   | 2 GiB  |

---

### Model Server

| Resource       | Value  |
| -------------- | ------ |
| CPU Request    | 1 vCPU |
| CPU Limit      | 2 vCPU |
| Memory Request | 2 GiB  |
| Memory Limit   | 4 GiB  |

---

## Autoscaling Strategy

| Setting                  | Value |
| ------------------------ | ----- |
| Min Replicas             | 4     |
| Max Replicas             | 12    |
| CPU Scale Threshold      | 70%   |
| CPU Scale Down Threshold | 40%   |

---

## Summary

The system is designed to sustain:

* 800 RPS peak load
* High availability under node failures
* Controlled latency under 120 ms p95
