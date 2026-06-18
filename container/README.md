\# Container Plan



\* \*\*Bake vs. Mount:\*\* Mounted. (Consistent with ADR 0001 and Capacity Plan). 

\* \*\*Base Image:\*\* `python:3.11-slim`. Chose slim over Alpine to avoid C-extension compilation issues common in ML libraries.

\* \*\*Security:\*\* Runs as a non-root user (`appuser`), a strict requirement for healthcare/regulated environments.

\* \*\*Size Estimate:\*\* \~250 MB total. Model weights are retrieved via volume mount at `/mnt/model`.

