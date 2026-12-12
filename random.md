# Task 4 — Enterprise Capability Review and Context Manager Integration

Understand MCP Task 3B is complete and committed locally as cd13bcf.

The Context Manager foundation and hardening are committed on feat/context-manager-foundation, ending at f1a7f8b.

Our objective is to extend the Context Manager across the remaining Lyra workflows while identifying existing enterprise capabilities that we can reuse rather than rebuild.

## 1. Access the DLC0 enterprise repositories

The DLC0 repositories are hosted on GitHub Enterprise (GHE).

Start by locating the local dlc0-portal repository and reading its CLAUDE.md file. It contains instructions for accessing GHE, including how to pull and push code.

Follow the documented, authorized GHE access process to locate, fetch and inspect the relevant repositories.

Specifically, investigate:

- dlc0-portal
- dlc0-mcp
- dlc0-context-engine
- dlc0-agent-workflows
- dlc0-orchestrator, where relevant
- Ryan's latest Understand implementation, previously identified on feat/ep005-understand

Check the latest available branches and commits rather than relying on stale local copies.

This investigation is read-only. Do not push or modify any enterprise repositories. Do not expose credentials in logs or reports.

## 2. Identify capabilities we can reuse

Review the enterprise implementations for:

- Existing Understand MCP tools.
- Codebase graph storage and retrieval.
- Node details, dependency tracing and impact analysis.
- Multiple repository support.
- Repository and commit SHA tracking.
- Project-level and user-level authorization.
- Signed user assertions and agent identity.
- Project context and document management.
- Context allocation, token budgeting and persona-based context selection.
- MCP tool exposure to agents and microVMs.

Pay particular attention to feature 015 and how context engine tools are made available to agent runs.

Compare these capabilities against what we have already built in Lyra.

Our integration direction does not need to be one-way. If DLC0 already has a better implementation, we should consider bringing that capability into Lyra rather than independently rebuilding it.

Identify what can be reused directly, what requires adaptation, what is missing, and what should be left with its existing owners.

Prefer small, compatible changes and existing service interfaces over copying entire implementations.

If there is a substantial change required to Understand, authentication or the underlying architecture, document the recommendation separately rather than modifying those components immediately.

## 3. Extend the Lyra Context Manager

Continue on feat/context-manager-foundation in lra0-portal.

Review and integrate the existing Context Manager with:

- BRD generation.
- PRD generation.
- Design generation.
- Technical specification generation.
- Per-requirement and feature document generation.
- Coding agent build briefs.

Reuse existing prompt builders, project document retrieval, approved upstream documents, Understand overviews and selected requirements.

If the enterprise investigation identifies a better, compatible approach to context management, consider it before extending our implementation.

Do not duplicate functionality unnecessarily.

## 4. Persona and context allocation

Continue using configurable allocations based on the persona, task and project type.

For example:

- Project managers should prioritize business and project documentation.
- Developers should prioritize technical requirements and codebase understanding.
- Security reviewers should prioritize security requirements and relevant technical information.
- Greenfield projects should not allocate unnecessary space to nonexistent codebase context.

Reuse unused context space where appropriate.

Preserve system instructions, the current task and critical approved requirements.

Do not introduce additional LLM calls just to determine context allocation.

Personal memory must not appear in shared project artifacts or coding agent build briefs.

## 5. Context budget enforcement

Extend the existing RequestGuard to the applicable document-generation model calls.

Account for the appropriate output token reservation for each workflow.

Review existing character limits and avoid unnecessary or repeated truncation.

For coding agent build briefs, respect the downstream request limits.

Clearly distinguish context budget enforcement within the portal from enforcement inside the external agent runtime.

Do not silently drop mandatory requirements.

## 6. Understand MCP integration

Keep our existing Understand MCP implementation intact while investigating the enterprise implementation.

If DLC0 already provides equivalent or better MCP functionality, identify how we can reuse it in Lyra.

The existing project-level authorization and portal-project connectivity limitations must remain documented.

Do not expose the new MCP adapter to unauthorized projects, weaken existing permissions or introduce a separate authentication system.

Continue using the existing authorized Understand functionality in Lyra until the appropriate integration is established.

Do not let this investigation block independent Context Manager development.

## 7. Testing and code quality

Keep CONTEXT_MANAGER_ENABLED disabled by default and preserve existing behavior when disabled.

Test the following using isolated synthetic projects:

- Greenfield and brownfield flows.
- Persona-based allocations.
- BRD, PRD, design and technical specification generation.
- Requirement and feature document generation.
- Coding agent build payloads.
- Large documents and multiple relevant documents.
- Missing or unavailable memory sources.
- Duplicate context prevention.
- Selected attachment handling.
- Unauthorized project access.
- Personal memory exclusion.
- Budget enforcement.
- Existing functionality regression.

Reuse existing clients, configuration and test patterns.

Keep logs free of prompt contents, source code, document contents, memories and credentials.

## 8. Deliverables

Provide a consolidated report covering:

### Enterprise investigation

- Repositories, branches and commits inspected.
- Existing enterprise capabilities.
- Comparison between Lyra and DLC0.
- Functionality we should bring from DLC0 into Lyra.
- Functionality we should eventually bring from Lyra into DLC0.
- Potential duplication or architectural differences.
- Recommended integration changes.
- Any repositories or functionality that could not be inspected.

### Context Manager implementation

- What was implemented.
- Files changed.
- Integration points.
- Example persona allocations.
- Before-and-after context preparation.
- Test results and performance measurements.
- Remaining limitations.
- Local commit IDs.

Clearly distinguish verified code findings, actual execution, simulated tests and recommendations.

## 9. Scope

- Lyra remains our initial implementation and testing environment.
- Reuse enterprise capabilities wherever appropriate.
- Do not modify enterprise repositories.
- Do not modify PostgreSQL schemas, GitOps or Vault.
- Do not introduce unnecessary architectural changes.
- Do not work on Layer 4 execution memory.
- Commit completed Lyra changes locally.
- Do not push, merge or deploy.

If enterprise repository access is blocked, report the blocker and continue the independent Lyra Context Manager work.

Keep the implementation small, reusable and aligned with the long-term enterprise architecture.
