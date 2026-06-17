graph TD

&#x20;   Client\[Radiology App] -->|1. Request Upload URL| API\[API Gateway]

&#x20;   API -->|2. Return Presigned URL| Client

&#x20;   Client -->|3. Upload 80MB DICOM| S3\[Secure Object Store]

&#x20;   Client -->|4. Submit S3 URI| API

&#x20;   API -->|5. Enqueue Task| Queue\[Redis Task Queue]

&#x20;   Queue -->|6. Process| Worker\[Inference Service / Model]

&#x20;   Worker -->|7. Fetch Image| S3

&#x20;   Worker -->|8. Store Result| DB\[(Audit DB)]

&#x20;   Client -->|9. Poll Status/Result| API

