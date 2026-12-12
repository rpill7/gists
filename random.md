# Task 1 — Lyra Project Context End-to-End Validation

We have already implemented personal memory, precedent material indexing and retrieval, and integration with the existing Understand Publish functionality.

Our development direction is to build and validate these capabilities in Lyra first, then port the validated functionality into DLC0.

The immediate objective is to validate project context through the actual Lyra UI before building additional functionality.

## 1. Review the current setup

Review the latest available code and deployment configuration for:

- lra0-portal
- lra0-mem0-service
- lra0-gitops

Verify the current branches, merged PRs, deployed image versions and feature configurations.

Determine whether the deployed Lyra portal is connected to the correct memory service and whether project document indexing and retrieval are enabled.

Verify the service connectivity, authentication and PostgreSQL connectivity without exposing credentials.

Use the existing approved development environment or run the application locally if necessary.

## 2. Prepare a synthetic test project

Create an isolated test project called Client Prospector — Memory Test.

Prepare three realistic synthetic documents:

- Business Requirements.pdf
- Security Guidelines.docx
- Technical Specifications.txt

Include distinct requirements in each document so that we can verify where the answers originate.

Include a longer document containing an important requirement near the end, so we can verify that retrieval is not simply reading the beginning of the document.

Do not use confidential business documents.

## 3. Validate the complete UI journey

Test the following using the actual browser and portal wherever possible:

- Create the project.
- Upload the documents through the Precedent Material panel.
- Verify text extraction.
- Verify automatic indexing.
- Confirm that the indexed content exists in PostgreSQL against the correct project and attachment IDs.
- Ask project-specific questions through project chat.
- Generate a BRD, PRD, design and technical specification.
- Verify that relevant document excerpts are included in the LLM context.
- Verify that the actual LLM response correctly reflects the uploaded documents.

Also test an unrelated question to ensure irrelevant project information is not unnecessarily included.

If indexing status is not visible in the UI, use the existing authorized status API.

## 4. Validate document lifecycle

Test:

- Uploading a new document.
- Submitting unchanged content.
- Replacing or updating a document where supported.
- Retrieving updated information.
- Deleting a document.
- Confirming deleted and outdated information is no longer retrieved.
- Memory service failure and timeout behavior.

Distinguish actual vector retrieval from fallback behavior.

## 5. Validate project sharing and privacy

Confirm that documents remain associated with the project rather than the uploading user.

Where possible, test with multiple authenticated project members and a non-member.

Verify that personal memory and project context remain separate.

We already know about the existing owner-only project chat restriction and viewer permission gaps. Do not change these permissions or implement a database migration as part of this task.

Report any limitations caused by the existing portal permissions.

## 6. Investigate context preparation for our next task

Our next major capability is a Context Manager that sits above the memory layers.

Review how the current Lyra implementation prepares context for:

- SuperChat.
- Project chat.
- BRD and PRD generation.
- Technical specification and design generation.
- Coding agents.
- Understand.

Identify where the following information is assembled:

- Personal memory.
- Project document excerpts.
- Codebase information.
- Conversation history.
- System instructions.
- MCP tools and tool responses.

Identify the existing character or token limits and where a common Context Manager could be introduced without duplicating existing functionality.

The future manager should support configurable allocations based on persona and task. For example, a developer may need more code context, while a project manager may need more project documentation.

These percentages are not finalized.

Layer 4 execution memory is deferred and must not be a dependency.

Also identify the existing Understand graph-query APIs and tools that we could reuse when exposing Understand through MCP.

Do not implement the Context Manager or Understand MCP yet. We will handle those in separate tasks.

## 7. Performance measurements

Capture:

- Document extraction time.
- Document indexing time.
- Document retrieval time.
- Context preparation time.
- Actual LLM response time.
- Total prompt size, including retrieved information.
- Any impact on personal memory performance.

Reuse our existing timing and logging mechanisms.

Do not log document content, personal memories or credentials.

## 8. Final deliverables

Provide:

- Current deployment and configuration status.
- Exact steps for me to reproduce the tests through the Lyra UI.
- Synthetic test documents and sample questions.
- Actual test results.
- Screenshots or evidence where available.
- PostgreSQL storage and retrieval verification.
- Existing defects or missing functionality.
- Performance measurements.
- Recommended integration point for the Context Manager.
- Existing Understand APIs and MCP integration opportunities.
- Recommended next steps.

Clearly distinguish tests using real services and actual model responses from tests using simulated services.

If you cannot access the browser, authenticated session or actual LLM, provide the exact manual steps for me to perform those tests.

Do not introduce broad code changes, modify production data, change database schemas, push, merge or deploy anything without approval.

Do not work on DLC0, Layer 4 or unrelated functionality.

Stop after completing the validation and investigation.
