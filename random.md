# Task 6B — Final Gateway Validation and PR Readiness

Let's simplify the scope.

Lyra's existing environment variables are configured correctly for chat, and we have already validated real LLM responses.

For now, focus on the existing default model, Claude Sonnet 4.6. We do not need to add, configure or investigate GPT models that are not currently available.

## 1. Gateway output-limit fix

Review the existing local branch fix/gateway-output-limit.

- Use max_completion_tokens for the verified default model and gateway route.
- Keep model compatibility configurable for future expansion.
- Preserve existing behavior for other models.
- Do not introduce additional model configurations unnecessarily.
- Reuse the existing Lyra environment configuration.
- Confirm the effective context window and output limits for the default model, if available.

Validate the fix against Claude Sonnet 4.6 for:

- SuperChat and project chat.
- BRD, PRD and technical document generation.
- Document continuation when the output limit is reached.
- Empty or incomplete responses.
- Context Manager enabled and disabled.

Ensure incomplete documents are not silently marked as successfully generated.

Keep the existing token limits configurable. Do not change Understand's LLM calls.

## 2. RouteX

Since the existing default model is working, do not spend time fixing RouteX.

Report the 401 finding as a separate issue for the RouteX team. Verify that the existing fallback behavior works without making authentication or configuration changes.

## 3. PR readiness

- Review the latest status of Context Manager PR #56.
- Keep the gateway fix as a separate change.
- Rerun the relevant regression tests.
- Recommend the PR target and merge order.
- Report any genuine blockers.

Keep CONTEXT_MANAGER_ENABLED=false until the default model's limits, output enforcement and authorized dev testing are confirmed.

## 4. Scope restrictions

Do not change persona configuration, Mem0, PostgreSQL, Understand MCP, GitOps or Vault.

Do not work on GPT model integration, DLC0 migration or Layer 4.

Do not create additional Markdown report files.

Return all findings directly in the conversation, including test results, branch status, remaining blockers and recommended next steps.

Commit necessary fixes locally. Do not push, merge or deploy without my approval.
