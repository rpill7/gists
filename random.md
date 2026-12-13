# Task 6B — Gateway Fix Review and Final Rollout Preparation

Context Manager draft PR #56 is now open against lyra. Keep it independent, and keep CONTEXT_MANAGER_ENABLED=false.

The persona configuration is satisfactory. Do not refactor or change it further.

## 1. Gateway output-limit fix

Review the existing local branch fix/gateway-output-limit, commit 0ddff65.

Validate the following:

- Use max_completion_tokens for the verified models and gateway routes that support it.
- Avoid assuming every future Anthropic model supports the same behavior simply because its model ID has the same prefix.
- Keep the supported model configuration centralized and configurable.
- Preserve existing behavior for unverified models.
- Confirm the rollback configuration works.
- Check the behavior when the Context Manager feature flag is disabled, since this fix also affects existing LLM calls.

Test chat truncation, document continuation, reasoning models returning empty responses, and incomplete generated documents.

Ensure that empty or incomplete generated documents are not silently treated as successfully completed artifacts.

Do not modify Understand's complete_json calls in this task.

Keep the existing input and output caps configurable.

## 2. RouteX investigation

Investigate the 401 Unauthorized responses observed from the Lyra dev pod.

Review the existing configuration, authentication flow and relevant logs without exposing credentials.

Determine whether this is a configuration issue, missing permission or an upstream service issue.

Do not modify RouteX authentication, Vault, GitOps or shared infrastructure. Report what needs to be fixed and by whom.

## 3. PR readiness

Rerun the relevant tests and review the gateway fix diff.

The gateway fix is currently stacked on the Context Manager branch.

Determine whether it can be submitted independently against lyra. If not, recommend a stacked PR against feat/context-manager that can later be retargeted to lyra.

Do not include unrelated Context Manager changes in the gateway fix PR.

Check the latest CI results for PR #56 and investigate the two failing control evaluations where accessible. Do not bypass any required checks.

## 4. Final report

Return directly in the conversation:

- Gateway fix validation results.
- Remaining risks and behavioral changes.
- RouteX investigation findings.
- Recommended PR target and merge order.
- Latest PR #56 status.
- Remaining deployment configuration.
- Questions requiring answers from the gateway or platform owners.

Do not create Markdown report files.

Do not work on Layer 4, Understand MCP integration, persona-conditioned retrieval or DLC0 migration.

Commit necessary fixes locally, but do not push, merge, deploy or enable the feature without my approval.
