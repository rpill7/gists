Continue the independent Context Manager architecture review.

We have confirmed that Understand exposes commit,
analyzed_at and stale fields, but the per-repository
stale() implementation currently returns "no".

I need a deeper investigation of the following areas.

1. Understand refresh

- Review all relevant repositories, latest main and
  outstanding PRs for refresh-related functionality.
- Trace the complete flow from the UI refresh button
  through to the Context Engine and analysis workflow.
- Determine whether refresh reprocesses the entire
  repository or only changed files.
- Identify whether individual repositories within a
  five-repository project can be refreshed independently.
- Explain what happens to dependencies, entity graphs,
  onboarding guides, wiki and project summaries.
- Check what happens when files are deleted, renamed,
  repositories are moved or branches change.
- Identify any existing automatic refresh mechanisms.

2. Context Manager integration

- Identify the exact integration points where we can
  consume Understand results.
- Determine whether the Context Engine should own
  freshness detection and expose it to all consumers.
- Evaluate supporting current, outdated, unknown and
  analysis-in-progress states.
- Explain how we should prevent agents from relying on
  outdated information for critical tasks.

3. Existing context consumption

- Identify every place where information is assembled
  and passed to an LLM.
- Establish the actual model context limits, configured
  limits and application-level restrictions.
- Identify existing summarization, compression,
  truncation and conversation history mechanisms.
- Explain what happens when the available context
  window is exhausted.
- Identify what is silently discarded today.

4. Project document ownership

- Compare Ryan's artifact store with our Mem0 Layer 2
  implementation.
- Identify overlapping functionality and duplicated data.
- Recommend the authoritative source for documents,
  approvals, versions and permissions.
- Explain how our semantic search should consume them.

5. January prototype capability — separate quick check

- Verify whether the platform currently generates HTML
  prototypes.
- Can users open, interact with, navigate and approve
  generated prototypes?
- Does this work independently of Figma and Design Studio?
- Distinguish implemented functionality from placeholders.

Provide:

- Evidence with repository, file and line references.
- Current versus proposed architecture.
- A concise gap list for Ryan and Jay.
- Recommended ownership boundaries.
- What we should build, reuse or avoid duplicating.
- A practical DEV/UAT testing plan for the next two days.

Do not implement anything yet. No PRs, deployments,
configuration changes or shared database changes.

Keep the findings concise and distinguish verified
functionality from assumptions.
