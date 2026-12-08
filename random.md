The PostgreSQL connectivity validation has been completed.

We have identified the following:

- The corporate PostgreSQL instance is accessible.
- Both DBO and RW credentials are available.
- The `context_engine` database has the pgvector extension enabled.
- The DBO account has permission to create schemas within `context_engine`.
- We intend to create a dedicated schema called `mem0` to separate memory storage from other applications.

The next task is to create and validate an isolated proof of concept for running the existing Mem0 implementation with PostgreSQL-backed persistence instead of the current PVC-based storage.

### Step 1 — Validate the database and create the schema

- Use `context_engine` as the target database.
- Identify which schema contains the pgvector extension and its installed version.
- Inspect the existing schemas and check whether a `mem0` schema or Mem0-related tables already exist.
- Verify that the RW account can access the vector extension.
- Once the database owner approves its use, create the `mem0` schema using DBO credentials if it does not already exist.
- Grant the RW account only the permissions required to operate within the Mem0 schema.
- Validate table creation, read, write, update and delete permissions using isolated test objects.
- Do not modify existing schemas or tables belonging to other applications.

### Step 2 — Understand the current Mem0 implementation

- Identify the exact installed Mem0 version.
- Review the existing initialization and storage configuration.
- Identify the current vector storage provider.
- Identify everything that is currently being stored on the Kubernetes PVC.
- Check for SQLite databases, memory history, local vector storage, metadata and other persistent files.
- Identify the PostgreSQL and pgvector configuration supported by this specific Mem0 version.

### Step 3 — Configure Mem0 with PostgreSQL

- Create a separate PostgreSQL-based configuration for testing.
- Reuse the existing PostgreSQL client where compatible with Mem0.
- If Mem0 requires its own PostgreSQL driver, reuse the existing connection settings and authentication configuration rather than unnecessarily wrapping or modifying Mem0 internals.
- Use the existing environment variables for database connectivity.
- Explicitly configure `POSTGRES_DATABASE=context_engine` for this test. Do not silently fall back to another database.
- Configure Mem0 to store its tables inside the approved `mem0` schema.
- Verify whether the installed Mem0 provider supports a custom schema directly or requires a PostgreSQL search path configuration.
- Confirm that no Mem0 tables are unintentionally created in the public schema or other application schemas.
- Use DBO credentials for initial database setup and restricted RW credentials for normal memory operations.
- Reuse the existing Lumina LLM Gateway and embedding model configuration.
- Verify that the embedding dimensions match the PostgreSQL vector column configuration.

Do not hardcode credentials or expose secrets.

### Step 4 — Create a standalone test script

Create a standalone test script that initializes Mem0 using the PostgreSQL configuration.

Use synthetic test data and isolated test collections or records.

Test the following operations:

1. Add a memory for User A.
2. Retrieve the memory.
3. Search the memory using natural language.
4. Update the memory.
5. Store a separate memory for User B.
6. Verify that User A cannot retrieve User B's memories through correctly scoped memory searches.
7. Delete a test memory.
8. Restart the Mem0 process and verify that the remaining memories are still available.
9. Start another Mem0 instance using the same PostgreSQL configuration and verify that it can retrieve the same memories.
10. Repeat the test without mounting the existing PVC or accessing its existing data files.

### Step 5 — Verify what is actually stored in PostgreSQL

After executing the tests, inspect the PostgreSQL tables created by Mem0.

Identify:

- Table names and schemas.
- Table structure.
- Memory IDs.
- Actual memory text.
- Vector embeddings and their dimensions.
- User IDs and agent IDs.
- Memory metadata.
- Creation and update timestamps, if available.
- Vector indexes created by Mem0.

Provide sanitized example records so that we can understand how Mem0 stores and retrieves memories.

### Step 6 — Investigate remaining PVC dependencies

Even if the PostgreSQL vector store works, identify whether Mem0 continues to store any information locally.

Specifically investigate:

- SQLite `history.db`.
- Memory addition, update and deletion history.
- Local metadata.
- Any other files previously stored on the PVC.

Determine whether memory history can also be persisted in PostgreSQL using the existing Mem0 implementation or whether additional development is required.

Do not confuse memory change history with full conversation history.

### Constraints

- Do not modify the existing working Mem0 storage configuration.
- Do not delete or remove the Kubernetes PVC.
- Do not modify the current deployment.
- Do not modify existing application data.
- Do not enable graph memory or Memgraph as part of this task.
- Do not begin SuperChat integration yet.
- Do not introduce unnecessary dependencies or refactor unrelated code.
- Stop and report any missing database permissions rather than using broader credentials for normal application operations.

### Expected deliverables

At the end, provide:

- Installed Mem0 version.
- PostgreSQL schema and permissions validation.
- Proposed Mem0 PostgreSQL configuration.
- Standalone test script.
- Test results for each operation.
- PostgreSQL table structure and sanitized sample records.
- Current and remaining PVC dependencies.
- Whether Mem0 can operate completely without persistent local storage.
- Any limitations or blockers.
- Recommended changes for the actual Mem0 migration in Task 3.

Clearly distinguish between successfully migrating the vector store and successfully eliminating all persistent local storage dependencies.

Stop after completing the PostgreSQL proof of concept.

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
