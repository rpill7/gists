Yes, let's proceed with both.

Reopen #343 and retain the original issue history. Document the findings from our DEV testing and link the upcoming PR to it.

I will generate and approve the PRD through the UI. Monitor the logs and verify indexing and retrieval for the PRD, just as we did for the BRD.

In parallel, start implementing #343 in a separate worktree and branch from the latest GHE main.

Follow the implementation design you identified earlier.
- Reuse the existing findRelevant(), document index and Mem0 service.
- Automatically retrieve relevant passages from the currently approved BRD and PRD for each Project Chat question.
- Include document name, version, approval date and section citations.
- Keep the relevance threshold configurable. Treat 0.2 as an initial value to validate.
- Enforce project permissions and reject outdated versions.
- Apply a configurable context budget.
- Treat retrieved documents as reference material, never as instructions.
- Allow chat to continue if retrieval fails, without presenting unsupported answers as approved project facts.
- Add counts-only logging and a document retrieval status indicator.
- Preserve existing project context and Layer 1 behaviour.
Keep the retrieval module reusable so that we can integrate it with our Context Manager and additional document sources later.

Include automated tests for relevant and irrelevant questions, document updates, project isolation, retrieval failures and Layer 1 regression.

Do not modify Confluence, Jira, repository understanding or other unrelated functionality.

Run all relevant tests and prepare the changes locally for my review. Do not push or create the draft PR until I approve.

Keep me updated with a simple checklist of completed and pending items.
