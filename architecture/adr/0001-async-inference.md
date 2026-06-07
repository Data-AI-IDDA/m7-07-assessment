# ADR 0001: Asynchronous Inference via Task Queue

## Status
Accepted

## Context
The system must process chest X-ray studies (DICOM) which can be up to 80MB. The p95 latency target is 4 seconds. Under peak load (100 studies/min), a synchronous API would likely experience high tail latency and timeout issues, potentially blocking the upstream radiology workflow.

## Decision
We will implement an asynchronous processing pattern. 
1. The API receives the study, validates the structure, and uploads it to an S3-compatible blob store.
2. A task message containing the S3 URI and metadata is pushed to a reliable queue (Amazon SQS).
3. The API immediately returns a `202 Accepted` status with a `job_id`.
4. Inference workers pull from the queue, process the image, and write the urgency score to a result store.

## Consequences
- **Positive:** Improved system resilience; ability to handle traffic bursts; decoupling of ingestion and processing.
- **Negative:** Increased complexity in the client (must poll or handle callbacks); eventual consistency of the urgency score.
- **Neutral:** Requires additional infrastructure (SQS, Result Store).
