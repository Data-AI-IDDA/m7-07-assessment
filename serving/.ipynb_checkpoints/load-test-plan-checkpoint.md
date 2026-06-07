# Load Testing and Verification Plan

To verify that our 14-node cluster successfully delivers recommendations under maximum production stress without breaching our SLOs, we run a pre-deployment soak test.

## Test Profiles & Phases

* **Phase 1: Warmup (Minutes 0–15):** Linear ramp from 0 RPS up to a baseline load of 400 RPS to warm container caches.
* **Phase 2: Step Stress (Minutes 15–30):** Increase load rapidly by 100 RPS every 5 minutes until reaching 800 RPS.
* **Phase 3: Sustained Soak (Minutes 30–90):** Maintain a steady-state maximum stress limit of 800 RPS for 1 full hour.
* **Phase 4: Cooldown (Minutes 90–105):** Graceful ramp down back to zero traffic.

## Success Gates (Pass / Fail Criteria)
A deployment candidate is **rejected** and blocked from production if it fails any of these thresholds during the Soak Phase:

* **Availability Gate:** Success rate must remain $\ge 99.5\%$ (fewer than 4 failed requests per 1,000 requests).
* **Latency Gate:** The calculated $p_{95}$ latency from the cluster ingress must remain $\le 100\text{ ms}$.
* **Hardware Threshold:** Container CPU utilization must not trigger throttling, and host memory utilization must not cross 85%.