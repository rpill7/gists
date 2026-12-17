I have verified the required Vault variables, API keys and
database permissions. Everything looks good from my side.

Let's move forward with implementation. We have completed
enough configuration investigations for now.

Follow CLAUDE.md for repository access and discover all
paths yourself.

Context:
- Personal memory PR #261 is merged.
- Project documents client PR #278 is merged.
- The 12 local project document integration tests passed.
- The project documents backend already exists in
  dlc0-mem0-service.
- You have prepared the DEV enablement branch and the
  reusable 20-check integration test script.
- Gateway URL migration is being handled separately in PR #16.
- Our objective is Layer 2 shared project knowledge.

Please proceed with the following two workstreams.

==================================================
PART 1 — Enable project documents in DEV
==================================================

1. Fetch the latest remote branches of dlc0-mem0-service
   and dlc0-portal. Avoid repeating previous investigations
   unless something relevant has changed.

2. Verify the existing feat/project-docs-dev-flag branch
   against the latest dev branch.

3. Confirm that the existing local hosted memory URL points
   to the dev-based service instance. If the deployed portal's
   actual target cannot be confirmed, clearly flag that
   distinction.

4. Assuming the dev-based deployment is the correct target,
   finalize the minimal DEV-only enablement PR.

   project_docs_enabled: "true"

   Reuse the existing Vault mapping and configuration.
   Do not introduce duplicate mappings or unrelated changes.

5. Validate the deployment configuration and confirm that
   UAT, QAT, PROD and DR remain unaffected.

6. Run the prepared project_docs_check.py script against
   the local memory service first, using synthetic data,
   to validate the script itself where possible.

7. Prepare the PR title, description, issue reference and
   exact post-deployment testing commands.

Do not push or open the PR yet. I will review it first.

Do not modify the gateway URL or duplicate the work in
PR #16. Flag any genuine dependency on that change.

==================================================
PART 2 — Implement automatic project document indexing
==================================================

Start the next feature implementation in dlc0-portal.

Create a separate clean branch and worktree based on the
latest remote main containing #278.

Suggested branch:
feat/project-docs-auto-indexing

Preserve all existing branches, local configurations and
uncommitted changes.

The goal is straightforward:

When an authorized user approves a BRD or PRD inside a
project, its approved content should automatically become
searchable through the existing project documents service.

Implementation requirements:

1. Trace the current document creation, versioning,
   approval and deletion flows.

2. Reuse the existing project documents client introduced
   in #278. Do not duplicate its functionality.

3. Automatically index approved BRDs and PRDs only.
   Exclude drafts and unapproved versions.

4. Keep the original documents in their existing portal
   storage. Continue using the existing /project-docs API
   for chunking, embedding and PostgreSQL storage.

5. Ensure stable document identification, correct version
   handling, duplicate prevention and replacement of older
   approved versions.

6. Handle document removal, approval withdrawal where
   supported, and project deletion so outdated or deleted
   content cannot be retrieved.

7. Follow the portal's existing authorization model.
   Project knowledge is shared between authorized users.
   Preserve personal memory isolation and Jay's existing
   shared project facts functionality.

8. Apply appropriate sensitive-content screening before
   indexing. Identify any gaps requiring a security or
   product decision. Use synthetic data for testing.

9. Ensure document approval continues working when the
   memory service or gateway is unavailable. Implement
   reliable failure handling and retries using existing
   application patterns.

10. Respect PROJECT_DOCS_ENABLED throughout.
    When disabled, existing behaviour must remain unchanged.

11. Avoid unnecessary architectural changes, dependencies
    or database migrations. Explain any that are genuinely
    required.

==================================================
PART 3 — Local end-to-end validation
==================================================

Use the existing local development infrastructure.

If hosted project documents are still disabled, use the
previously validated local memory service and pgvector
database in isolation.

Test through the actual portal application wherever possible,
including its real authentication and project-access checks.

Validate:
- Creating and approving a BRD and PRD.
- Draft documents are not indexed.
- Automatic creation of project_doc_chunks and
  project_doc_versions records.
- Real gateway embeddings where available.
- Reapproval and duplicate prevention.
- Replacement with a newer approved version.
- Deletion and cleanup.
- Unauthorized and read-only users.
- Cross-project isolation.
- Memory service outage and recovery.
- Disabled feature behaviour.
- Existing personal memory functionality remains intact.

Clearly distinguish real end-to-end tests from mocked or
simulated tests.

==================================================
OUT OF SCOPE
==================================================

Do not implement the following in this PR:
- Retrieval in project chat.
- Persona-aware retrieval.
- Jira or Confluence indexing.
- Uploaded file indexing.
- Bulk indexing of existing documents.
- Context Manager.
- Changes to personal memory or agent-workflows.
- Unrelated gateway migration changes.

Chat retrieval will be our next separate PR once automatic
indexing is working.

==================================================
DELIVERABLES
==================================================

Give me:
- A brief implementation plan, then proceed with the work.
- The minimal DEV enablement PR ready for review.
- The separate automatic indexing implementation.
- Files changed and why.
- Test results and evidence of database records.
- Any genuine blockers or unresolved design decisions.
- Proposed PR titles and descriptions.
- Recommended merge and deployment order.

Do not stop after providing another investigation report.
Proceed with implementation and local testing wherever
possible.

Do not push, open PRs, deploy, modify Vault or change
shared database permissions without my approval.
Do not expose any credentials.

Keep everything isolated from existing PRs.
