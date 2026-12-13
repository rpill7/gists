# Task 6A — Context Manager PR and Gateway Compatibility

Task 5 validation is complete.

The current local branches are:

- feat/context-manager-foundation — be77367
- feat/understand-mcp — cd13bcf
- test/project-access-role-matrix — c992a14

Our focus now is preparing the Context Manager for review and resolving the gateway compatibility issue.

## 1. Context Manager PR

Review the final Context Manager changes against the latest origin/lyra.

Confirm that:

- CONTEXT_MANAGER_ENABLED remains false by default.
- Existing behavior is preserved when disabled.
- No credentials, local configuration or unnecessary files are included.
- There are no database schema changes or new dependencies.

The two enterprise investigation Markdown files were removed from the final diff but still exist in earlier local commits.

Create a clean review branch containing only the final intended code changes if necessary to avoid publishing those reports in GitHub history. Preserve the original local branch. Do not rewrite or force-push existing history.

Verify the final diff and rerun the relevant tests.

Push the clean Context Manager changes and create a draft PR against lyra. Include the validation results, configuration, known limitations and outstanding deployment requirements.

Do not merge or deploy.

## 2. Investigate gateway output limits

During Task 5, the tested gateway route ignored max_tokens but respected max_completion_tokens.

Investigate:

- All existing portal LLM call sites.
- Which models and gateway routes are configured.
- Whether max_completion_tokens is supported consistently.
- Streaming and non-streaming behavior.
- Document continuation rounds.
- Actual input and output token usage returned by the gateway.
- Available model context windows and output limits.

Use small synthetic requests and approved gateway access.

Do not assume that behavior observed with one model applies to every model.

If compatibility can be verified, implement the smallest appropriate fix on a separate local branch with regression tests.

Do not globally replace max_tokens without confirming compatibility.

If model limits or parameter behavior cannot be verified, document the exact questions we need to ask the gateway team.

Keep our existing 32k chat and 64k generation caps configurable and provisional.

## 3. Preserve our current scope

- Do not modify the memory service's extraction behavior.
- Do not change the database schema.
- Do not broaden project permissions.
- Keep Understand MCP as a local reference implementation.
- Do not implement persona-conditioned retrieval yet.
- Do not modify GitOps or Vault.
- Do not port changes to DLC0 yet.
- Do not work on Layer 4.

## 4. Final report

Return the following directly in the conversation:

- Context Manager PR number and link.
- Final branch and commit information.
- CI and security check results.
- Gateway compatibility findings by model and route.
- Any proposed or implemented gateway fixes.
- Remaining blockers before enabling the Context Manager.
- Exact questions for the gateway team.
- Recommended next steps.

Do not create additional Markdown report files.

You are authorized to push and open only the Context Manager draft PR. Keep any gateway fixes local for review. Do not merge, deploy or enable the feature.



## Additional validation — Persona configuration

Before opening the Context Manager PR, confirm that:

- All persona allocation weights are centrally maintained in policy.py or a dedicated configuration file.
- Persona weights can be overridden through configuration without modifying the Context Manager logic.
- No individual workflow hardcodes its own persona allocation percentages.
- Adding a new persona or adjusting an existing persona does not require changes across multiple files.
- Unused allocations are redistributed only among eligible sources.
- Persona selection never overrides project authorization or personal memory privacy.

Show me the current configuration structure, the exact format for overriding persona weights, and whether a service restart is required when changing them.

Keep the existing weights as configurable starting values. Do not introduce a persona UI, automatic persona selection or persona-based retrieval in this task.

If the existing implementation already satisfies these requirements, do not refactor it unnecessarily.
