Now that PR #278 has been pushed, I want to verify the project documents configuration and connectivity before proceeding with the next phase of shared project memory.

Please investigate the latest remote main branches of both dlc0-portal and dlc0-mem0-service. Follow CLAUDE.md for GitHub Enterprise access and locate the repositories and relevant files yourself.

This is a read-only investigation. Do not modify code, configuration, Vault values, deployments or existing branches.

1. Verify the URL configuration

- If PROJECT_DOCS_URL is not specified, does it automatically fall back to MEM0_URL?
- Does the portal client automatically append /project-docs and the respective endpoint paths?
- Should PROJECT_DOCS_URL contain just the base service URL or include /project-docs?
- Show the exact code, file names and line numbers confirming this.
- Show examples of the final resolved URLs for indexing, searching, deleting and checking document status using dummy values.

2. Verify environment variables

Investigate both repositories and provide a table showing:
- Exact environment variable names.
- Which repository requires each variable.
- Required versus optional.
- Default values and fallback behaviour.
- Whether they are already mapped through Vault, Helm or OpenShift configuration.
- Whether PROJECT_DOCS_ENABLED controls the portal, the memory service or both.
- Whether PROJECT_DOCS_API_KEY must match across both services and remain separate from the personal memory key.

Do not print any actual secrets.

3. Verify the current deployment configuration

- Confirm whether #278 has actually merged into remote main.
- Check the DEV deployment configuration in both repositories.
- Determine whether /project-docs endpoints are available independently of the portal feature flag.
- Identify any missing configuration or deployment changes.
- If cluster access is available, verify the deployed configuration using read-only checks. Otherwise, distinguish what is confirmed through code from what remains unverified at runtime.

4. Verify what enabling the feature actually does

- If I set PROJECT_DOCS_ENABLED=true today, what exactly happens?
- Does anything automatically index existing or newly created documents?
- Does chat automatically retrieve relevant document passages?
- Identify every current caller of indexDocument, findRelevant and the other project document client functions, excluding tests.
- Check whether any recent changes on main have already introduced this functionality.

5. Testing

We have already completed 12 live local integration checks against the real memory service, PostgreSQL, pgvector and Lumina embeddings.

Do not repeat those tests unnecessarily.

If possible, perform a non-destructive connectivity and authentication check against the DEV project document service using existing authorized configuration. Do not create, modify or delete any DEV data. Do not change my current local memory mode.

6. Final recommendation

Tell me in simple terms:
- Exactly what I need to add, remove or change in Vault for each repository.
- Whether I even need PROJECT_DOCS_URL.
- Whether I should set PROJECT_DOCS_ENABLED to true or false in DEV right now, and why.
- Whether we actually need another configuration PR.
- What remains to be tested.
- Whether we are ready to proceed with automatic indexing of approved BRDs and PRDs and subsequent retrieval in project chat.

Keep personal memory, shared project facts and project document retrieval clearly separated.

Do not implement anything yet. I want to understand the existing behaviour and identify the exact gaps before we start another PR.
