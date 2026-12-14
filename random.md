Let's resume our Layer 2 implementation in DLC0.

**Important: Enterprise GitHub access**

Our current working environment is not directly configured for enterprise GitHub access.

Inside the local dlc0-portal checkout, there is an untracked CLAUDE.md file containing the instructions for interacting with the enterprise GitHub repositories, including authentication, cloning, fetching, pulling and pushing.

Locate and read that local file before performing any DLC0 GitHub operations. Follow its instructions rather than assuming the default GitHub configuration works.

Do not expose credentials, copy sensitive configuration into other repositories, or commit this local CLAUDE.md file. If the file is unavailable, report that instead of guessing the authentication method.

**Current task**

Repository: dlc0-mem0-service
Expected base branch: dev

We have already confirmed that the project document indexing and retrieval APIs exist through PR #3. Do not repeat our previous repository investigation or copy the implementation again from Lyra.

1. Confirm whether project document APIs are currently enabled in DEV.
2. Prepare any missing configuration and secret mappings for PROJECT_DOCS_ENABLED and PROJECT_DOCS_API_KEY.
3. Keep the project document API key separate from the personal memory API key.
4. Check PostgreSQL schema permissions, required tables and connection pool configuration.
5. Check for overlapping configuration changes in jay-work.
6. Run the relevant existing tests.
7. Confirm personal memory continues working when project document retrieval is disabled.
8. Identify any Vault variables I need to configure, without exposing secret values.

**Context from today's scrum**

- UAT is targeted for Friday, December 18.
- Jira and Confluence connectivity, including QTS and Enterprise instances, is pending.
- Non-code artifact storage, potentially GitHub or S3, is still being discussed.
- Project collaboration and permissions across multiple repositories and application codes are being discussed.

These dependencies should not block independent Layer 2 development using existing authorized project context sources.

Keep the retrieval service independent of the original artifact storage location.

Prepare only the necessary changes on a separate local branch. Do not duplicate existing configuration.

Do not modify Vault, database permissions or deployments. Do not enable the feature in a shared environment, push, merge or create a PR yet.

Return the changed files, test results, configuration requirements and remaining blockers directly in the conversation. Do not create Markdown files.



-------------
Perform a targeted review of Ryan's latest Understand and agent integration changes in DLC0.

**Important: Enterprise GitHub access**

Our current working environment is not directly configured for enterprise GitHub access.

Inside the local dlc0-portal checkout, there is an untracked CLAUDE.md file containing instructions for interacting with the enterprise GitHub repositories, including authentication, cloning, fetching, pulling and pushing.

Locate and read that local file before accessing any DLC0 repository. Follow its instructions for all enterprise GitHub operations.

Do not assume the standard GitHub CLI configuration or remote host works for DLC0.

Do not expose credentials, copy sensitive configuration or commit the local CLAUDE.md file. If the file is unavailable, report the access blocker.

This investigation is strictly read-only. Although the file contains push instructions, do not push anything during this task.

**1. Review Ryan's latest PRs**

Ryan shared eight reworked PRs on December 13:

- dlc0-context-engine #11
- dlc0-portal #238
- dlc0-pi-agent #11
- dlc0-kitaru-executor #6
- dlc0-microvm-guest-shim #6
- dlc0-sandbox-image #4
- dlc0-agent-workflows #16
- dlc0-agent-execution-policies #6

Use our previous investigation as the baseline. Focus on what has changed rather than repeating the entire repository review.

For each PR, identify its purpose, latest changes, review status, CI results, conflicts and dependencies. Distinguish merged functionality from work that is still in feature branches.

**2. Understand architecture**

Explain:

- Where codebase analysis happens.
- Where graphs, embeddings and generated artifacts are stored.
- How information is associated with projects, repositories and commit SHAs.
- Whether Understand refresh is manual or automatic.
- How agents inside microVMs access Understand MCP.
- How user, project and repository permissions are enforced.
- Support for multiple repositories and application codes within a project.

**3. Compare with our existing work**

Compare Ryan's implementation against:

- Layer 2 project document retrieval — Lyra PRs #17 and #55.
- Context Manager — Lyra PR #56.
- Understand MCP — Lyra PR #58.

Pay particular attention to context_brief and artifact retrieval.

Determine whether Ryan's implementation overlaps with non-code document indexing, BRD/PRD retrieval, initial context preparation, persona-based allocation, token budgeting or context management during agent execution.

Identify what we can reuse rather than rebuilding.

**4. Token management**

Following today's scrum, perform a targeted review of:

- Where cumulative per-user token usage and spending limits are tracked.
- Where limits are enforced.
- Whether the portal can retrieve the user's remaining budget.
- Whether our Context Manager can reuse an existing budget API.
- Support for default individual limits and future AD-group-based tiers.

Distinguish cumulative spending limits from per-request context window limits.

**5. Recommend the integration direction**

Provide:

- What Ryan owns.
- What we own.
- Where functionality overlaps.
- Which APIs and tools we should reuse.
- What decisions require alignment.
- What we can implement independently this week.
- Any necessary changes to our Layer 2 and Context Manager plan.

Separate verified code findings from assumptions and untested runtime behavior.

Do not repeat unrelated repository investigations. Do not implement changes, create PRs, push, merge or deploy anything. Layer 4 remains out of scope.

Return the findings directly in the conversation, including relevant PR numbers, commit references and source file locations. Do not create Markdown files.
