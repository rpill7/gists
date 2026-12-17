I have reviewed the implementation and testing results.

Let's move forward with the PRs. I want both dlc0-mem0-service
and dlc0-portal changes to target main.

We have already verified the Vault variables and database
permissions. Do not repeat the previous investigations unless
something has changed.

STEP 1 — dlc0-mem0-service

- Fetch the latest main.
- Create a clean branch based on the latest main.
- Incorporate the existing project documents configuration
  changes that are currently available on dev but missing
  from main.
- Reuse the previously prepared main-based branches where
  appropriate.
- Do not merge the entire dev branch into main.
- Enable PROJECT_DOCS_ENABLED=true in DEV only.
- Keep all other environments disabled.
- Ensure the API key mapping is limited to DEV and does not
  introduce missing Vault dependencies elsewhere.
- Check the latest status of gateway PR #16. Avoid duplicating
  or conflicting with its changes.
- Preserve existing personal memory functionality.
- Validate the configuration and rerun relevant tests.
- Create or reuse the Layer 2 tracking issue.
- Push the branch and create a PR against main.
- Do not merge or deploy it.

Clearly identify which DEV service instance this PR will update
and whether the deployed portal points to it. If you cannot
confirm the portal hostname, flag that as a deployment dependency.

STEP 2 — dlc0-portal

- Fetch the latest main.
- Combine the existing automatic indexing branch and recovery
  job branch into one clean feature branch if they can be
  reviewed together without unrelated changes.
- Preserve the existing PR #278 client implementation.
- Include approved BRD and PRD indexing, version replacement,
  project isolation, credential screening, project deletion
  cleanup and automatic recovery.
- Keep PROJECT_DOCS_ENABLED=false by default.
- Preserve personal memory and existing shared project notes.
- Run relevant tests, build, lint and type checking.
- Push and create a PR against main.
- Document the previously confirmed baseline test failures.
- Do not merge or deploy it.

STEP 3 — Portal deployment configuration

Keep the existing ConfigMap configuration branch separate
and prepared locally for now.

STEP 4 — Follow-up work

Track the following separately:

- Reliable retry for failed project deletion cleanup.
- DLP and document classification.
- Confidential document uploads.
- Stronger credential detection.
- User-uploaded document indexing.
- Project chat retrieval with source references.

Do not implement these additional features in the current PRs.

Do not change Vault, shared databases, running deployments
or my existing local environment.

Return the PR links, changed files, test results, deployment
order and any genuine blockers.

Keep the response concise.
