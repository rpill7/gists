=# Task 3B — Replace SQLite history and message storage with PostgreSQL

The actual Mem0 service is now running locally against PostgreSQL, and all 29 integration tests have passed.

We have finalized the following:
- PostgreSQL + pgvector.
- 1536-dimensional embeddings.
- Exact vector search.
- B-tree index for user filtering.
- GIN index for keyword search.
- HNSW disabled.
- Permanent table: mem0.memory_store.

The remaining local storage dependency is SQLite, which stores memory change history and recent messages used during memory extraction.

I want to eliminate this dependency for the PostgreSQL configuration.

1. Review the installed Mem0 2.2.1 SQLiteManager implementation.

2. Implement a PostgreSQL-backed history manager that provides the same functionality as SQLiteManager.

3. Reuse the existing PostgreSQL connectivity and connection pool wherever possible.

4. Create the minimum required tables within the mem0 schema:
   - mem0_history
   - mem0_messages

5. Preserve the existing behavior of all required methods, including:
   - add_history
   - batch_add_history
   - get_history
   - save_messages
   - get_last_messages
   - reset
   - close

6. Preserve the existing message ordering, scope separation and recent-message retention behavior.

7. Integrate the PostgreSQL history manager without forking or modifying the installed Mem0 library, if possible.

8. Ensure reset operations do not silently recreate SQLite storage or delete other users' data.

9. Ensure concurrent operations across multiple service instances are handled correctly.

10. Investigate consistency between memory records and their history. Explicitly handle and report failures where a memory write succeeds but its corresponding history write fails.

11. Preserve compatibility with existing REST APIs and MCP tools.

12. Test:
   - Memory addition, update and deletion history.
   - History retrieval after application restart.
   - History retrieval from a second service instance.
   - Recent-message retrieval across instances.
   - Memory scope separation.
   - Concurrent writes.
   - Database failure and recovery.
   - Retention and deletion behavior.
   - Operation without SQLite history.db.
   - All existing regression tests.

Use synthetic test data only.

Keep the existing Qdrant configuration compatible. Do not migrate existing Qdrant data.

Do not change the current authentication contract yet, but document the existing security gaps. Do not modify Kubernetes, Helm, Vault or GitOps configurations. Do not deploy anything.

At the end, provide the implementation details, database table structures, modified files, test results and remaining limitations.

Stop after validating the PostgreSQL-backed history and message storage locally.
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
