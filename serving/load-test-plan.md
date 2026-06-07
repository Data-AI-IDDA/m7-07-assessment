# Load Testing Plan

Before deploying models to production, we run automated synthetic traffic tests in our staging cluster to ensure system stability.

## Load Profile Phases

We use an open-source testing tool (like Locust or k6) to simulate actual user traffic shapes across three phases:

1. **Ramp-Up:** Steady increase from 0 to 400 RPS over 5 minutes.
2. **Sustained Peak Traffic:** Continuous stream of 800 RPS for 30 minutes to check for memory leaks or container degradation.
3. **Stress Testing Burst:** Sudden spike up to 1,200 RPS for 2 minutes to verify our cold-start fallback mechanics gracefully activate when components clear performance ceilings.

## Target Pass/Fail Criteria

- **Success Rate:** Total HTTP 200/202 responses must stay above **99.5%** throughout the peak traffic phase.
- **Latency:** The p95 response time must not exceed **50 ms** under the standard 800 RPS load.
- **Resource Safety:** Host CPU/GPU usage across our serving layer must remain below a healthy 85% threshold.
