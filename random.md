# Task 3A — Migrate the actual Mem0 service to PostgreSQL and validate locally

All PostgreSQL connectivity, proof-of-concept, embedding and indexing investigations have been completed successfully.

Review the findings and existing changes in PR #15 before starting.

We have finalized the following decisions:

- Database: context_engine
- Schema: mem0
- Mem0 version: 2.2.1
- Vector storage: PostgreSQL + pgvector
- Embedding model: Existing text-embedding-3-large through Lumina Gateway
- Embedding dimensions: 1536
- HNSW: Disabled
- Search strategy: Exact vector search
- User filtering: B-tree index on the user_id expression used in Mem0's actual SQL queries
- Keyword search: Retain the GIN index created by Mem0
- Graph memory: Disabled
- Telemetry: Disabled

The objective of this task is to migrate the actual Mem0 application to PostgreSQL and get the complete service working locally.

We do not need to inspect or migrate existing Qdrant memories. We are starting with a fresh PostgreSQL memory store.

Deployment will be handled as a separate task.

## 1. Update application configuration

- Review the existing application initialization and configuration.
- Introduce MEM0_VECTOR_STORE as a configurable storage provider.
- Reuse the existing Qdrant configuration as a temporary compatibility option.
- Introduce the pgvector configuration using the validated proof-of-concept implementation.
- Use PGVECTOR_VECTOR_SIZE=1536 for PostgreSQL.
- Keep QDRANT_VECTOR_SIZE=3072 for the existing Qdrant configuration.
- Ensure the embedding dimensions are automatically derived from the selected storage provider.
- Remove unnecessary references to the deprecated LLM_EMBEDDING_DIMS variable.
- Update the example environment configuration where permitted.
- Explicitly select PostgreSQL for local testing.
- Do not silently fall back to Qdrant if PostgreSQL connectivity fails.
- Do not hardcode credentials or commit secrets.

## 2. Implement PostgreSQL connectivity

- Reuse the validated PostgreSQL connection configuration.
- Use the corporate PostgreSQL instance, context_engine database and mem0 schema.
- Use RW credentials for normal application operations.
- Configure the required database search path.
- Use a small, configurable connection pool because PostgreSQL is shared with other applications.
- Add the required PostgreSQL dependencies to the project and dependency lock files.
- Verify dependency compatibility with the application's declared Python version.
- Implement appropriate connection error handling.
- Avoid duplicating existing PostgreSQL client functionality unnecessarily.

## 3. Initialize the permanent memory table

Create a permanent collection/table named memory_store inside the mem0 schema, provided it does not already exist or conflict with another service.

The expected structure is:

- id: UUID primary key
- vector: vector(1536)
- payload: JSONB

Configure Mem0 to:

- Disable HNSW.
- Retain its existing GIN full-text index.
- Create the appropriate B-tree index for user_id filtering.
- Initialize tables and indexes safely across repeated application starts.
- Verify that all database objects are created within the mem0 schema.
- Avoid creating redundant tables or indexes.

Investigate and safely handle Mem0's hardcoded public-schema assumption without unnecessarily modifying the Mem0 library.

Keep initialization and runtime permissions as restricted as possible.

## 4. Retain SQLite temporarily

We have confirmed that SQLite currently stores memory change history and recent input messages used for memory extraction.

For this task:

- Retain the existing SQLite functionality.
- Configure an explicit writable local storage location.
- Verify that memory history and recent message functionality continue working.
- Verify what happens when a fresh application instance starts with an empty local directory.
- Do not silently disable history or message storage.
- Do not implement the PostgreSQL history adapter yet.

Replacing SQLite with PostgreSQL will be handled as a separate task.

## 5. Validate existing REST APIs and MCP tools

Start the actual Mem0 application locally using the PostgreSQL configuration.

Do not limit testing to the standalone proof-of-concept script.

Test all existing REST API endpoints and MCP memory tools, including:

- Add memory.
- Search memory using natural language.
- Retrieve memory.
- List memories.
- Update memory.
- Delete memory.
- Retrieve memory history.
- Existing asynchronous memory operations, if available.

Maintain backward compatibility with the existing API and MCP contracts.

Review how the current service maps agent names to Mem0's user_id.

Determine whether the service can already accept separate authenticated user and agent identifiers.

Document any changes that will be required for SuperChat integration. Do not silently change existing identifier semantics or claim user isolation if the current API cannot distinguish individual users.

## 6. Perform local integration testing

Use synthetic test data only.

Validate the following:

- The actual application starts successfully with PostgreSQL.
- Memory text and embeddings are stored in PostgreSQL.
- Embeddings contain exactly 1536 dimensions.
- Memory search returns the expected results.
- Memory survives application restarts.
- Two local service instances can retrieve the same persisted memories.
- Memory scopes remain isolated.
- Direct retrieval, update and deletion by memory ID enforce the appropriate scope.
- The application handles PostgreSQL connection failures correctly.
- The application handles Lumina Gateway failures correctly.
- Concurrent memory-writing operations behave correctly.
- Existing memory history functionality continues working locally.
- The application operates without requiring Qdrant.
- No persistent vector data is written to the local filesystem.
- No unrelated database schemas or tables are modified.

Run the existing unit tests and add integration tests where needed.

Report tests that cannot be performed or fail. Do not assume functionality is working based only on the earlier proof of concept.

## 7. Review temporary database objects

We previously created four temporary PoC and benchmark tables.

- mem0.poc_memory_store
- mem0.poc_memory_store_1536
- mem0.poc_bench_1536
- mem0.poc_bench_3072

Keep them separate from the permanent application table.

Do not delete them until cleanup is explicitly approved.

Provide the final database inventory showing permanent and temporary tables.

## 8. Constraints

- Do not inspect or migrate existing Qdrant memories.
- Do not modify Kubernetes configurations.
- Do not modify Helm charts.
- Do not modify GitOps configurations.
- Do not modify Vault secrets.
- Do not deploy the application.
- Do not delete the existing Qdrant deployment or PVC.
- Do not implement SuperChat integration.
- Do not implement graph memory.
- Do not implement microVM integration.
- Do not introduce unnecessary infrastructure or refactor unrelated functionality.

## Expected deliverables

At the end, provide:

1. Files modified.
2. Updated application configuration.
3. Required environment variables without secret values.
4. Instructions for starting the service locally.
5. PostgreSQL table structure and indexes.
6. REST API test results.
7. MCP tool test results.
8. Restart and multiple-instance test results.
9. User and agent memory identifier handling.
10. Remaining SQLite dependencies.
11. Any limitations, failed tests or outstanding issues.
12. Confirmation of whether the actual Mem0 service can operate locally with PostgreSQL instead of Qdrant.

Stop after completing and validating the local Mem0 service migration. Do not proceed with deployment.
---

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
