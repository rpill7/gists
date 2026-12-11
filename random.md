# Task 4 — Implement Precedent Material Indexing and Retrieval

The precedent material investigation, Understand investigation, architecture and API contract have been completed.

I approve the proposed direction. Proceed with implementing Task A from your work breakdown.

Repository:
~/Developer/lra0-mem0-service

Create a separate feature branch from the appropriate current base that contains our PostgreSQL migration. Preserve the existing personal memory PR and do not mix unrelated changes into it.

## 1. Approved design decisions

- Extend the existing memory service with project document indexing and retrieval.
- Reuse the existing context_engine PostgreSQL database.
- Use the mem0 schema as the initial configuration, subject to approved use of the database for project documents.
- Keep the schema configurable if appropriate.
- Create a separate project_doc_chunks table.
- Do not modify memory_store, mem0_history or mem0_messages.
- Reuse the existing PostgreSQL client and connection pool.
- Reuse the existing Lumina embedding client and 1536-dimensional embeddings.
- Use a separate PROJECT_DOCS_API_KEY.
- Use a PROJECT_DOCS_ENABLED feature flag, disabled by default.
- Reject document API requests if the required API key is missing or invalid.
- Do not deploy another independent service.

Use synthetic documents only for testing. If approval for creating the new table in the corporate database is unavailable, use an approved isolated test database and report the dependency.

## 2. Implement document storage

Implement the proposed project_doc_chunks table based on the design from Task 3.

Review the actual code before finalizing column definitions, constraints and indexes.

The table should support:

- Project ID.
- Attachment ID.
- Chunk index.
- Document filename.
- Source.
- Original extracted text.
- Character start and end positions.
- Content hash or version.
- Embedding model.
- Vector embedding.
- Metadata.
- Indexed timestamp.

Use the proposed composite primary key of project_id, attachment_id and chunk_idx if appropriate.

Keep storage initialization safe across repeated and concurrent application starts.

Reuse the existing PostgreSQL setup patterns.

Do not create redundant indexes or tables.

If additional storage is necessary for reliable versioning or deletion handling, explain why rather than forcing the entire design into one table.

## 3. Implement document chunking

Implement a simple paragraph-aware document chunker.

Use the following proposed starting configuration:

- Target chunk size: approximately 1000 characters.
- Maximum chunk size: 1400 characters.
- Overlap: approximately 150 characters.

Preserve paragraph and sentence boundaries where practical.

Preserve original text and source positions.

Capture Markdown headings where useful.

Keep these settings configurable through the existing configuration module.

Handle empty documents, short documents, long paragraphs and unusual whitespace correctly.

Do not use an LLM to rewrite, summarize or extract facts from the document.

## 4. Implement embedding generation

Reuse the existing Lumina embedding implementation.

Use the existing batch embedding capability where supported.

Start with a configurable batch size of 32.

Ensure:

- All document embeddings use the same model and dimensions.
- Query embeddings use the same configuration as document embeddings.
- Embedding failures are handled correctly.
- Database transactions are not held open unnecessarily while waiting for gateway calls.
- Embedding concurrency and connection usage remain controlled.
- Existing personal memory operations are not unnecessarily blocked by document indexing.

Do not introduce another embedding client unless the existing implementation genuinely cannot be reused.

## 5. Implement the agreed REST APIs

Implement the API contract proposed in Task 3:

- PUT /project-docs/{project_id}/attachments/{attachment_id}
- POST /project-docs/{project_id}/search
- DELETE /project-docs/{project_id}/attachments/{attachment_id}
- DELETE /project-docs/{project_id}
- GET /project-docs/{project_id}/status

Reuse existing FastAPI patterns, request validation, error handling and logging.

The indexing endpoint should receive extracted text. It should not duplicate the portal's document parsing functionality.

Ensure the feature is independently configurable and that document initialization failures do not prevent personal memory from working.

## 6. Implement safe indexing and replacement

Ensure the following behavior:

- A new attachment is chunked, embedded and indexed.
- Resubmitting identical content does not generate duplicate chunks or unnecessary embeddings.
- Changes to the embedding model, dimensions or chunking settings trigger re-indexing.
- Changes to relevant metadata are handled correctly.
- Updated documents replace previous indexed content atomically.
- Failed replacement does not leave partially indexed documents.
- Deleting an attachment removes only its associated chunks.
- Deleting a project removes only its associated indexed documents.
- Repeated delete requests are safe.

Review concurrency carefully.

A lock during the final database transaction alone may not prevent an older embedding operation from finishing after a newer replacement or deletion.

Define and test how version ordering, concurrent indexing and deletion are handled. An older request must not overwrite a newer document version or recreate deleted content.

If this requires a small adjustment to the API contract, document it explicitly.

A previous successfully indexed version may remain physically stored after a failed replacement, but the retrieval contract must allow the portal to identify and exclude outdated versions.

## 7. Implement project document search

Use project-scoped exact vector search initially.

Support:

- Natural-language query.
- Configurable top_k.
- Optional attachment_ids filtering.
- Optional minimum relevance score.
- Source metadata.
- Missing or outdated attachment reporting.

Preserve the agreed behavior:

- Omitted attachment_ids means all eligible documents within the project.
- An empty attachment_ids list means no documents are selected.
- Search results include attachment ID, filename, chunk index, text, source positions, version or hash, metadata and relevance score.

Do not automatically reuse SuperChat's relative cutoff.

Use practical limits for query size, document size and returned results.

Start with a maximum extracted document size of 200000 characters.

Reject oversized documents explicitly rather than silently discarding content.

Do not introduce HNSW unless testing demonstrates a compelling need.

## 8. Security

Use a dedicated PROJECT_DOCS_API_KEY and constant-time key comparison.

The document APIs must never become publicly accessible merely because a key has not been configured.

Validate project IDs and attachment IDs.

Every search, status and deletion query must be correctly scoped to its project.

Keep document APIs separate from existing personal memory APIs and MCP tools.

Do not expose indexed documents through the existing remember, recall or clear-all-memory functionality.

The portal will perform user and project authorization before calling this service. The document API itself should be restricted to trusted backend callers.

Document the required network access restrictions before deployment.

Never log document text, query content, credentials or API keys.

## 9. Configuration and code quality

Follow the existing application structure.

Reuse:

- config.py.
- Existing database connection management.
- Existing embedding configuration.
- Existing run_blocking functionality.
- Existing performance timing and logging.
- Existing error-handling patterns.

Keep non-sensitive defaults in config.py.

Keep sensitive configuration external and compatible with Vault.

Do not introduce unnecessary classes, abstraction layers or dependencies.

## 10. Testing

Run the existing memory service regression tests and add focused tests for the new functionality.

Validate:

- Chunking and original text preservation.
- Indexing a document.
- Retrieving relevant sections.
- Retrieving information near the end of a long document.
- Identical document resubmission.
- Document replacement.
- Embedding failure during indexing.
- Database failure during replacement.
- Concurrent indexing.
- Concurrent replacement and deletion.
- Prevention of stale content being recreated.
- Attachment filtering.
- Empty attachment selection.
- Project separation.
- Attachment deletion.
- Project deletion.
- Missing or invalid API key.
- Feature-disabled behavior.
- Restart persistence.
- Existing personal memory REST and MCP functionality.

Use at least two synthetic projects with different documents.

Verify that no project document content enters the personal memory tables.

Update the schema inventory test to allow the new approved table when document functionality is enabled, while continuing to detect unexpected tables.

Do not weaken existing test expectations simply to make tests pass.

Measure indexing and retrieval latency on representative synthetic documents.

## 11. Expected deliverables

Provide:

1. Feature branch.
2. Files added and modified.
3. Final database table structure and indexes.
4. Final API contract with example requests and responses.
5. Indexing and replacement behavior.
6. Concurrency and deletion handling.
7. Authentication and configuration requirements.
8. Unit and integration test results.
9. Sanitized example search results.
10. Initial performance measurements.
11. Exact local testing instructions.
12. Outstanding limitations and deployment dependencies.

## Constraints

- Do not modify the portal yet.
- Do not modify SuperChat personal memory.
- Do not modify Mem0 library internals.
- Do not modify Understand.
- Do not implement Jira, Confluence or Notetaker connectors.
- Do not implement working session or checkpoint memory yet.
- Do not introduce another database or service.
- Do not modify actual Vault secrets.
- Do not deploy anything.
- Do not push or merge changes.

Keep the implementation focused and practical given our delivery deadline.

Stop after implementing and validating the precedent material APIs locally so that we can proceed with portal integration.
