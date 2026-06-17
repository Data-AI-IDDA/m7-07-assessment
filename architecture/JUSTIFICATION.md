\# Architecture Justification



The Medical-Imaging Triage system uses a \*\*Claim-Check Pattern\*\* for data payload management and an \*\*Asynchronous Worker Pattern\*\* for inference. 



\*\*Why this pattern?\*\*

Passing 80 MB DICOM files directly through an API Gateway as base64-encoded JSON is an anti-pattern. It bloats memory, risks HTTP timeouts, and violates standard API payload limits. Instead, the client uploads the heavy payload directly to a secure object store via a presigned URL, and passes only the reference URI to the inference service.



Because the system is regulated, every state transition must be recorded. An audit database tracks the model version, the S3 URI, the generated urgency score, and the timestamp.

