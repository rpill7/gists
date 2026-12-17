We have a new development that needs to be included in
our Layer 2 shared project knowledge architecture.

The team mentioned that Jira and Confluence integrations
may have already been merged into main.

Before proceeding with the follow-up implementation for
PR #278, investigate this thoroughly.

Follow CLAUDE.md and fetch the latest remote branches
across all relevant DLC0 repositories.

This is a read-only investigation.

1. Identify the Jira and Confluence integrations.

- Which repositories contain them?
- Which PRs introduced them?
- Are they merged into main?
- Are they enabled by default?
- Are they implemented through MCP, direct APIs,
  portal clients or another service?
- Do they support both Enterprise and Capital Markets/QTS
  instances?
- Are they read-only or do they support writes?

2. Trace the complete data flow.

For one Jira issue and one Confluence page, establish:

- How a user connects or selects a source.
- How the source is associated with a project.
- How authentication and permissions are handled.
- Whether content is fetched live or persisted.
- Where the original content and metadata are stored.
- Whether content is cached, indexed or embedded.
- Whether content reaches the agent, sandbox or prompt.
- Whether retrieval is automatic or initiated by a tool call.
- How much content is passed into the model.

3. Examine the relationship with our existing architecture.

Compare these integrations against:

- Portal project_sources.
- Portal project_docs.
- Jay's shared project memory.
- Our /project-docs service and PR #278.
- Ryan's Understand and Context Engine.
- Existing MCP and egress integrations.
- Upcoming persona functionality.
- Our planned Context Manager.

Identify any duplication, overlap or missing integration.

4. Investigate search capabilities.

- Is keyword or semantic search already available?
- Can the platform retrieve individual passages?
- Does it retrieve entire pages and tickets?
- Are there existing token or character limits?
- Does any existing implementation call /project-docs?
- Would indexing through our existing service provide
  additional value?

5. Investigate authorization and data protection.

Consider two users belonging to the same AI-DLC project
but having different Jira or Confluence permissions.

Determine whether one user's restricted content could
become accessible to another through shared context,
cached results or indexed documents.

Investigate permission changes, deletions, restricted pages,
issue security, classification and DLP requirements.

Project membership must not automatically grant access
to restricted external content.

6. Evaluate integration options.

Compare:

A. Existing live retrieval through the current connectors.
B. Indexing approved content through our project-docs API.
C. A hybrid approach combining live retrieval and indexing.

Evaluate freshness, latency, cost, access enforcement,
maintenance and retrieval quality.

Recommend the simplest appropriate approach for each source.
Do not assume every source needs to be indexed.

7. Recommend our updated Layer 2 implementation plan.

Include:

- Approved BRDs and PRDs.
- Uploaded project documents.
- Project notes.
- Jira issues and acceptance criteria.
- Confluence pages.
- Shared project facts.
- Persona-aware retrieval.
- Future Context Manager integration.

Explain whether PR #278 needs any changes before merging
or whether these integrations should be separate PRs.

Deliver:

- Current architecture diagram.
- Proposed architecture diagram.
- Source-by-source comparison table.
- Exact code references and relevant PR numbers.
- Existing functionality versus missing functionality.
- Recommended implementation sequence.
- Questions for the developers who built these integrations.

Clearly distinguish confirmed code, runtime-tested behavior,
proposed functionality and unverified deployment details.

Do not modify code, commit, push, merge or deploy anything.
