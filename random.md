The SuperChat memory integration is now working locally, and the browser and integration tests have passed.

Before preparing the deployment, I want to investigate two remaining issues.

**1. Slow memory writes**

Some memory writes are taking 2–6 minutes, whereas previous tests took 3–25 seconds.

Add appropriate timing measurements to identify where the time is being spent:

- Waiting in the background queue.
- Memory extraction through Lumina Gateway.
- Embedding generation.
- Existing memory retrieval.
- Mem0's internal memory processing.
- PostgreSQL operations.
- History and recent-message storage.
- Gateway retries or timeouts.

Identify the actual bottleneck rather than simply increasing the timeout. Do not log sensitive information or memory content.

**2. Outdated and duplicate memories**

Investigate why Mem0 retains outdated facts when a user explicitly corrects or updates previously saved information.

Review the existing Mem0 configuration, extraction behavior and supported update mechanisms.

Test changes to preferences, corrections to facts and repeated information.

Determine whether this can be improved using existing Mem0 functionality without introducing unnecessary custom logic or additional LLM calls.

Keep the investigation focused. Do not redesign the existing architecture, change the database structure or deploy anything.

Provide the findings, measurements, root causes and recommended improvements.

----

## S Discussion — December 10, 2026

**Layer 1 — SuperChat Memory**
- Complete the existing memory integration and deployment first.
- Avoid spending excessive time refining functionality that is already working.
- Validate the implementation in the shared environment.

**Layer 3 — Codebase Understanding**
- Existing internal Understand functionality is already substantially built and demonstrated.
- Do not rebuild the codebase understanding capability.
- Coordinate with Ryan and reuse existing functionality where required.

**Layer 4 — Agent Execution & Working Session Memory**
- Multiple agents may work on the same project and contribute to or correct each other's work.
- Agents need shared working session context.
- Introduce the concept of checkpoints to understand what was accomplished between different stages of execution.
- Track which agent worked on which area of the codebase.
- Allow subsequent agents to understand and continue previous work.
- Maintain project-level execution context across multiple sessions and microVMs.
- Investigate existing harness session management and orchestration capabilities before building anything new.
- Determine the appropriate storage and retrieval solution.
- Keep working session memory, checkpoint memory and audit history logically separate.

**Outstanding decisions**
- Checkpoint structure and frequency.
- Session persistence and recovery mechanism.
- How agents share execution context.
- Integration with Git and existing orchestration services.
- Final storage technology for Layer 4.
- No new prioritization decision regarding Layer 2 was made during this discussion.
- ----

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
