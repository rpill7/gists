# Task 6 — Investigate Agent Working Session and Checkpoint Memory

We have completed the core implementation of:

- SuperChat personal memory.
- Project precedent material indexing and retrieval.
- Integration with existing project chat, document generation and coding agent build instructions.

We have also investigated the existing Understand functionality, which is being handled separately.

Our next priority is agent working session memory, execution checkpoints and context sharing between agents.

Sandeep described a scenario where Torvalds performs some coding work, another agent reviews or corrects that work, and subsequent agents need to understand what happened between different checkpoints.

The objective is to understand what already exists and identify the minimum missing functionality.

## 1. Identify the relevant repositories

Review the locally available repositories under ~/Developer.

Identify repositories related to:

- Agent harness.
- Pi agent implementation, if applicable.
- Orchestrator and control plane.
- MicroVM execution.
- Build pipelines.
- Session management.
- Agent execution tracking.
- Artifact storage.

We know the portal submits build tasks to the control plane, but we have not yet inspected the complete execution flow.

If the relevant repositories are unavailable locally, identify their names and the interfaces visible from the existing portal code.

Do not assume implementation details that cannot be verified.

## 2. Understand the agent execution lifecycle

Trace what happens when a user starts building a project.

Identify:

- How the portal creates a build request.
- How the orchestrator receives the request.
- How individual agents are started.
- How microVMs are provisioned.
- How agents receive their initial context.
- How tools are exposed to agents.
- How agents report progress.
- How agents complete their work.
- How subsequent agents are started.
- What happens when a microVM terminates.

Explain the complete flow using the actual code.

## 3. Understand existing session management

Review how the existing agent harness manages sessions.

Identify:

- Session IDs.
- Project IDs.
- Agent IDs.
- Run IDs.
- Conversation or execution IDs.
- Session history.
- Tool calls and tool results.
- Agent responses.
- Working directories.
- Code changes.
- Execution state.

Determine where this information is currently stored.

Identify whether sessions are persisted in files, PostgreSQL, object storage, Git or another mechanism.

Determine what survives an agent process restart or microVM termination.

## 4. Investigate checkpoints

Determine whether the existing platform already supports checkpoints or equivalent progress records.

Identify whether it captures:

- Work completed.
- Files created or modified.
- Decisions made.
- Tools executed.
- Test results.
- Errors encountered.
- Pending work.
- Git branch and commit information.
- Agent status.
- Artifacts generated.

Determine when this information is recorded and how it is retrieved.

Distinguish between a checkpoint that allows an agent to resume execution and a summary that allows another agent to understand previous work.

## 5. Investigate agent handoffs

Understand how multiple agents currently work on the same project.

For example:

- A coding agent implements a feature.
- A security agent reviews that feature.
- Another coding agent corrects the findings.
- A testing agent validates the result.

Determine:

- How information is shared between these agents.
- Whether they receive previous agent outputs.
- Whether they share execution state.
- Whether they use the same or different microVMs.
- Whether Git is used to transfer code changes.
- Whether they can resume previous sessions.
- Whether they can retrieve previous execution summaries.

Identify what currently works and what is missing.

## 6. Investigate audit and event tracking

Review existing execution events, logs and audit records.

Determine whether they already capture sufficient information to reconstruct what an agent did.

Identify:

- Agent lifecycle events.
- Tool execution events.
- File change events.
- Task completion events.
- Error events.
- Existing tracing and logging systems.
- Existing event storage.
- Any existing APIs for retrieving execution history.

Determine whether these existing events can be reused for working session memory and checkpoint creation.

Do not create a duplicate audit system if one already exists.

## 7. Recommend the simplest architecture

Based on actual findings, recommend the minimum solution needed to support:

- Persistent agent working session context.
- Checkpoints between execution stages.
- Context sharing between agents.
- Recovery after agent or microVM termination.
- Project-level execution history.
- Identifying which agent worked on which part of a codebase.

Evaluate whether we can reuse our existing memory service and PostgreSQL infrastructure.

Do not assume Mem0 or vector embeddings are required for all execution information.

Consider whether structured PostgreSQL records, existing session artifacts or Git references are more appropriate.

Git should remain the source of truth for the actual codebase. Avoid duplicating source code unnecessarily in the memory database.

Keep audit records separate from automatically generated execution summaries where appropriate.

## 8. Define a minimum checkpoint example

Based on what the existing platform actually captures, propose an example checkpoint containing only useful information.

Consider:

- Project ID.
- Repository and Git reference.
- Session ID.
- Run ID.
- Agent ID.
- Checkpoint ID.
- Task description.
- Completed work.
- Files changed.
- Decisions.
- Test results.
- Errors.
- Pending work.
- Artifact references.
- Status and timestamps.

Determine which fields can already be obtained from existing systems.

Do not invent new identifiers where suitable identifiers already exist.

## 9. Delivery breakdown

We have a hard delivery deadline.

Identify:

- What is already implemented.
- What needs to be wired together.
- What genuinely needs new development.
- Which work can proceed independently.
- What another developer can take ownership of.
- What can realistically be demonstrated first.
- What should be deferred.

Provide effort estimates with assumptions and dependencies.

## Expected deliverables

1. Relevant repositories and files.
2. Existing agent execution architecture.
3. Session management and persistence.
4. MicroVM lifecycle and data persistence.
5. Existing checkpoint functionality.
6. Existing agent handoff functionality.
7. Existing execution events and audit storage.
8. Missing functionality.
9. Recommended minimum architecture.
10. Example checkpoint structure.
11. Proposed API and integration points.
12. Independent implementation tasks.
13. Dependencies, blockers and outstanding questions.

## Constraints

- This is an investigation and design task.
- Do not modify application code.
- Do not create database tables.
- Do not rebuild the agent harness.
- Do not redesign the orchestrator.
- Do not modify Understand.
- Do not modify personal memory or precedent material functionality.
- Do not introduce new infrastructure unnecessarily.
- Do not deploy, commit or push anything.
- Do not expose sensitive source code, credentials or execution data.

Clearly distinguish verified code findings from assumptions.

Stop after providing the findings and recommended implementation plan.
