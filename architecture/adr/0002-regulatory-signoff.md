# ADR 0002: Manual Sign-off for Model Promotion

## Status
Accepted

## Context
In a regulated medical environment (Scenario Z), we cannot rely solely on automated metrics (accuracy, loss) to promote a model to production. Every change in clinical decision-making logic requires a human-in-the-loop sign-off by a Chief Medical Officer or a designated Regulatory Lead to ensure compliance with healthcare standards.

## Decision
We will enforce a manual gate in the Model Registry and CI/CD pipeline.
1. New models are registered with a `pending_review` status.
2. The CI/CD pipeline generates a "Model Validation Report" including performance on a clinical gold-standard test set and a drift analysis.
3. Model promotion to `production` requires an explicit API call or UI action from a user in the `compliance-approver` IAM group.
4. Only models with the `production` tag can be pulled by the production inference cluster.

## Consequences
- **Positive:** Ensures regulatory compliance; reduces the risk of clinical regressions; provides a clear audit trail of who approved which model and why.
- **Negative:** Slows down the deployment cycle (introduces human latency); requires a robust UI or CLI tool for approvers.
