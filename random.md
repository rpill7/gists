I want to clarify our architectural direction before we proceed
with any implementation.

Do not assume that Ryan's Context Engine is the preferred or
correct implementation simply because it exists in DLC0.

Similarly, do not assume our implementation or Sandeep's existing
code is automatically correct.

Our priorities are:

1. Sandeep's documented architecture, requirements and direction.
2. Applicable RBC enterprise architecture and security standards.
3. Established engineering best practices where requirements
   are unspecified.
4. Reuse existing implementations wherever they satisfy the
   agreed requirements.

Treat existing code as evidence of current functionality.

This is a read-only architecture and design exercise.

Do not modify code, create branches, close PRs, deploy anything,
change databases or change existing configuration.

PART 1 — Establish the intended architecture

Review all available relevant architecture documents, including:

- Sandeep's Lyra foundation and Enhance implementation.
- Understand, Enhance, Secure and Workspace.
- EP-005, its specifications, architecture decisions and
  related documentation.
- Our Context Manager PR #56.
- Our Understand MCP PR #58.
- Our Layer 1 and Layer 2 implementations.
- Ryan's DLC0 Context Engine and related repositories.

Clearly distinguish:

- Explicit requirements from Sandeep.
- Documented architecture decisions.
- Existing implementation choices.
- Your assumptions and recommendations.

Do not attribute an implementation decision to Sandeep unless
there is supporting evidence.

PART 2 — Define the target architecture independently

Design a reusable Context Manager supporting:

Layer 1 — Personal memory.
Layer 2 — Shared project knowledge.
Layer 3 — Code understanding and relationships.
Layer 4 — Execution history and agent handoffs.

Also account for enterprise standards, project constitutions,
permissions, source references, context limits and configurable
allocation based on user role and task.

The Context Manager should be independent of the underlying
code analysis implementation.

It should support multiple consumers, including SuperChat,
Enhance, Secure, coding agents and future agent workflows.

Personal information must be excluded from shared deliverables.

PART 3 — Define Layer 3 requirements first

Establish what a reliable code understanding capability should
support before selecting an implementation.

Include:

- Repository, branch and exact commit identification.
- Accurate detection of outdated information.
- Function-level and file-level relationships.
- Upstream and downstream dependencies.
- Cross-repository and cross-service relationships.
- Search accuracy.
- Change impact analysis.
- Incremental updates.
- User and project authorization.
- Traceability to source code.
- Handling incomplete or uncertain results.
- Performance and scalability.
- Read-only access for agents where appropriate.

Provide practical acceptance criteria for each.

PART 4 — Evaluate all existing implementations fairly

Compare:

A. Sandeep's Lyra Understand.
B. Our Understand MCP PR #58 and its underlying services.
C. Ryan's DLC0 Context Engine.

Evaluate each against the same requirements.

Use existing test evidence and clearly identify missing evidence.

Do not recommend retiring, replacing or adopting an implementation
until the comparison supports that conclusion.

Identify which capabilities should be retained, improved,
combined or newly developed.

PART 5 — Context Manager implementation options

Evaluate:

- Keeping the Python Context Manager as a shared service.
- Hosting it within an appropriate existing service.
- Porting it to TypeScript.
- A shared language-independent interface with replaceable
  implementations.

Consider long-term enterprise reuse, multiple consumers,
maintenance, performance, security and January delivery.

Do not optimize exclusively for the current DLC0 portal.

PART 6 — Deliverables

Provide:

1. Intended architecture based on documented direction.
2. Current architecture.
3. Recommended target architecture.
4. Architecture diagrams using Mermaid.
5. Requirements and capability comparison.
6. Remaining gaps and risks.
7. Recommended January scope versus longer-term scope.
8. Work that our team can independently proceed with.
9. Decisions requiring alignment with Sandeep, Ryan and Kulpreet.
10. A proposed implementation sequence.

Keep the recommendations independent of individual ownership.

Do not implement anything yet.
