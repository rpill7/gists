
Validate Shared Project Context and Memory Isolation

Following the latest architecture discussion with Sandeep, we need to confirm that our memory implementation follows these principles:

* Personal memory is private to each authenticated user.
* Project context is shared across authorized members of the same project.
* Codebase context is shared across authorized project members.
* Agent execution memory will eventually be scoped to the project and execution session.

Review the existing implementation in lra0-portal and lra0-mem0-service, including the merged personal memory and precedent material PRs.

1. Verify storage separation

Confirm that personal memory is associated with the authenticated user and precedent material is associated with project_id and attachment_id rather than the uploading user’s identity.

Verify that project document retrieval is not unintentionally filtered by the uploading user.

2. Verify shared project access

Create an isolated synthetic test project with:

* User A as owner.
* User B as editor.
* User C as viewer.
* User D as a non-member.

Have User A upload and index a synthetic project document.

Verify that authorized project members can retrieve the same document information while User D cannot.

Test project chat, document retrieval, requirements generation and published Understand artifacts separately.

3. Review existing permission gaps

Previous investigations indicated that project chat is owner-only, while other project operations use membership checks.

Confirm the current behavior from the latest code.

Identify the minimum changes required to allow authorized project members to consume shared project knowledge.

Keep read permissions separate from permissions to upload, delete, publish, generate artifacts or initiate builds.

Do not broadly increase user permissions.

4. Verify personal memory remains private

Ensure that users sharing the same project cannot retrieve each other’s personal memories.

Verify that personal memories and shared project documents remain separate.

5. Report findings

Provide:

* Current storage and identifier structure.
* Existing project access behavior.
* Results for owners, editors, viewers and non-members.
* Any functionality that prevents shared project knowledge from being consumed.
* Minimum recommended permission changes.
* Relevant files and tests.
* Implications for the DLC0 migration.

This is primarily a validation task.

Do not redesign the memory service, change database schemas, modify Understand internals or implement a context manager yet.

Do not modify the active DLC0 personal memory branch.

Report the findings before making permission changes.


---


Task — Port Memory Integration from LRA0 Portal to DLC0 Portal

We have successfully implemented personal memory, precedent material indexing and retrieval, and integration with the existing Understand functionality in our internal LRA0 portal.

We now need to bring these capabilities into the enterprise DLC0 portal.

The enterprise portal has evolved significantly and now has a new backend architecture involving Temporal, a control plane, orchestration and microVM execution.

The objective is to replicate the functionality we have already built while respecting the latest DLC0 architecture.

We have an aggressive delivery timeline and want to complete the integration today wherever feasible.

1. Repositories and reference implementation

Reference repositories:

* ~/Developer/lra0-portal
* ~/Developer/lra0-mem0-service

Target repository:

* ~/Developer/dlc0-portal

Verify the actual repository paths, Git remotes, current branches and latest development branches.

The following PRs contain our reference implementation:

LRA0 Portal

* PR #51 — SuperChat personal memory.
* Branch: feat/superchat-memory-integration.
* PR #55 — Precedent material indexing, retrieval and Understand Publish integration.
* Branch: feat/precedent-material-indexing.

LRA0 Memory Service

* PR #15 — PostgreSQL migration and history persistence.
* PR #17 — Precedent material indexing and retrieval APIs.
* Branch: feat/project-docs-indexing.

Review the complete changes from these PRs, including their tests, configuration and documentation.

Ignore the older memory service PR #16 authentication changes. They are outside our current migration scope.

Do not assume the reference PRs are already merged into the default branches. Inspect their actual commits and diffs.

The memory service itself will be migrated separately. Do not duplicate its implementation inside the portal.

2. Understand the latest DLC0 architecture

Before modifying anything, review the latest enterprise portal implementation.

Identify:

* Frontend and backend architecture.
* SuperChat request and response flow.
* Authentication and authenticated user identity.
* Existing memory-related functionality.
* Existing service clients.
* How requests are submitted to Temporal.
* How the control plane and orchestrator receive requests.
* How model routing is handled.
* How agents receive their initial context.
* How project documents and attachments are managed.
* How requirements, design and coding workflows are initiated.
* How Understand is currently integrated.

During today’s demo, the enterprise team confirmed that the new backend is running in dev, with Temporal managing workflows and a pool of microVMs available for execution.

Memory and RouterX integration are still being connected.

Determine the appropriate integration points based on the actual latest code.

Do not assume that the LRA0 portal’s direct LLM integration still applies to DLC0.

If relevant functionality resides in another repository, identify the repository and the interface required.

Do not invent downstream API contracts.

3. Identify existing functionality and gaps

Compare the LRA0 reference implementation with the latest DLC0 code.

For each memory capability, determine:

* Whether it already exists in DLC0.
* Whether it is partially implemented.
* Whether it needs to be adapted from LRA0.
* Which files need to change.
* Whether the changes overlap with work being done by other developers.

Reuse existing DLC0 functionality wherever possible.

Do not overwrite newer enterprise features or copy the entire LRA0 portal.

4. Port Layer 1 — SuperChat personal memory

Implement equivalent personal memory functionality in DLC0.

The expected behavior is:

1. The user submits a chat message.
2. The backend identifies the authenticated user.
3. Relevant personal memories are automatically retrieved from the memory service.
4. Retrieved memories are included as additional context before the model or agent processes the request.
5. The user receives the response.
6. Useful user information is submitted to Mem0 in the background.

The user should not have to explicitly invoke a memory tool.

Preserve the behavior implemented in LRA0:

* Stable memory identifier derived from authenticated user identity.
* Personal memory across different conversations.
* Automatic memory retrieval.
* Asynchronous memory storage.
* Duplicate memory filtering before adding memories to the prompt.
* Configurable relative relevance cutoff, currently 0.45.
* Maximum memory retrieval limits.
* Configurable search and write timeouts.
* Guest behavior.
* User isolation.
* Graceful handling of memory service failures.
* Existing conversation history.

Adapt the integration to the new Temporal-based architecture.

Determine whether memory retrieval and storage should occur in the portal backend, workflow activities or another existing backend component.

Prefer the simplest existing integration point that supports the required behavior.

Do not place external network calls directly inside deterministic Temporal workflow code. Use the existing supported activity or service integration patterns if Temporal is involved.

Ensure memory writing does not delay the user-facing chat response.

Do not redesign existing authentication, conversation management, model selection or MCP functionality.

Keep all memory service credentials on the backend.

5. Port Layer 2 — Precedent material memory

Implement the equivalent project document indexing and retrieval functionality from LRA0 PR #55.

Reuse the existing memory service project document APIs.

Required capabilities:

Document indexing

* Automatically index extracted text when a project document is uploaded.
* Associate indexed content with the correct project and attachment IDs.
* Re-index changed documents.
* Avoid unnecessary indexing of unchanged documents.
* Remove indexed content when documents or projects are deleted.
* Prevent outdated or deleted content from becoming searchable again.
* Maintain indexing status and failure visibility.
* Support reconciliation and backfill of existing attachments.

Reuse DLC0’s existing document extraction and storage functionality.

Do not introduce another document parser, embedding client or vector database.

Document retrieval

Automatically retrieve relevant project document sections when needed during:

* Project chat.
* BRD generation.
* PRD generation.
* Design generation.
* Technical specification generation.
* Requirements and OKF generation, where applicable.
* Feature generation.
* Coding and security agent workflows.

Identify the actual equivalent workflows in DLC0 rather than assuming the LRA0 routes still exist.

Preserve source references, document names, project IDs and document versions.

Support optional document selection.

Preserve the following selection behavior:

* Omitted selection means all eligible project documents.
* Empty selection means no documents.
* Explicit selection means only the selected authorized documents.

Ensure outdated or deleted indexed content is excluded.

Preserve safe fallback behavior using current authorized attachment content when appropriate.

Respect existing context and prompt size limits.

For comprehensive requirements generation, ensure sufficient coverage across the relevant documents rather than relying blindly on a small number of search results.

6. Integrate precedent material with the new agent execution flow

The LRA0 implementation retrieves relevant document excerpts before submitting coding agent build instructions.

Review how the new DLC0 backend passes context into Temporal, the orchestrator and agents running in microVMs.

Identify the correct place to include precedent material in the execution context.

Reuse the existing request and context structures wherever possible.

Do not modify the orchestrator, control plane or agent harness unnecessarily.

If a downstream change is required, document the exact interface and repository dependency.

Do not expose the memory service directly to microVMs using unrestricted shared credentials.

Distinguish between successfully preparing agent context and validating actual agent execution.

7. Layer 3 — Understand integration

We are leveraging the existing Understand functionality rather than rebuilding it.

In LRA0, Understand’s Publish functionality saves the generated codebase overview as a project attachment.

We added a small integration so that these published artifacts are automatically indexed using the same precedent material processing flow.

Review the latest DLC0 Understand implementation and determine how to replicate this behavior.

Where applicable:

* Index published Understand artifacts.
* Associate them with the appropriate project.
* Re-index updated artifacts.
* Make the generated documentation available through project document retrieval.
* Avoid duplicating Understand context already provided to an agent.

Ryan is already working on Understand.

Do not duplicate or interfere with his work around:

* Codebase analysis.
* Relationship graph generation.
* Understand persistence.
* Codebase refresh.
* GitHub integration.
* Agent integration.

Identify and document any overlap or dependencies.

Do not rebuild Understand.

8. Configuration and authentication

Follow the existing DLC0 configuration and authentication patterns.

Reuse the existing memory service API contracts and introduce only necessary configuration.

Review settings such as:

* MEM0_ENABLED
* MEM0_URL
* MEM0_API_KEY
* MEM0_TIMEOUT
* MUSE_MEMORY_ENABLED
* MUSE_MEMORY_SEARCH_TIMEOUT
* MUSE_MEMORY_MIN_RELATIVE_SCORE
* PROJECT_DOCS_ENABLED
* PROJECT_DOCS_URL
* PROJECT_DOCS_API_KEY
* PROJECT_DOCS_SEARCH_TIMEOUT
* PROJECT_DOCS_INDEX_TIMEOUT

These are reference configuration names. Adapt them to the existing DLC0 conventions rather than introducing duplicate settings.

Keep personal memory and precedent material independently configurable.

Keep non-sensitive application defaults in the existing configuration module.

Keep sensitive information in Vault or the approved secrets management mechanism.

Ensure that:

* Memory identifiers come from validated backend user identity.
* Project access is checked before retrieving or modifying project documents.
* Attachment IDs are validated against the authorized project.
* Unauthorized users cannot access other users’ memories or other projects’ documents.
* API keys are not exposed to the frontend.
* Credentials and memory content are not logged.
* Required API authentication cannot silently become disabled in shared environments.

Do not introduce a new authentication framework unnecessarily.

9. Code quality and minimal changes

The LRA0 PRs are the reference for behavior, not a requirement to reproduce every file exactly.

Follow the existing DLC0 coding patterns.

* Reuse common HTTP clients.
* Reuse existing configuration.
* Reuse existing project authorization.
* Reuse existing background processing mechanisms.
* Avoid duplicate code.
* Avoid unnecessary dependencies.
* Avoid broad refactoring.

Do not overwrite working DLC0 functionality.

Preserve all existing enterprise features.

Do not change the foundational memory service implementation, PostgreSQL tables, embedding model or indexing strategy.

10. Testing

Port or adapt the relevant tests from LRA0.

Validate:

Personal memory

* Automatic memory storage.
* Automatic retrieval.
* Cross-conversation memory.
* Authenticated user separation.
* Guest behavior.
* Duplicate filtering.
* Asynchronous writes.
* Memory service timeout and failure handling.

Precedent material

* Document upload and indexing.
* Project-specific retrieval.
* Document replacement and deletion.
* Outdated document exclusion.
* Document selection.
* Project authorization.
* Requirements and design context.
* Coding agent context.
* Understand artifact retrieval.

Enterprise architecture

* Existing chat functionality.
* Existing Temporal workflow behavior.
* Existing orchestration functionality.
* Existing model routing.
* Existing project creation and document generation.

Use synthetic test data.

Where possible, run integration tests against the actual memory service.

Clearly distinguish unit tests, mocked integration tests, live LLM tests and actual microVM execution tests.

Do not claim end-to-end execution has been validated if only the request payload was tested.

11. Branches and PRs

Create separate feature branches from the appropriate latest DLC0 base branch.

Prefer separate PRs for:

1. SuperChat personal memory integration.
2. Precedent material and Understand Publish integration.

If the new backend requires a shared foundational change, document how the PRs depend on each other.

Keep changes independently reviewable wherever practical.

Do not modify the main or shared development branch directly.

Do not merge or deploy anything.

First complete local implementation and testing. Prepare the PRs for review and report the proposed target branches.

12. Out of scope

Do not implement:

* Layer 4 working session and checkpoint memory.
* Understand redesign.
* New graph databases.
* Data Studio.
* Jira, Confluence or Notetaker connectors that do not already exist.
* Historical chat UI redesign.
* Unrelated portal functionality.
* New orchestration infrastructure.

13. Expected deliverables

At the end, provide:

1. Differences between the LRA0 and DLC0 architectures.
2. Memory functionality already present in DLC0.
3. Missing functionality.
4. Integration points selected and reasoning.
5. Files added or modified.
6. Personal memory functionality ported.
7. Precedent material functionality ported.
8. Understand compatibility.
9. Required configuration and secrets.
10. Downstream dependencies.
11. Test results.
12. Feature branches and commit IDs.
13. PR summaries.
14. Remaining blockers and estimated effort.

Given the delivery deadline, prioritize personal memory first, followed by precedent material and Understand integration.

Begin with a concise comparison of the two codebases and the proposed implementation approach. Then proceed with straightforward changes that are supported by the existing architecture.

If significant architectural changes or unavailable downstream repositories prevent implementation, report those specific blockers rather than inventing functionality.

The goal is to bring our existing working memory capabilities into DLC0 with minimal changes and without interfering with the enterprise team’s ongoing development.


---- 




"Yeah, that sounds good. The underlying memory service is ready. We've completed the personal memory integration, precedent material indexing and retrieval, and integration with the existing Understand functionality on our side.

The PRs are raised, and we've completed local integration and performance testing.

My focus today is wiring those capabilities into the new DLC0 backend. I'll connect with Jay and Raju to make sure we're integrating at the right points, and the goal is to get this working together today."

**If they ask about Understand:**

"I've already connected with Ryan. We're leveraging the existing Understand functionality rather than rebuilding it. Whenever Understand publishes a codebase overview, we index it alongside other project reference material so agents can retrieve that information when needed."

**If they ask about agent execution memory:**

"I've completed the initial investigation. Now that we've seen the new Temporal-based backend, I want to understand what execution information is already being captured before building the checkpoint and session memory functionality."


----

You can explain it layer by layer in simple words, focusing on what we've built and what's remaining.

**Layer 1 — SuperChat Personal Memory**

"We've built a centralized memory service using Mem0, backed by PostgreSQL. We've integrated it directly into the conversational flow, so users don't have to explicitly ask the system to remember something or invoke an MCP tool.

It automatically remembers user preferences, personal context and useful information across different conversations. Memory retrieval happens before the LLM responds, and memory storage happens asynchronously in the background."

**Layer 2 — Precedent Material Memory**

"We've built a document indexing and retrieval capability within the same memory service.

Whenever a document is uploaded to a project, we automatically break it into smaller sections, generate embeddings through Lumina and store them in PostgreSQL against the project ID.

When someone is generating requirements, designs, technical specifications or preparing instructions for coding agents, we retrieve the relevant information from those documents rather than passing the entire document to the LLM."

**Layer 3 — Codebase Understanding**

"For Understand, we're leveraging the existing implementation rather than rebuilding it. I've tested the structural analysis locally and identified that Understand already has a Publish functionality that saves the generated codebase overview as a project attachment.

We've built on top of that by automatically indexing those published artifacts through the same precedent material flow, making them searchable and available to the agents.

I've also connected with Ryan to ensure we're not duplicating his work around Understand persistence, refresh and agent integration."

**Layer 4 — Working Session and Execution Memory**

"I've completed the initial investigation into how agents manage sessions and share execution context. The implementation is still pending. Given the new Temporal-based backend, we should leverage whatever execution information is already being captured before building additional checkpoint and session memory functionality."

**What's remaining?**

"The core implementation for personal memory and precedent material is complete on the LRA0 side, and the PRs are raised. We've also completed local integration, regression and performance testing.

My immediate focus today is porting these changes to DLC0, integrating with the new backend and validating the complete flow with the actual LLM and agents."

### **If someone asks for a quick distinction between the four layers**

| Layer                     | What it helps the AI understand                                     |
| ------------------------- | ------------------------------------------------------------------- |
| **1. Personal memory**    | Who am I working with?                                              |
| **2. Precedent material** | What are the requirements and reference materials for this project? |
| **3. Understand**         | How does the existing codebase work?                                |
| **4. Execution memory**   | What have the previous agents done, and where should I continue?    |

### **Performance numbers, if asked**

- Personal memory write: **2.67 seconds**, asynchronously.
- Personal memory retrieval: **230 milliseconds**.
- Precedent material retrieval: **228–248 milliseconds**.
- Large document indexing (200,000 characters): **6.8–8.1 seconds**.
- Concurrent personal memory and document indexing: no significant performance degradation observed in our local test.

These are local benchmarks, not production measurements.

**The key message is that we've built Layers 1 and 2, leveraged and extended the existing Layer 3 capability, and investigated Layer 4. Our priority now is integrating everything with the new enterprise backend rather than rebuilding existing capabilities.**
