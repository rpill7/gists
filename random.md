I want an up-to-date checkpoint of OUR memory
implementation.

We have already completed the broader Context Manager
architecture review. Do not repeat that investigation.

Focus exclusively on Layer 1 and Layer 2 and their
integration with the DLC0 portal.

Perform a READ-ONLY investigation.

Inspect the latest remote main and dev branches,
relevant open and merged PRs, existing local branches
and uncommitted work.

Do not modify code, push, merge, deploy, change Vault
or enable any feature flags.

PART 1 — OUR CURRENT BOOK OF WORK

Identify every relevant PR and issue associated
with our memory implementation.

Specifically check:
- Portal #261
- Portal #278
- Portal #344
- Mem0 service #16 and #19
- Issues #338 through #343
- Agent-workflows #43
- Executor #42
- Any newer related PRs and issues

For each provide:
- Repository and PR/issue number
- Purpose
- Current status
- Target branch
- Merge status
- CI status
- What functionality it introduces
- Whether any further action is required from me
- Deployment status if verifiable

Identify local-only work that has not been pushed.

PART 2 — LAYER 1 PERSONAL MEMORY

Confirm the current implementation of:

- Mem0 PostgreSQL persistence
- Automatic memory extraction
- SuperChat retrieval and saving
- Project chat personal memory
- User identity mapping
- User isolation within shared projects
- Duplicate memory injection between the portal
  and agent-workflows
- Memory update and deletion
- Existing tests and outstanding defects

Tell me exactly what remains before we can
consider Layer 1 complete.

PART 3 — LAYER 2 PROJECT MEMORY

Build a capability matrix for:

- Generated BRDs
- Generated PRDs
- Product briefs
- Architecture documents
- Technical specifications
- Design documents
- Uploaded PDFs
- Word documents
- Excel documents
- Text and Markdown files
- Shared project notes
- Chat attachments
- Jira
- Confluence
- Meeting transcripts
- Aiden Notetaker
- GitHub issues and PRs

For each identify:

1. Is it currently supported in the UI?
2. Where is the original content stored?
3. Is S3 involved?
4. Which PostgreSQL tables are involved?
5. Is text extraction implemented?
6. Is it indexed for semantic search?
7. Is it searchable through an API?
8. Is it retrieved in project chat?
9. Is it available during document generation?
10. Is it available to coding agents?
11. Are permissions validated at retrieval?
12. Are versions, updates and deletions handled?
13. What is still missing?

Distinguish between a connector existing and
the connector being integrated into project memory.

PART 4 — MEM0 DEPLOYMENT

Revisit the previous issue involving multiple
Mem0 deployments in DEV.

- Which instance does the portal currently target?
- Which instance would PR #19 update?
- Has the intermittent 404 issue been resolved?
- Are the service and portal project-document
  feature flags configured?
- Are the required secret mappings present?
- Which steps are actually outstanding?

Use available read-only evidence.
Do not print secret values.

PART 5 — THE EXACT NEXT IMPLEMENTATION

Trace one approved BRD end to end:

Portal approval
→ Original document storage
→ Project document indexing
→ PostgreSQL and vector storage
→ Relevant document search
→ Project chat
→ Final model request
→ Answer with source references

Clearly mark where this flow stops working today.

Do the same for one uploaded PDF.

Finally, recommend the smallest next implementation
to complete this functionality without duplicating
anything that already exists.

OUTPUT:

Give me a concise checkpoint report.

Separate:
- Completed and merged
- Implemented but awaiting merge
- Merged but deployment unverified
- Local-only work
- Missing functionality
- Blockers
- Exact next actions in priority order

Include repository, file and function references
for important findings.

Do not implement anything yet.
