Based on your previous investigation, let's proceed with preparing
the project documents deployment configuration for DEV.

Context:
- Personal memory is already implemented.
- PR #278 introduces the project documents client.
- We completed the 12 local integration tests successfully.
- The DEV memory service is reachable, but /project-docs currently
  returns 404 because the feature is disabled.
- PROJECT_DOCS_URL falls back to MEM0_URL, so we don't need a
  separate URL when both use the same service.
- I have already added some project document variables to Vault.

Our immediate goal is to prepare the deployment configuration so
we can validate the project documents API independently in DEV
before implementing automatic indexing and chat retrieval.

Please proceed with the following.

1. Inspect the latest code

Follow CLAUDE.md for GitHub Enterprise access and locate the
repositories yourself.

Fetch the latest remote branches for:
- dlc0-portal
- dlc0-mem0-service

Confirm whether #278 is merged into main.

Review any recent changes that could affect this implementation.
Preserve all existing local work, branches and PRs.

2. Investigate the memory service branch differences

Compare dev and main in dlc0-mem0-service.

Explain:
- Which project document configuration changes exist only on dev?
- Are there application code differences as well?
- Which branch actually deploys to DEV?
- Why are these changes missing from main, if identifiable?
- What is the safest way to bring the required changes into
  alignment without including unrelated changes?

Do not blindly merge dev into main.

3. Prepare the portal configuration PR locally

Use the existing personal memory Vault and OpenShift configuration
as a reference. Follow the repository's existing conventions.

Prepare the necessary deployment mappings for:
- PROJECT_DOCS_API_KEY
- PROJECT_DOCS_ENABLED

Expected portal Vault names, subject to verification:
- adp-project-docs-api-key
- adp-project-docs-enabled

Keep PROJECT_DOCS_ENABLED=false for the portal.

Do not introduce PROJECT_DOCS_URL if the existing MEM0_URL
fallback works correctly.

Do not introduce unnecessary timeout, scoring or tuning variables
when the existing defaults are sufficient.

Ensure the portal can still start normally when project documents
are disabled.

Prefer DEV-specific changes where supported. Check whether
adding mappings to shared configuration could break other
environments if their Vault entries are missing.

Do not make changes to personal memory or existing integrations.

4. Prepare the memory service configuration changes separately

Verify the existing DEV Vault mapping for PROJECT_DOCS_API_KEY.

Verify the ConfigMap, deployment configuration and application
code for PROJECT_DOCS_ENABLED.

Prepare the minimal DEV-only change required to enable the
project document endpoints locally on a separate branch.

Do not deploy or activate it yet.

Confirm exactly what database permissions are required to create
and operate project_doc_chunks and project_doc_versions.

Provide read-only SQL queries that I can use to verify the
database permissions and existing tables.

Do not modify the database or grant permissions.

5. Validate the proposed changes

- Run the relevant configuration and application tests.
- Validate the deployment manifests using the repository's
  existing tooling.
- Verify that disabled mode preserves existing behaviour.
- Confirm that personal memory is unaffected.
- Check that no secrets are committed or printed.
- Verify that other deployment environments are unaffected.
- Identify any startup failures that could occur from missing
  Vault entries.

6. Deliverables

Give me:
- A simple summary of what you changed and why.
- The exact files changed in each repository.
- The exact Vault paths and variable names I need to verify,
  separated by repository.
- Which variables need matching values across repositories.
- Which variables belong in ConfigMap versus Vault.
- The database permissions I need to confirm.
- The proposed PR title and description for each repository.
- The recommended deployment order.
- A short DEV testing plan using synthetic documents once the
  backend is enabled.
- Any blockers or decisions you need from me.

Important boundaries:
- Create separate, clean local branches for this work.
- Do not include changes in any existing PR.
- Do not push, open PRs, deploy, modify Vault or change live
  configurations.
- Do not implement automatic indexing, retrieval, deletion hooks,
  personas or Context Manager yet.
- Do not modify Jira or Confluence integrations.
- Do not change my existing local memory setup.

If a configuration change is already present, reuse it and avoid
duplicating it.

I want to review the proposed changes and understand the
deployment dependencies before we push anything.
