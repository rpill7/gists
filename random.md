Yes, proceed with the 1536-dimensional configuration.

- Continue using the existing text-embedding-3-large model through Lumina Gateway.
- Create a new isolated PostgreSQL PoC table with vector(1536).
- Enable the HNSW index.
- Rerun all the existing memory tests.
- Verify that the index is successfully created.
- Verify through the PostgreSQL query plan that indexed search can be used with a sufficiently large test dataset.
- Compare retrieval accuracy and search latency against the 3072-dimensional configuration using representative synthetic memories.
- Keep the existing Qdrant configuration unchanged at 3072 dimensions until we perform the actual service migration.
- Make the embedding dimensions configurable.
- Do not delete any existing application data or modify the current deployment.

Provide the test results and recommended configuration before proceeding with the actual service migration.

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
