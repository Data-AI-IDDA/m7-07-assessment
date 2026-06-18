\# ADR 0002: Asynchronous Task Queue for Inference



\*\*Status:\*\* Accepted

\*\*Context:\*\* The system must process DICOM studies up to 80 MB in size while maintaining an average of 30 requests/minute and peaks of 100 requests/minute.

\*\*Decision:\*\* We will decouple the API Gateway from the inference workers using a Redis-backed task queue (e.g., Celery or RQ) rather than synchronous HTTP calls directly to the model container.

\*\*Consequences:\*\* \* \*\*Pros:\*\* Protects the inference workers from being overwhelmed during traffic spikes (peak 100/min). If a worker crashes while processing an 80 MB file, the task remains in the queue and can be retried.

\* \*\*Cons:\*\* Introduces a new infrastructure dependency (Redis) and slight queue overhead, meaning we must carefully monitor queue latency to stay within our 4-second p95 budget.

