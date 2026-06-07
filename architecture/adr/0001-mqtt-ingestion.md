# Architectural Decision Record: 0001-mqtt-ingestion

## 1. Context and Problem Statement
The platform must ingest continuous, high-frequency time-series telemetry (vibration and temperature matrices) from **50,000 industrial sensors** spread across multiple factory floors. Relaying these telemetry streams over a traditional stateless HTTP REST framework introducing substantial transport overhead, risk of data loss during network instability, and massive connection concurrency issues at peak throughput.

## 2. Considered Options
* **Option A:** Standard HTTP/2 REST API Gateway.
* **Option B:** Persistent TCP Connection via a Managed MQTT Broker.

## 3. Decision Outcome
**Chosen Option: Option B (Managed MQTT Broker)** ### Positive Consequences
* **Extremely Low Overhead:** MQTT headers are as small as 2 bytes compared to HTTP headers which often exceed several kilobytes per request, saving massive network bandwidth.
* **Network Resilience:** Built-in Quality of Service (QoS) levels and "Last Will and Testament" features handle industrial factory network drops gracefully without crashing cloud consumer services.
* **Massive Concurrency:** A single managed MQTT broker instance can hold open hundreds of thousands of concurrent TCP connections with minimal memory utilization.

### Negative Consequences
* **Specialized Infrastructure:** Requires deploying and monitoring a dedicated broker cluster (`EMQX` / `HiveMQ`) instead of standard web application load balancers.