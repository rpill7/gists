Before we merge PR #278 or implement anything further, I want
a complete end-to-end investigation of our existing memory
and project document architecture.

We need to connect all the dots and establish exactly what
we have built, what is already integrated and what is missing.

Do not assume that everything inside dlc0-mem0-service
uses the Mem0 library.

My understanding is that we implemented two distinct
capabilities within the same service:

1. Personal memory, private to an individual.
2. Shared project document indexing and retrieval, potentially
   implemented directly using PostgreSQL and pgvector,
   independently of the Mem0 library.

Verify this from the actual implementation.

Follow CLAUDE.md and discover the relevant repositories
and paths yourself.

Use the latest remote main branches, relevant dev branches
and the actual PR #278 changes. Clearly identify differences
between them.

PHASE 1 — Investigate the memory service

Trace personal memory and project documents independently.

For each, identify:

- API endpoints and request/response structures.
- Entry-point functions and complete execution path.
- Whether the Mem0 SDK is invoked.
- Whether custom Python and SQL implementations are used.
- Whether an LLM performs fact extraction.
- How embeddings are generated and which model is used.
- Embedding dimensions and similarity search method.
- Database, schema, tables, columns and indexes.
- What information is physically persisted.
- How ownership and permissions are enforced.
- How updates, replacements and deletions work.

Inspect the actual local PostgreSQL schema where available,
using read-only queries. Do not expose credentials or
existing user content.

Specifically determine whether /project-docs uses Mem0
internally or is a separate document retrieval implementation
hosted inside the same service.

PHASE 2 — Trace PR #278 exactly

Review every changed file and function in PR #278.

Explain:

- What functionality this PR introduces.
- What existing functionality it consumes.
- What calls each function today.
- Whether any application code actually invokes it.
- What data it expects from the caller.
- Whether it accepts raw files, extracted text, document
  references or storage locations.
- Where chunking happens.
- Where embeddings are generated.
- Where chunks and embeddings are stored.
- How document versions and content hashes are handled.
- How the relevant sections are retrieved and returned.
- Whether anything changes for an end user immediately
  after merging this PR.

Trace one indexing request and one retrieval request from
the TypeScript client through the Python service to the
actual SQL operations and back.

PHASE 3 — Locate the original documents

Investigate the existing document lifecycle across AI-DLC.

Include:

- Project sources.
- Uploaded documents and attachments.
- BRDs, requirements and SDD documents.
- Generated artifacts.
- Sandbox-generated files.
- GitHub repositories.
- S3 and MinIO.
- PostgreSQL.
- Ryan's Understand implementation.
- Relevant open artifact storage PRs.

For every document type, determine:

- Who creates it.
- Where the original document lives.
- Where metadata and extracted text live.
- How project ownership is established.
- How versions and approvals are tracked.
- How updates and deletions are handled.
- Whether a classification or DLP decision exists.
- Whether it currently reaches our project-docs endpoint.

Identify the authoritative storage location for each
document type. Do not assume S3 or PostgreSQL without
checking the implementation.

PHASE 4 — Clarify the different memory capabilities

Investigate and distinguish:

1. Personal memory.
2. Jay's shared project memory.
3. Chat-specific memory.
4. Our project document indexing and retrieval.
5. Ryan's Understand and codebase context.
6. Existing project and feature context.
7. Persona-specific context.
8. Future Context Manager.

For each, explain its purpose, ownership, storage,
retrieval mechanism, sharing rules and current integration.

Identify any duplication or overlapping functionality.

Pay particular attention to the difference between
shared project memory containing facts and shared project
documents containing searchable passages.

PHASE 5 — Verify sharing and authorization

Personal memory must remain private.

Project knowledge should be shareable only with authorized
members of the same project, subject to document permissions.

Trace exactly how this works today.

Investigate these scenarios:

- User A uploads a document to Project X.
- User B is an authorized member of Project X.
- User C has no access to Project X.
- User B subsequently loses access.
- The document is replaced, restricted or deleted.
- A read-only member attempts to modify the index.

Identify where authorization is enforced and whether the
memory service trusts identifiers supplied by the portal.

Clearly distinguish implemented protections from assumptions.

PHASE 6 — Explain the 12 live tests we just completed

Reconstruct the exact test execution.

- Where did the synthetic documents originate?
- What were the actual API calls?
- Which functions were executed?
- Which database tables received records?
- What was generated by the Lumina gateway?
- What was simulated?
- What was actually validated?
- What would still fail or remain unavailable if a real
  user uploaded a document through the portal today?

Do not confuse successful client-to-service integration
with complete portal-level integration.

PHASE 7 — Recommend the next implementation

Based on the verified findings, determine:

- Whether #278 remains necessary.
- Whether its current design is correct.
- Whether we are duplicating any existing functionality.
- Whether the project document service should remain
  independent of Mem0's internal memory implementation.
- Where automatic indexing should be triggered.
- Where retrieval should happen during project chat.
- How existing approved documents should be indexed.
- How document permissions, classification, DLP, deletion
  and access revocation should be handled.
- How the upcoming persona functionality could integrate.
- What responsibilities should eventually belong to
  the Context Manager.

FINAL DELIVERABLE

Provide:

1. A simple explanation of the current architecture.
2. Separate execution diagrams for personal memory,
   shared project memory and project document retrieval.
3. A database inventory with actual schema and table names.
4. An original document storage inventory.
5. An exact trace of indexing and retrieval with repository,
   file, function and line references.
6. What #278 delivers versus what remains missing.
7. An example using two authorized project members and
   one unauthorized user.
8. Recommended next PRs in dependency order.
9. Questions we need to clarify with other developers.

Label every finding as confirmed from code, confirmed
through runtime testing, proposed or unverified.

This is strictly a read-only architecture investigation.

Do not implement changes, modify configurations, push,
merge, deploy or delete existing worktrees.
