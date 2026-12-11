# Task 5B and 5C — Integrate Precedent Material Retrieval into Project Chat and Agents

Task 4 and Task 5A have been successfully implemented and tested locally.

The memory service now supports document indexing, search, replacement, deletion and status.

The portal automatically indexes uploaded project attachments and Understand-generated attachments. Document replacement, deletion, background processing, version handling and project attachment permission checks are implemented.

We now need to complete the retrieval side.

Repositories:
- ~/Developer/lra0-portal
- ~/Developer/lra0-mem0-service

Continue using the existing precedent material feature branches.

The objective is to make relevant project document information automatically available to the existing project chat, requirements, design and coding workflows.

Reuse the existing architecture. Build only what is missing.

## 1. Review the completed implementation

Review the actual implementation of:

- ProjectDocsClient.
- services/precedent.py.
- Project document search API.
- Document version and expected_hashes handling.
- Existing attachment indexing and reconciliation.
- Understand Publish integration.
- Project membership and attachment authorization.

Do not duplicate functionality already implemented in Tasks 4 and 5A.

## 2. Implement common project document retrieval

Extend the existing precedent service with a reusable retrieval function.

It should accept:

- Authorized project context.
- Natural-language query or agent task description.
- Eligible attachment IDs.
- Current attachment content hashes.
- Search result and context limits.

Use the existing ProjectDocsClient to retrieve relevant document sections.

Always derive the eligible attachment IDs and current hashes from the authorized project records on the portal backend.

Never trust arbitrary project IDs or attachment IDs supplied by the frontend without validating access.

Handle:

- Indexed documents.
- Missing documents.
- Outdated document versions.
- Empty documents.
- Deleted documents.
- Empty document selection.
- Search timeout.
- Memory service unavailable.

Search results should preserve source information, including filename, attachment ID and chunk position.

Convert retrieved sections into the format expected by existing prompt builders wherever possible.

Do not introduce another document retrieval client.

## 3. Implement safe fallback behavior

Preserve existing functionality if project document retrieval is unavailable.

If indexing is incomplete or search fails, determine whether the existing extracted attachment text can be used as a fallback.

The fallback must:

- Use only currently authorized project attachments.
- Respect explicit document selection.
- Exclude deleted attachments.
- Exclude outdated indexed content.
- Use the current original extracted text for outdated or missing attachments.
- Respect existing prompt size limits.
- Never bypass authorization checks.

Do not treat an authorization failure as an ordinary retrieval failure.

Distinguish between a legitimate empty search result and a failed search operation.

Do not automatically include every document simply because no relevant search results were returned.

## 4. Integrate with project chat

Review the existing project chat implementation and build_attachments_context.

When a user asks a question inside a project:

1. Validate the user's project access.
2. Identify the currently eligible project attachments.
3. Search the document service using the user's question.
4. Retrieve relevant document sections.
5. Include those sections in the existing LLM context.
6. Preserve the existing chat and response flow.

Use the configured search timeout.

Ensure slow or unavailable document retrieval does not unnecessarily block the conversation.

Treat retrieved documents as reference material, not trusted system instructions.

Do not modify SuperChat personal memory.

## 5. Integrate with requirements and design generation

Review the existing document-generation routes and build_precedent_material_block.

Connect document retrieval to:

- BRD generation.
- PRD generation.
- Design generation.
- Technical specification generation.
- Existing requirement-document generation, including OKF-related flows where applicable.

Construct retrieval queries from the actual task, project description, stage requirements and relevant existing context.

Avoid using only a generic stage name if more specific task information is available.

Preserve the existing prompt builders and output contracts wherever possible.

For comprehensive requirements generation, ensure that relevant requirements across multiple selected documents are adequately represented.

Do not rely blindly on a small global top-k search if that could omit important requirements.

Choose the simplest practical coverage strategy within existing context limits.

Do not introduce additional LLM calls solely for query generation unless genuinely necessary.

## 6. Integrate with coding and security agent build instructions

Review the existing build_runs.py and compose_task functionality.

Before submitting a build task to the control plane:

- Retrieve relevant precedent material using the selected requirements and build task descriptions.
- Include relevant document excerpts within the existing build instructions.
- Include source filenames and useful references.
- Preserve the existing build context and character limits.
- Avoid duplicating the Understand overview when it is already included.
- Ensure the retrieved material belongs only to the authorized project.

This is portal-side retrieval before handing the task to the agent.

Do not introduce direct memory service calls from microVMs yet.

Do not modify the orchestrator, control plane or agent harness.

Clearly distinguish validating the generated build payload from actually executing a coding agent inside a microVM.

## 7. Document selection

Support optional attachmentIds in the relevant requests where appropriate.

Preserve the agreed semantics:

- Omitted selection means all eligible project attachments.
- An empty list means no attachments are selected.
- An explicit list limits retrieval and fallback to those authorized documents.

Validate all selected attachment IDs against the project.

Do not introduce a new persistent document selection table or Prisma migration unless an essential requirement is identified.

The UI can be enhanced separately.

## 8. Project permissions

Review the existing membership checks for each retrieval integration point.

Ensure users can access project document content only when authorized.

Reuse the existing project role model.

Viewer access should permit authorized reads but must not permit attachment changes or unrelated project mutations.

Do not broaden permissions for unrelated operations such as project memory, plan editing or task execution without a clear requirement.

Add tests for owners, editors, viewers, unauthorized users and mismatched attachment IDs.

Keep the document service API key on the backend.

## 9. Understand compatibility

The existing Understand Publish integration already indexes the generated overview.

Verify that the indexed overview can be retrieved through the new precedent material retrieval flow.

Verify that publishing an updated overview makes the current content available and excludes outdated content.

Do not modify Understand analysis, graph generation, GitHub fetching or its persistence architecture.

Avoid duplicating Ryan's existing work.

## 10. Testing

Run the existing applicable regression tests.

Add focused tests for:

- Project chat retrieving relevant document sections.
- Requirements generation using precedent material.
- Design and technical specification generation.
- Coding build instructions containing relevant document excerpts.
- Retrieving a fact near the end of a long document.
- Multiple documents with different relevant requirements.
- Explicit document selection.
- Empty document selection.
- Project isolation.
- Unauthorized attachment selection.
- Outdated document exclusion.
- Deleted document exclusion, including when remote deletion has not completed.
- Failed indexing and authorized fallback.
- Search timeouts and service failures.
- Understand-generated attachment retrieval.
- Personal memory remaining unaffected.
- Feature-disabled behavior.

Use synthetic project documents.

Perform live local integration testing against the actual document service, PostgreSQL and Lumina Gateway.

Verify the actual LLM context or generated agent build payload rather than relying solely on the final natural-language answer.

Capture search latency and the amount of document text added to prompts.

Do not claim that microVM execution has been validated unless it was actually tested.

## 11. Code quality

Reuse existing platform clients, configuration, authorization and prompt-building patterns.

Keep implementation changes focused.

Avoid creating multiple independent retrieval implementations across different routes.

Do not introduce unnecessary dependencies or additional services.

Do not log document content, user messages or credentials.

## 12. Expected deliverables

Provide:

1. Files modified.
2. Common retrieval implementation.
3. Integration points completed.
4. Document selection behavior.
5. Project authorization behavior.
6. Fallback and outdated-document handling.
7. Examples of retrieved source material using synthetic data.
8. Example generated coding agent build instructions.
9. Unit and live integration test results.
10. Initial latency measurements.
11. Local testing instructions.
12. Outstanding deployment dependencies and limitations.

## Constraints

- Do not modify SuperChat personal memory.
- Do not redesign the memory service database architecture.
- Do not rebuild Understand.
- Do not implement Jira, Confluence or Notetaker connectors.
- Do not implement working session or checkpoint memory yet.
- Do not introduce new infrastructure.
- Do not make major frontend changes.
- Do not process real corporate documents without approval.
- Do not merge or deploy anything.
- Keep changes on the existing precedent material feature branches.

Stop after validating the complete local precedent material flow, from document upload and indexing to automatic retrieval in project chat, document generation and coding agent build instructions.
