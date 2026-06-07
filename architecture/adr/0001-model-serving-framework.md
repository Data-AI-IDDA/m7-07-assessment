# ADR 0001: Using Triton Inference Server

## Status

Accepted

## Context

We need to handle 800 requests per second with a 120 ms latency cap. The model is 1.2 GB. Standard Python frameworks like FastAPI run into thread locking (GIL) issues when handling heavy machine learning math across hundreds of simultaneous requests.

## Decision

We will deploy our recommendation model on **Triton Inference Server** using an ONNX Runtime backend on AWS GPU instances.

## Consequences

- **Pros:** Triton groups incoming single requests into optimized batches automatically, maximizing GPU efficiency.
- **Pros:** It allows running multiple copies of the model on the same GPU to handle high concurrent traffic.
- **Cons:** Triton requires a very strict file directory structure and manual configuration files for inputs/outputs, which takes longer to set up than standard Python code.
