# Task 2B — Context Manager Final Validation and Hardening

The Context Manager foundation looks good. Continue on the existing feat/context-manager-foundation branch in lra0-portal.

Review the current diff and commit the completed foundation locally. Exclude unrelated local configuration changes.

Before moving on to Understand MCP, address the following items.

## 1. Final context budget enforcement

Review how the complete LLM request is assembled and sent, particularly in stream_chat_with_tools and subsequent tool-call rounds.

Ensure the context budget is checked before each applicable LLM request, accounting for:

- System instructions.
- Current user request.
- Conversation history.
- Retrieved context.
- Tool definitions.
- Assistant tool-call arguments.
- Tool responses.
- Reserved output tokens.

Preserve mandatory instructions and the current user request.

If mandatory content alone exceeds the supported budget, handle it explicitly and safely rather than logging a warning and sending an oversized request.

Ensure tool responses remain valid and correctly associated with their tool calls.

Review whether the minimum allowance per tool response can exceed the remaining budget. Handle exhausted budgets safely.

Implement the smallest appropriate change based on the existing code.

## 2. Token estimation and model limits

Keep the configurable 32,000-token input cap as a provisional default.

Review how RouteX selects models and whether the actual model context limits are available before the request is sent.

Reuse existing model metadata or token-counting capabilities if available.

Do not introduce a large dependency unnecessarily.

If token estimation remains necessary, document its limitations and test dense code, JSON, Unicode and oversized inputs.

Do not claim exact token-limit enforcement when using estimates alone.

## 3. Preserve existing scope

- Keep the current persona weights configurable.
- Keep personal memory restricted to SuperChat for now.
- Preserve project authorization and existing source eligibility.
- Keep the Context Manager disabled by default.
- Preserve existing behavior when disabled.
- Do not introduce persona UI changes yet.
- Do not integrate additional generation or build flows in this task.
- Do not modify the memory service, database, Understand internals, GitOps or Vault.
- Layer 4 remains deferred.

## 4. Testing

Add focused tests for:

- Mandatory content exceeding the available budget.
- Multiple tool calls and multiple tool rounds.
- Exhausted tool-response budgets.
- Large tool results.
- Unknown model context limits.
- Dense code and multilingual content.
- Existing behavior with the feature disabled.

Run the relevant regression tests and distinguish existing failures from newly introduced failures.

Keep all logs free of actual prompt content, document content, memories and credentials.

## 5. Deliverables

Provide the final implementation summary, files changed, test results, local commit IDs, remaining limitations and whether the foundation is ready for PR review.

Do not push, merge or deploy.

Stop after completing this task. Understand MCP will be our next separate task.
