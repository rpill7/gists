# Task 3 — Finalize Precedent Material Architecture and API Contract

We have completed both investigations:

- Existing project architecture and precedent material.
- Existing Understand functionality.

Review the findings from both investigations before proceeding.

We have decided to build document indexing and retrieval as a separate capability within the existing lra0-mem0-service repository.

The objective is to reuse our existing infrastructure and deliver the minimum working precedent material functionality without redesigning existing components.

Repositories:

- ~/Developer/lra0-mem0-service
- ~/Developer/lra0-portal

## 1. Finalize the architecture

Review the existing memory service implementation.

Determine how best to introduce project document indexing and retrieval while keeping it completely separate from Mem0 personal memory operations.

Reuse wherever appropriate:

- Existing PostgreSQL client.
- Existing connection pool.
- Existing Lumina embedding client.
- Existing configuration management.
- Existing logging and timing measurements.
- Existing REST API patterns.

Do not introduce another database, embedding service or unnecessary client.

Do not send project document sections through Mem0's LLM-based fact extraction process. Preserve the original extracted text.

Keep the existing personal memory service, REST APIs and MCP tools unchanged.

## 2. Design the minimum database structure

Propose a dedicated project document chunk table, or the minimum number of tables actually required.

Consider the following information:

- Project ID.
- Attachment ID.
- Document filename and source.
- Chunk ID and position.
- Original extracted text.
- Vector embedding.
- Content hash or document version.
- Creation and indexing timestamps.
- Additional metadata where necessary.

Use the existing 1536-dimensional Lumina embedding configuration initially.

Determine appropriate primary keys, unique constraints and indexes.

Ensure the design supports:

- Multiple documents per project.
- Multiple projects.
- Retrieving only authorized project documents.
- Re-indexing a changed document without retaining stale chunks.
- Preventing duplicate records when the same document is submitted again.
- Deleting all chunks associated with an attachment.
- Deleting all indexed material associated with a project.

Do not create separate physical tables for every project.

Do not modify the existing three personal memory tables.

Evaluate whether the existing mem0 schema is appropriate for document storage or whether a separate approved schema is preferable.

## 3. Define the document indexing API

Design a REST API contract supporting the following operations:

- Index or replace a project attachment.
- Search project documents using a natural-language query.
- Delete indexed content associated with an attachment.
- Delete indexed content associated with a project.
- Retrieve indexing status if required.

The indexing API should accept extracted text from the portal, rather than rebuilding the existing PDF and Word extraction functionality.

Define request and response models, example payloads, error responses and required authentication.

Determine the simplest way to make indexing safe to retry.

Ensure replacing an attachment does not leave incomplete or outdated searchable content if embedding generation or database writes fail.

## 4. Define the retrieval behavior

Search must always be scoped to an authorized project.

Support filtering by selected attachment IDs where applicable.

Return relevant document sections with sufficient source information, including:

- Attachment ID.
- Document filename.
- Chunk position.
- Original text.
- Relevance score.
- Relevant source metadata.

Keep chunk size, overlap, search limit and context limits configurable.

Evaluate the existing 800-character chunking and 150-character overlap approach from the AidenX implementation.

Do not assume these values are optimal. Choose a practical starting point that preserves useful paragraphs and requirements without unnecessary complexity.

Use exact vector search initially if appropriate. Add a project ID index and any other indexes justified by the actual query patterns.

Do not blindly reuse SuperChat's relative relevance cutoff for document retrieval.

## 5. Identify portal integration points

Review the actual code and provide the minimum changes required for:

- Automatic indexing when a project attachment is uploaded.
- Re-indexing when an existing attachment is replaced.
- Removing indexed content when an attachment is deleted.
- Backfilling existing project attachments if necessary.
- Searching relevant project material during BRD, PRD, design and technical specification generation.
- Searching relevant project material during project chat.
- Including relevant material in the existing coding agent build instructions.

Reuse the existing functions such as build_precedent_material_block, build_attachments_context and compose_task where appropriate.

Preserve existing character and context limits.

If retrieval fails, determine whether a safe fallback to authorized existing attachment content is appropriate.

The fallback must respect project permissions and document selection.

## 6. Understand integration

Understand already publishes its generated overview into ProjectAttachment.

Determine how the common attachment indexing flow can also handle documents created or replaced through Understand's Publish operation.

Verify whether Publish actually uses the same attachment creation path or writes directly to the database.

Do not assume an upload hook will automatically cover Publish.

If a small integration hook is required, identify it separately.

Do not modify Understand's graph generation, analysis, embeddings, persistence or GitHub integration.

Ryan is working on Understand separately, so avoid duplicating or interfering with his work.

## 7. Security and project permissions

Review the existing project membership and authorization checks.

Define how the portal will verify project access before calling the document retrieval service.

Ensure users cannot retrieve or modify documents belonging to unauthorized projects by supplying a different project ID or attachment ID.

A project ID or shared API key alone is not sufficient to establish user authorization.

For the initial implementation, restrict the document API to trusted backend callers using approved service authentication and network access controls.

Identify the minimum permission corrections required in the portal.

Do not expose the document APIs directly to the frontend or microVMs until an appropriate authorization mechanism exists.

Use approved synthetic documents for testing until project document storage and data classification requirements are confirmed.

## 8. Break implementation into independent tasks

We have a hard deadline tomorrow.

Provide a clear implementation breakdown covering:

A. Memory service: database storage, chunking, embeddings and document APIs.

B. Portal: document indexing on upload, replacement and deletion.

C. Portal: document retrieval in requirements, design, project chat and build instructions.

D. Project authorization and document selection.

E. Understand Publish integration.

F. End-to-end testing.

Identify dependencies, files that need changes and work that can proceed in parallel.

Separate the minimum working functionality from improvements that can be delivered later.

Do not include Jira, Confluence, Notetaker connectors or major UI changes in the initial scope unless existing working functionality can be reused with minimal effort.

## Expected deliverables

Provide:

1. Recommended architecture.
2. Proposed database structure and indexes.
3. Exact API contracts with example requests and responses.
4. Authentication and project authorization approach.
5. Indexing, replacement and deletion behavior.
6. Portal integration points.
7. Understand integration approach.
8. Independent development tasks.
9. Minimum test cases.
10. Outstanding blockers and decisions.

Keep the design practical and focused on what can realistically be delivered.

Do not implement, modify database schemas, deploy, commit or push anything yet.

Stop once the design and API contract are ready for review.
