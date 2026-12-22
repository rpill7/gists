Continue the Layer 3 investigation using the previous findings.

This is a focused validation exercise. Do not repeat the entire
previous audit.

Keep this read-only. Do not change code, push commits, close PRs,
merge anything, deploy anything or modify existing databases.

1. Review the remaining architecture and implementation material.

- dlc0-home-adp EP-005 specifications.
- dlc0-orchestrator PR #25.
- Relevant PRs #347 and #24 concerning caller identity and
  authentication.
- Any newer related PRs across the context engine, portal,
  agent-workflows and executor.

Determine whether any of these change our previous conclusions.

2. Validate Ryan's Context Engine.

Determine which capabilities actually work and which are only
present in code.

Use the approved corporate Python package installation approach
that worked previously with uv and native TLS.

Run existing local tests where possible using isolated test
resources. Do not bypass corporate authentication or access
restrictions.

Verify:
- Code search.
- Code overview.
- Impact analysis.
- Upstream and downstream dependencies.
- Cross-repository relationships.
- Branch and commit handling.
- User and project access restrictions.
- Whether vector search is actually used.

3. Trace one practical example.

Use adding multifactor authentication to an existing application.

Show exactly how we would retrieve:
- Existing authentication implementation.
- Affected files and services.
- Related project requirements.
- Applicable project constitution.
- Available security findings.

Clearly distinguish actual results from hypothetical examples.

4. Review our Context Manager PR #56.

Determine how much can be reused in DLC0.

Compare these approaches:
- Expose the existing Python Context Manager as a shared service.
- Host the existing logic within an appropriate existing Python
  service.
- Port the logic to the TypeScript portal.

Consider existing infrastructure, deployment requirements,
authentication, latency, maintainability and reuse across agents.

Recommend the smallest practical approach for January.

5. Review our Understand MCP PR #58.

Before recommending retirement, identify any functionality,
permissions, search quality or capabilities that Ryan's engine
does not provide.

Recommend whether to retain, adapt, park or retire it.
Do not change its status.

6. Identify the minimum integration needed to demonstrate:

Layer 2 project document retrieval
+ Layer 3 code understanding
+ applicable constitution
+ Context Manager
+ Enhance planning.

Exclude personal memory from shared specifications and plans.

7. Provide the following deliverables:

- Verified findings with repository and file references.
- Tests actually executed and their results.
- Remaining assumptions and blockers.
- Recommended ownership between Ryan, Sandeep and our team.
- Minimum January implementation plan.
- Proposed PR sequence with dependencies.
- Questions requiring discussion with Ryan and Sandeep.

Do not implement anything yet.
Avoid duplicate implementations and unnecessary redesign.
