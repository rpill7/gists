Tuned HNSW is not a different indexing technology. It's the same HNSW vector index, but with its search settings adjusted to improve retrieval accuracy.

In our earlier tests, the default HNSW configuration was searching a limited number of candidate memories before applying the user ID filter. As a result, it was returning fewer memories than requested.

With tuned HNSW, we instruct PostgreSQL to search through more candidates and continue searching when the user filter eliminates results.

The trade-off is that it takes more time to search, but it can return more relevant memories.

In pgvector, these are some of the settings we can tune:
Setting	What it does
ef_search	Controls how many potential matches HNSW considers during a search.
iterative_scan	Continues searching when filtering removes too many results.
strict_order	Returns the discovered results in correct similarity order.
relaxed_order	Allows slightly imperfect ordering to potentially find more relevant results.
max_scan_tuples	Controls how far an iterative search can continue.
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
