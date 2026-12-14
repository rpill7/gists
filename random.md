Let's proceed with the next Layer 2 implementation task.

Before accessing any enterprise GitHub repository, locate and read the local, untracked CLAUDE.md file inside dlc0-portal. Follow its GHE access instructions. Do not commit or expose that file or any credentials.

**Task 1 — Preserve existing memory service changes**

Review the changes on feat/enable-project-docs-config in dlc0-mem0-service.

Confirm the exact changed files, unit-test results and configuration validation results. If everything is correct, commit the changes locally.

Keep the project document feature disabled. Do not push because the DEV Vault configuration, branch convention and database permissions still need confirmation.

**Task 2 — Implement the portal-side project document client**

Repository: dlc0-portal
Expected base branch: main-release

Create a separate local branch named feat/project-docs-client.

Use the existing personal.ts implementation as a reference and build server/memory/project-docs.ts to communicate with the existing memory service project document APIs.

Requirements:

- Support document indexing, replacement, deletion and relevant context retrieval.
- Use a separate project document API key.
- Keep the feature disabled by default.
- Reuse existing portal authentication and project access checks.
- Ensure source and project authorization are checked before retrieval.
- Support stable document IDs, version tracking and content hashes.
- Handle timeouts, service failures and unauthorized requests appropriately.
- Do not expose document content or credentials in logs.
- Preserve existing personal memory functionality.

Use synthetic project documents and simulated service responses for local tests.

Based on Ryan's latest implementation, his artifact storage and approval workflow may eventually become a source for our Layer 2 indexing. Therefore, keep our client independent of the original storage location.

Do not build another artifact storage system or document upload mechanism. Do not integrate directly with Ryan's unmerged PRs yet.

Do not implement document generation hooks, Context Manager, token usage integration or Layer 4 as part of this task.

Run the relevant tests, commit locally if successful, and report the changed files, test results and remaining blockers.

Do not push, merge, deploy or create Markdown files.


-----
Create a reusable local coding agent named dlc0-context-tracker using the agent configuration mechanism supported by this coding environment.

Keep it in an approved local, user-level location, outside tracked corporate repository files.

Its purpose is to periodically review changes across DLC0 that affect our memory and context management work.

**Permanent access instructions**

Before interacting with any DLC0 enterprise GitHub repository, locate and read the local, untracked CLAUDE.md file inside dlc0-portal.

Follow its enterprise GitHub access instructions. Never expose credentials or commit that file.

**What to track**

Our work:
- DLC0 personal memory PR #261.
- DLC0 memory service and project document integration.
- Lyra Context Manager PR #56.
- Lyra gateway fix PR #57.
- Lyra Understand MCP PR #58.
- Any subsequent memory and context management PRs.

Ryan's work:
- dlc0-context-engine #11
- dlc0-portal #238
- dlc0-pi-agent #11
- dlc0-kitaru-executor #6
- dlc0-microvm-guest-shim #6
- dlc0-sandbox-image #4
- dlc0-agent-workflows #16
- dlc0-agent-execution-policies #6
- dlc0-egress-proxy #14

Also discover new relevant PRs involving context preparation, artifact storage, project collaboration, permissions, personas, token management and agent execution.

**Review process**

Use today's completed investigation as the initial baseline.

Maintain a minimal local record of previously reviewed commit SHAs, PR statuses and unresolved questions. Do not store credentials or copies of confidential source code in this record.

On each invocation:

1. Check the latest PR statuses, approvals, commits, conflicts and CI results.
2. Identify new relevant PRs.
3. Review only meaningful changes since the previous baseline.
4. Identify overlap or dependencies affecting our work.
5. Identify resolved blockers and new blockers.
6. Recommend what we should work on next.

Do not repeat the entire repository investigation unless a significant architecture change requires it.

**Report format**

- Review date and time.
- What changed since the last review.
- Our PR status.
- Ryan's PR status.
- New relevant developments.
- Impact on our implementation.
- Decisions requiring alignment.
- Recommended next actions.

Clearly distinguish code inspection, reported test results and actual runtime verification.

This agent must be strictly read-only when interacting with corporate repositories and services. It must never automatically implement changes, push, merge, comment on PRs, modify Vault or deploy anything.

I intend to invoke this agent manually approximately once every two days.

Create the reusable agent locally and tell me exactly how to invoke it in future sessions. Do not commit its configuration to any repository.

