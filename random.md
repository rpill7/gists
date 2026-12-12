# Task 5 — Combined Lyra Validation and PR Readiness

We have completed the initial implementation of personal memory, project context, Understand integration, Understand MCP and the Context Manager.

Our focus now is consolidating and validating what we have built in Lyra before moving the capabilities into DLC0.

Do not start another major implementation.

## 1. Review the current repository and branch status

Review the latest state of:

- lra0-portal
- lra0-mem0-service
- lra0-gitops

The relevant local portal branches are:

- feat/context-manager-foundation — last commit b89c4a0
- feat/understand-mcp — last commit cd13bcf
- test/project-access-role-matrix — last known commit e6bb631

Fetch the latest remote references and verify whether anything has changed since our previous investigation.

Check for merge conflicts, missing dependencies, duplicate implementations and potential regressions.

Keep the branches independent. Do not merge them into one feature branch.

Remove the following two investigation reports from the proposed Context Manager PR using a small follow-up commit, without rewriting existing commit history:

- docs/ENTERPRISE-CAPABILITY-REVIEW.md
- docs/ENTERPRISE-INTEGRATION-RECOMMENDATIONS.md

I am maintaining the investigation findings separately. Do not create additional Markdown report files. Give me all findings directly in your response.

## 2. Validate Layer 1 — Personal memory

Test that:

- The authenticated user's identity is derived correctly from the server-side session.
- Preferences and relevant facts are automatically remembered.
- Memories are recalled across new conversations.
- Clearing a conversation does not delete persistent personal memory.
- Different users cannot access one another's memories through the portal.
- Credentials and sensitive test strings are excluded from memory.
- Duplicate memories are filtered during retrieval.
- Updated facts and conflicting memories behave as documented.
- Memory writes do not block chat responses.
- Chat continues if the memory service is unavailable.

Measure memory extraction, storage, retrieval, queue wait and additional chat latency.

Do not change Mem0's underlying extraction or correction behavior unless you discover a clear regression introduced by our code.

## 3. Validate Layer 2 — Shared project context

Reuse the existing synthetic test documents created under lra0-validation-task1, or create isolated synthetic fixtures if needed.

Validate:

- PDF, Word and text document extraction.
- Automatic indexing after upload.
- Retrieval from the beginning, middle and end of long documents.
- Retrieval across multiple documents.
- Unrelated questions returning no irrelevant document context.
- Document replacement and unchanged-content detection.
- Attachment and project deletion.
- Prevention of outdated or deleted content reappearing.
- Selected attachment filtering.
- Project isolation.
- Retrieval fallback when the document service is unavailable.

Confirm that project context is stored and retrieved using project identity, not uploader identity.

Confirm that authorized members receive the same project knowledge wherever existing permissions allow.

Do not broaden project chat permissions or expose existing private conversation histories. The project-access changes are a separate work item.

## 4. Validate Layer 3 — Codebase context

Use an isolated brownfield project with an approved test repository.

Validate the existing Understand functionality:

- Repository analysis.
- Codebase overview.
- Published overview being indexed through the precedent material flow.
- Retrieval of the published overview.
- Republishing updated analysis without retaining outdated indexed content.
- Codebase context reaching the relevant document generation and build workflows.
- Prevention of duplicate Understand context in build briefs.

For the standalone Understand MCP, rerun its existing 72 tests independently.

Do not integrate the new MCP server into SuperChat or coding agents yet. Project-level authorization and portal-project connectivity remain pending alignment.

Do not rebuild functionality already available in the DLC0 context engine.

## 5. Validate the Context Manager

This is the primary focus of this task.

Compare the behavior with CONTEXT_MANAGER_ENABLED=false and CONTEXT_MANAGER_ENABLED=true.

Test the following workflows:

- SuperChat.
- Project chat.
- BRD generation.
- PRD generation.
- Design generation.
- Technical specification generation.
- Requirement and feature document generation.
- Coding agent build brief preparation.

For the same project and task, compare the allocations for:

- General user.
- Project manager.
- Developer.
- Security reviewer.

Verify that:

- Project managers receive more relevant business and project documentation.
- Developers receive more relevant codebase and technical context where available.
- Security reviewers receive appropriate security and technical information.
- Greenfield projects do not allocate space to nonexistent codebase information.
- Unused space is redistributed among eligible sources.
- Personal memory is never included in shared project artifacts or coding agent build briefs.
- Mandatory requirements and system instructions are preserved.
- Duplicate information is excluded.
- Oversized requests are handled explicitly.
- Tool results and continuation rounds stay within the estimated request budget wherever the RequestGuard is integrated.
- Disabling the feature restores existing behavior.

Verify the configured 32,000-token chat cap, 64,000-token generation cap and 40,000-character build brief limit.

Check the actual model context windows and output limits through the existing gateway configuration or approved model metadata.

Do not assume every model supports 128,000 tokens. If the actual limits cannot be verified, report that and keep the feature disabled by default.

## 6. Performance and quality validation

Compare the legacy and Context Manager paths using identical inputs wherever possible.

Capture:

- Memory retrieval latency.
- Project document retrieval latency.
- Codebase context retrieval latency.
- Context Manager processing time.
- Total context preparation time.
- Estimated input tokens.
- Actual input tokens reported by the gateway, where available.
- Context allocation and usage by source.
- Time to first token.
- Total LLM response time.
- Answer and generated-document quality.

Check whether the managed prompts are unnecessarily larger than the legacy prompts.

Include tests with small and large documents, multiple documents and concurrent requests.

Clearly distinguish local processing measurements from actual network and LLM latency.

Do not claim exact token enforcement when using estimated token counts.

## 7. Validate against Lyra dev where possible

We previously confirmed that the memory service and project document APIs are deployed and accessible from the Lyra backend.

However, my UI testing was blocked because my account did not have application-code membership.

If authorized access is available, use an isolated synthetic project to validate the actual browser-to-backend-to-memory-service-to-LLM flow.

If access is still blocked:

- Do not bypass authentication or modify membership.
- Continue with isolated local integration tests.
- Use the existing approved local gateway configuration for limited synthetic LLM tests where available.
- Give me exact manual UI testing steps for when my access is available.

Do not interrupt shared dev services to test failure scenarios. Simulate failures locally.

Also verify whether the previously identified GitOps and Vault configuration mismatch still exists. Report it separately without making deployment changes.

## 8. Regression testing and PR readiness

Rerun the relevant portal and memory service test suites.

Investigate failures sufficiently to distinguish:

- Existing base-branch failures.
- Environment-dependent failures.
- Actual regressions introduced by our changes.

Verify that tests do not depend on unrelated local environment settings or accidentally use real credentials.

Fix genuine regressions within our implementation scope. Do not expand into unrelated portal features.

Review the final changes for unnecessary files, sensitive information, duplicate logic and local configuration changes.

Keep CONTEXT_MANAGER_ENABLED=false by default.

Prepare a concise PR title and description for the Context Manager branch, including test evidence, feature flags, limitations and deployment requirements.

Keep Understand MCP separate. Recommend whether it should remain a local reference implementation or be submitted as a separate draft PR, considering the existing DLC0 MCP implementation.

## 9. Final consolidated report

Return the report directly in the conversation, covering:

- Current repository, branch and PR status.
- Layer 1, Layer 2 and Layer 3 validation results.
- Context Manager validation results.
- Persona allocation examples.
- Before-and-after performance and token usage.
- Real tests versus simulated tests.
- Bugs discovered and fixed.
- Remaining blockers and limitations.
- Local commit IDs.
- PR readiness.
- Exact steps for manual Lyra UI testing.
- Recommended next steps.

Do not create additional report files.

Do not work on Layer 4, port changes into DLC0, introduce new authentication mechanisms, change database schemas or modify GitOps and Vault.

Commit any necessary fixes locally.

Do not push, merge or deploy without my approval.
