\# Load Test Plan



\*\*Objective:\*\* Verify that the system can handle the peak load of 100 requests/minute (\~1.6 RPS) while keeping the p95 latency under 4.0 seconds for an 80 MB payload equivalent.



\*\*Tooling:\*\* `k6` by Grafana. It allows us to write load-testing scripts in JavaScript and natively outputs p95 latency metrics.



\*\*Test Execution:\*\*

1\. \*\*Mock the S3 Download:\*\* Because downloading an actual 80 MB file during a load test will saturate network bandwidth before it stresses the model, the inference service will be configured to load a dummy 80 MB tensor into memory to simulate the I/O and compute time, rather than pulling from actual cloud storage.

2\. \*\*Ramp-up Profile:\*\*

&#x20;  \* 0 to 1 minute: Ramp up to 0.5 RPS (average load).

&#x20;  \* 1 to 3 minutes: Hold at 0.5 RPS.

&#x20;  \* 3 to 4 minutes: Spike to 1.6 RPS (peak load).

&#x20;  \* 4 to 5 minutes: Hold at 1.6 RPS.

3\. \*\*Success Criteria:\*\* \* `http\_req\_duration` p(95) < 4000ms.

&#x20;  \* `http\_req\_failed` == 0.00%.



\*\*Command:\*\*

`k6 run --vus 10 --duration 5m load\_test.js`

