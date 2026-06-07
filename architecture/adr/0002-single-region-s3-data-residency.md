# ADR-0002: Single-Region S3 for DICOM Storage (Data Residency)

**Status:** Accepted  
**Date:** 2026-06-07  
**Deciders:** Platform Engineering, Legal / Compliance, Security  

---

## Context

Chest X-ray studies contain patient Protected Health Information (PHI). The system must comply with data residency requirements (GDPR Article 44–49 for EU data subjects; customer contracts may additionally require data to remain within a specific national jurisdiction).

Three storage options were evaluated:

1. **Single-region S3 (eu-west-1)** — data never leaves the designated region by default.
2. **Multi-region S3 with Cross-Region Replication (CRR)** — data copied to a second region for DR.
3. **On-premises / private cloud** — data never leaves the customer's own infrastructure.

---

## Decision

We will store all DICOM files in a **single S3 bucket in eu-west-1 with no Cross-Region Replication enabled**.

Configuration enforcements:
- S3 bucket policy denies `PutBucketReplication` to prevent accidental CRR enablement.
- S3 Block Public Access is enabled at the account level.
- Server-Side Encryption with AWS-managed keys (SSE-S3) is enforced via bucket policy (`aws:SecureTransport` condition).
- All S3 API calls are logged to CloudTrail (data events enabled).
- Access is restricted to the VPC via S3 VPC Endpoint (no traffic over public internet).

---

## Consequences

### Positive

**Auditable compliance.** AWS guarantees that data stored in eu-west-1 is never replicated outside eu-west-1 unless CRR is explicitly configured. With CRR disabled and a bucket policy preventing its enablement, the data residency guarantee is verifiable in AWS Config and CloudTrail without relying on operational discipline.

**Simplicity.** No cross-region routing, no latency variation between primary and replica, no consistency model to reason about. Every inference request fetches DICOM from the same region where the EKS cluster runs (eu-west-1), minimising egress latency.

**Regulatorily defensible.** The AWS Data Processing Addendum covers GDPR obligations for S3 in eu-west-1. A single-region setup avoids the complexity of Standard Contractual Clauses for inter-region transfers that would be required if CRR sent data to a non-EU region.

### Negative

**Regional single point of failure.** An eu-west-1 outage would make DICOM data unavailable. AWS S3 is durable across ≥3 AZs within the region (11 nines durability), so data loss risk is negligible, but a brief unavailability is possible.

**No geographic DR.** If the customer requires RTO < 4 hours for a complete region failure, single-region S3 is insufficient. This is accepted for the initial deployment; the compliance team must be consulted before enabling CRR.

**Mitigation of availability risk:**
- RDS Multi-AZ is deployed in eu-west-1 (triage results survive an AZ failure without re-running inference).
- Inference results and audit records are in RDS; only DICOM re-processing would require S3 access after an outage.
- EKS worker nodes span all three eu-west-1 AZs (eu-west-1a, 1b, 1c).

### Rejected Alternative: Multi-Region S3 with CRR

CRR to eu-central-1 would improve availability but introduces a cross-region data transfer that requires explicit legal basis under GDPR. Until legal counsel confirms the transfer mechanism (adequacy decision or SCCs), this option is deferred.

### Rejected Alternative: On-Premises Storage

Customer on-prem storage would eliminate cloud data residency concerns but requires the inference GPU infrastructure to also be on-prem (Triton must co-locate with data to meet the 4-second latency budget). On-prem GPU procurement, maintenance, and security is out of scope for a SaaS product. This option is available as a future enterprise tier.

---

## Review Trigger

This ADR must be re-evaluated if:
- A customer contract requires data to remain within a specific country (not just EU)
- Legal counsel requires multi-region DR with cross-border replication
- AWS announces a dedicated eu-west-1 sub-regional option
