# Task 1 — Investigate Existing Project Architecture and Precedent Material

We have completed the core SuperChat personal memory implementation using Mem0 and PostgreSQL. The memory service is deployed on Kubernetes, and the portal integration is undergoing final validation.

Our next priority is precedent material memory, which provides agents with knowledge and reference material related to a specific project.

We have a very aggressive delivery timeline, so the objective is to reuse existing functionality wherever possible and build only what is missing.

Repositories currently available:

- ~/Developer/lra0-portal
- ~/Developer/lra0-mem0-service

There may be other relevant repositories in the Developer directory. Identify and review them if necessary.

## 1. Understand existing project architecture

Review how the portal currently handles projects.

Identify:

- How greenfield and brownfield projects are created.
- How project IDs are generated.
- How GitHub repositories are associated with projects.
- How users are associated with projects.
- How project access permissions are enforced.
- Where project information is stored.
- Where project documents and generated artifacts are stored.
- How project context is passed to agents.
- Which backend services are involved.

Explain the complete flow from creating a project to an agent working on that project.

## 2. Investigate existing precedent material functionality

Sandeep previously demonstrated a capability where users can associate reference material with a project and select which material should be used when enhancing or building an application.

Identify all existing functionality related to:

- Precedent material.
- Document uploads.
- PDF, Word, PowerPoint and text files.
- Jira tickets.
- Confluence pages.
- Aiden Notetaker transcripts and summaries.
- Architecture guidelines.
- Business and product requirements.
- Technical specifications.
- Existing project artifacts.
- Selecting or deselecting reference material.

Identify the relevant frontend components, backend endpoints, services and storage mechanisms.

Determine which functionality is fully implemented, partially implemented, mocked or missing.

Do not assume that a visible UI component means the backend functionality is complete.

## 3. Understand document processing and storage

For the existing precedent material functionality, determine:

- Where original documents are stored.
- How text is extracted from documents.
- Whether documents are split into smaller sections.
- Whether embeddings are generated.
- Which embedding model and gateway are used.
- Where embeddings are stored.
- Whether PostgreSQL, pgvector, Mem0 or another storage mechanism is currently used.
- How documents are associated with project IDs.
- Whether document metadata and source references are maintained.
- Whether documents are indexed automatically.

Identify any existing reusable document processing or retrieval services.

## 4. Investigate the existing project memory integration

The portal already had a Mem0Client before we introduced SuperChat personal memory.

Review this existing project memory functionality carefully.

Determine:

- Where the Mem0Client is used for project memory.
- What information is currently sent to Mem0.
- Whether it stores project facts, document content, summaries, agent outputs or other information.
- How project-specific memory identifiers are generated.
- How project memory is retrieved.
- Whether project memory is currently functional.
- Whether this overlaps with the intended precedent material functionality.
- Whether existing project memory should be retained, extended or used alongside a separate document retrieval capability.

Do not modify our existing SuperChat personal memory implementation.

Personal memory and shared project knowledge must remain separate.

## 5. Understand how agents consume project knowledge

Identify how project information is currently made available to:

- Requirements agents.
- Design agents.
- Coding agents.
- Security agents.
- Agents running inside microVMs.

Determine:

- Whether project documents are passed directly into prompts.
- Whether agents retrieve information through an API, MCP server, skills or another mechanism.
- Whether relevant document sections are retrieved automatically.
- Whether the entire document is passed into the LLM context.
- Whether users can select which documents should be used for a particular task.
- Whether the current flow depends on the orchestrator.

Identify the simplest integration point for precedent material retrieval.

## 6. Understand document refresh and lifecycle

Sandeep mentioned that project reference material should remain up to date.

Investigate whether the existing implementation supports:

- Adding new documents.
- Updating existing documents.
- Detecting changes to Jira and Confluence content.
- Tracking document versions.
- Tracking the last indexing timestamp.
- Reindexing only changed documents.
- Avoiding duplicate documents.
- Removing deleted or outdated documents from retrieval.
- Enforcing project and source-level access permissions.

Determine which capabilities already exist and which are missing.

## 7. Investigate the relationship with Understand

Identify how outputs from the existing Understand functionality are associated with a project.

Determine:

- Whether Understand-generated documentation is already treated as precedent material.
- Whether its output is stored separately.
- Whether agents consume these artifacts today.
- Whether project document retrieval and codebase understanding share any existing infrastructure.

Do not rebuild or modify Understand.

We will investigate and run Understand separately in the next task.

## 8. Identify the minimum implementation required

Based on the actual code, recommend the simplest approach to deliver working precedent material memory.

Consider reusing:

- Existing document processing functionality.
- Existing project services.
- Existing PostgreSQL connectivity.
- Existing pgvector infrastructure.
- Existing Lumina Gateway integration.
- Existing API and MCP integration patterns.
- Existing document retrieval functionality.

We already have access to the context_engine PostgreSQL database with pgvector enabled.

Evaluate whether this infrastructure can be reused with appropriately separated project knowledge storage.

Do not assume that Mem0's personal memory extraction process is appropriate for indexing complete project documents.

Do not introduce another vector database or additional infrastructure unless there is a compelling reason.

## 9. Delivery plan and work breakdown

We have a hard delivery deadline tomorrow.

Based on the findings, break the remaining work into small, independently implementable tasks.

For each task, provide:

- What needs to be done.
- What existing functionality can be reused.
- Relevant repository and files.
- Dependencies.
- Estimated implementation effort and assumptions.
- Whether another developer could work on it independently.
- What can realistically be completed for the immediate deadline.
- What should be deferred.

Identify opportunities to divide the work across multiple developers rather than implementing everything sequentially.

## 10. Expected deliverables

Provide a consolidated report containing:

1. Existing project architecture.
2. Existing precedent material functionality.
3. Current document processing and storage flow.
4. Existing project Mem0 integration.
5. How agents currently receive project context.
6. Relationship between precedent material and Understand.
7. Functionality already implemented.
8. Functionality missing or incomplete.
9. Relevant repositories, files, classes and endpoints.
10. Recommended architecture.
11. Proposed implementation steps.
12. Estimated effort and opportunities for parallel development.
13. Blockers, risks and decisions requiring confirmation.

Clearly distinguish between functionality verified in the code, functionality tested successfully and functionality that is only proposed.

## Constraints

- This is a read-only investigation.
- Do not modify existing application code.
- Do not create database tables or change database schemas.
- Do not modify SuperChat personal memory.
- Do not rebuild Understand.
- Do not implement execution or checkpoint memory yet.
- Do not change Helm, Kubernetes or Vault configurations.
- Do not deploy, commit or push anything.
- Do not expose credentials or sensitive project information.
- Do not spend time investigating unrelated UI features.

The objective is to quickly establish what already exists, what is missing, and the minimum work needed to deliver precedent material memory.

Stop after providing the investigation results and proposed implementation plan.

## Immediate Book of Work

- [x] Understand the four memory layers.
- [x] Obtain knowledge transfer from Jacob.
- [x] Discuss architecture with Sandeep and Kulpreet.
- [x] Identify the existing Mem0 implementation.
- [x] Reuse the corporate PostgreSQL client for connectivity testing.
- [x] Validate PostgreSQL connectivity.
- [x] Identify database permissions.
- [x] Identify pgvector provisioning dependency.
- [ ] Obtain approved PostgreSQL database with pgvector.
- [ ] Complete isolated Mem0 PostgreSQL proof of concept.
- [ ] Identify all PVC and SQLite dependencies.
- [ ] Migrate Mem0 to PostgreSQL.
- [ ] Remove unnecessary PVC dependencies after validation.
- [ ] Deploy memory as an independent service.
- [ ] Identify the SuperChat backend integration point.
- [ ] Implement automatic memory search and retrieval.
- [ ] Implement or reuse asynchronous memory-writing operations.
- [ ] Complete end-to-end testing.
- [ ] Evaluate optional graph memory.
- [ ] Create a one-page architecture covering all four memory layers.
- [ ] Start precedent material memory.
- [ ] Design coding agent execution memory.
- [ ] Integrate with the codebase understanding service.

## Outstanding Questions & Dependencies

- Dedicated PostgreSQL provisioning and pgvector availability.
- Final memory service deployment location and DLC0 repository access.
- Approved Lumina credentials.
- Whether SuperChat memory integration belongs in the portal backend or orchestrator.
- Existing conversation history persistence.
- Existing document indexing functionality.
- Existing coding harness session persistence.
- Final ownership and release scope of layers 2, 3 and 4.

## Delivery Expectations

- SuperChat memory is the immediate priority and a blocker for early user testing.
- December 18, 2026: Target deadline for material architectural changes.
- January release: Exact memory-layer scope still needs confirmation.
- Data Studio: Deprioritized until after the initial release.
