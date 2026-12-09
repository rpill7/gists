# Task 3 — Migrate the actual Mem0 service to PostgreSQL

All PostgreSQL proof-of-concept testing, embedding validation, indexing benchmarks and storage investigations have been completed.

We are now ready to migrate the actual Mem0 service from Qdrant to PostgreSQL.

## Final configuration

- Database: context_engine
- Schema: mem0
- Permanent collection/table: memory_store
- Vector provider: pgvector
- Embedding model: existing Lumina text-embedding-3-large model
- Embedding dimensions: 1536
- HNSW: disabled
- B-tree index on user_id using the expression validated in the benchmark
- Retain Mem0's existing GIN full-text index
- Graph memory: disabled
- Telemetry: disabled

IMPORTANT: We do not need to inspect, export, re-embed or migrate any existing Qdrant user memories. We are starting with a fresh PostgreSQL memory store.

## Step 1 — Update application configuration

- Review the completed PostgreSQL proof of concept and final investigation.
- Introduce a configurable vector storage provider, such as MEM0_VECTOR_STORE.
- Support pgvector as the new storage provider.
- Temporarily retain Qdrant as a rollback option.
- Use PGVECTOR_VECTOR_SIZE=1536 for PostgreSQL.
- Keep QDRANT_VECTOR_SIZE=3072 for Qdrant.
- Ensure the embedding model returns the appropriate dimensions for the selected provider.
- Update the environment variable configuration and documentation.
- Remove deprecated configuration where safe.
- Validate configuration at startup and provide clear errors for mismatched dimensions or missing credentials.
- Do not silently fall back to Qdrant if PostgreSQL is unavailable.

## Step 2 — Implement PostgreSQL connectivity

- Reuse the PostgreSQL connectivity settings and existing corporate PostgreSQL client wherever compatible.
- Use Mem0's native pgvector provider rather than creating an unnecessary custom provider.
- Add the required PostgreSQL dependencies to the project.
- Verify compatibility with the Python 3.14 deployment image, since the proof of concept used Python 3.11.
- Reuse the existing approved secrets management mechanism.
- Use RW credentials for normal application execution.
- Keep DBO credentials limited to database setup.
- Configure a small connection pool, initially a maximum of 3 to 5 connections per replica.
- Ensure all database operations use the dedicated mem0 schema.

## Step 3 — Create the permanent memory store

- Create the permanent mem0.memory_store table using the validated Mem0 configuration.
- Use vector(1536).
- Disable HNSW indexing.
- Create the validated B-tree index on user_id.
- Retain the GIN full-text index created by Mem0.
- Ensure database initialization is safe and repeatable.
- Address the hardcoded public schema assumptions identified during the investigation.
- Verify table ownership and permissions.
- Ensure multiple service instances can start without conflicting database initialization.

Do not create unnecessary tables or indexes.

Do not modify other application schemas.

## Step 4 — Handle SQLite temporarily

We have confirmed that SQLite maintains both memory change history and recent input messages used during memory extraction.

For this implementation:

- Retain the existing SQLite functionality temporarily.
- Configure a writable local directory suitable for Kubernetes/OpenShift development deployments.
- Verify that Mem0 can operate without the Qdrant PVC.
- Do not silently disable memory history or recent message functionality.
- Document the limitations of per-pod SQLite storage.
- Do not implement the custom PostgreSQL history manager yet.

We will address PostgreSQL-backed history and message storage as the next separate task.

Temporary SQLite storage is for development validation. Do not assume it is approved for production.

## Step 5 — Update deployment configuration

- Add the PostgreSQL configuration to Helm and Kubernetes deployment settings.
- Configure the required secrets through Vault.
- Verify Lumina Gateway credentials.
- Verify PostgreSQL connectivity from the deployed Kubernetes environment.
- Support running the PostgreSQL-backed Mem0 service without the Qdrant PVC.
- Keep the existing Qdrant deployment and PVC untouched until the new service has been validated.

Do not delete the existing Qdrant data or deployment. No existing memory migration is required.

## Step 6 — Test the actual service

Run tests against the actual Mem0 application rather than only the standalone PoC script.

Validate:

- Application startup.
- REST API functionality.
- MCP memory tools.
- Add, get, search, update and delete operations.
- User and agent memory separation.
- Access controls for retrieval, updates and deletion by memory ID.
- Memory persistence after process and pod restarts.
- Multiple Mem0 instances accessing the same PostgreSQL store.
- Concurrent memory operations.
- PostgreSQL connection failure handling.
- Search performance using the B-tree index.
- Operation without the Qdrant PVC.
- Existing API compatibility.
- Existing asynchronous memory functionality, if present.

Use synthetic data for testing.

## Step 7 — Database cleanup

Prepare the removal of the four known PoC and benchmark tables.

Verify that they contain only test data, have no dependencies and are not being consumed by another service.

Execute cleanup only after explicit approval.

Retain the mem0 schema and permanent memory_store table.

## Final deliverables

Provide:

- Files changed.
- Updated application configuration.
- PostgreSQL initialization code.
- Database table and index definitions.
- Updated dependencies.
- Helm and Kubernetes changes.
- Test results.
- Remaining SQLite dependencies.
- Deployment and rollback instructions.
- Outstanding blockers.

Do not start SuperChat integration, microVM integration or graph memory implementation yet.

Stop after the actual PostgreSQL-backed Mem0 service has been implemented and validated in the development environment.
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
