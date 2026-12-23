Stop the previous Layer 1 background log capture.

We are now moving to Layer 2 — Project Memory.

Our objective is to complete project document retrieval in DLC0.

Perform a focused, read-only review of the latest main branches
and the DEV OpenShift environment.

Check the following:

1. Is portal PR #344 deployed and working?
2. Is PROJECT_DOCS_ENABLED enabled in both the portal and Mem0?
3. Are the required configuration and secret mappings available?
   Do not expose secret values.
4. When a BRD or PRD is approved, is it automatically indexed
   in Mem0 and stored in PostgreSQL?
5. Is findRelevant() actually called during project chat?
6. Check the current status of Issue #343 and any associated
   or replacement PRs.
7. Can project chat retrieve relevant passages from approved
   documents and cite their source and version?
8. How are document updates, deletion and project permissions
   handled?

Give me a simple table showing:

- Already implemented
- Deployed and verified
- Missing functionality
- Required code changes
- Recommended next step

Prepare for manual UI testing while monitoring OpenShift logs.

Do not change code, configuration or deployments yet.
Do not start another architecture review.
Stay focused exclusively on completing Layer 2.
