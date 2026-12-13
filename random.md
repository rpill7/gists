Go ahead and prepare the existing Understand MCP implementation for a separate draft PR.

- Repository: lra0-portal
- Branch: feat/understand-mcp
- Target branch: lyra

Before pushing:

1. Verify the branch against the latest lyra and check for conflicts.
2. Confirm that all 72 existing tests still pass.
3. Ensure the changes are limited to the Understand MCP implementation and its associated tests and necessary documentation.
4. Confirm there are no credentials, local configuration files or unrelated changes in the commits.
5. Confirm that Context Manager PR #56 and gateway fix PR #57 remain independent.

Push the branch and open a draft PR titled:

feat: Understand MCP server for codebase context

In the PR description, clearly explain:
- The five read-only MCP tools and their purpose.
- How the implementation reuses the existing Understand service APIs.
- Test results and local performance benchmarks.
- Pending project-level authorization.
- Alignment required with Ryan's DLC0 context engine implementation.
- Pending integration with SuperChat, Context Manager and coding agents.

We are opening this PR for visibility and review, not immediate deployment.

Do not implement additional authentication changes, modify Understand internals, integrate with agents, merge or deploy anything.

Do not create additional Markdown files.

Report the PR number, URL, changed files, test results and CI status directly in the conversation.
