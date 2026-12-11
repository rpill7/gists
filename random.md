# Task 2 — Run and Investigate Existing Understand Functionality

The precedent material investigation has been completed.

We found that the portal already supports project attachments and text extraction, but does not currently implement document chunking, embeddings or relevant document retrieval.

We also identified that the existing Understand functionality can publish its generated output as project attachments.

Before proceeding with the implementation, I want to understand and test the existing Understand functionality.

## 1. Review the existing implementation

Identify all repositories, services and files related to Understand.

Review:

- How Understand is initiated from the portal.
- How an existing GitHub repository is selected.
- How the codebase is retrieved.
- How the repository is analyzed.
- How the relationship graph is generated.
- How documentation and other artifacts are generated.
- How embeddings are generated and stored.
- How Understand is associated with a project.
- Whether Understand runs locally, through an independent service or inside a microVM.

## 2. Run Understand

Use an existing approved test repository or an isolated local test repository.

Attempt to run Understand using the existing supported workflow.

If the portal's brownfield project creation issue prevents testing, identify whether Understand can be executed directly through an existing CLI, API or local service.

Do not attempt to fix unrelated project creation or database migration issues. Jacob is investigating those separately.

Report any access, configuration or dependency requirements.

## 3. Inspect the generated output

Identify what Understand actually produces.

For example:

- Application overview.
- Architecture documentation.
- Directory and file descriptions.
- Function and class information.
- API information.
- Component dependencies.
- Relationship graph.
- Embeddings.
- Markdown, JSON or other artifacts.

For each generated artifact, identify:

- Its purpose.
- Its format.
- Where it is stored.
- How it is associated with the project.
- Whether it is already persisted.
- How agents can consume it.

Provide sanitized examples of the output structure.

## 4. Understand persistence and refresh

Determine:

- Where UnderstandGraph is stored.
- Where the per-project embedding files are stored.
- Whether the Git commit SHA is tracked.
- Whether Understand is rerun when the codebase changes.
- Whether unchanged repositories reuse existing output.
- Whether generated information survives service or pod restarts.
- Whether the existing architecture supports multiple users and projects.

Identify what is already implemented rather than proposing a replacement.

## 5. Relationship with precedent material

Investigate the existing Publish functionality.

Determine:

- What happens when Understand output is published.
- Whether it creates an entry in ProjectAttachment.
- Which Understand artifacts are published.
- Whether those artifacts can be processed using the existing attachment text extraction functionality.
- Whether publishing creates or replaces an existing attachment.
- Whether the proposed precedent material indexing functionality can automatically index Understand-generated attachments.

Identify the simplest way to make Understand-generated documentation available through the future project document retrieval capability.

Do not combine the codebase relationship graph with the document vector store unnecessarily.

## 6. Agent integration

Determine how the existing Understand output is passed to requirements, design, coding and security agents.

Identify:

- Existing integration points.
- What information is actually provided to agents.
- Existing character limits.
- Whether the complete documentation or only an overview is passed.
- Whether agents can query Understand directly.
- Whether any integration depends on the orchestrator or microVM.

Clearly distinguish verified code behavior from assumptions.

## 7. Coordinate with existing development

Ryan is working on decoupling or integrating the existing Understand functionality.

Identify which components already exist and which integration work may belong to Ryan.

We do not want to rebuild Understand or duplicate work already being performed by another developer.

## Expected deliverables

Provide:

1. Relevant repositories and files.
2. Existing Understand architecture.
3. Exact instructions for running Understand.
4. Actual execution results, if successful.
5. Generated artifacts and sanitized examples.
6. Storage and persistence mechanisms.
7. Codebase refresh behavior.
8. How Understand output becomes precedent material.
9. How agents currently consume the output.
10. Missing integration pieces.
11. Dependencies, blockers and work that can be delegated.
12. Recommendations for integrating Understand with the proposed precedent material retrieval capability.

## Constraints

- Reuse the existing Understand implementation.
- Do not rebuild or redesign Understand.
- Do not modify application code.
- Do not change database schemas.
- Do not change SuperChat personal memory.
- Do not modify Helm, Kubernetes or Vault.
- Do not deploy, commit or push anything.
- Use approved test repositories and avoid exposing sensitive source code or credentials.
- Do not modify the selected source repository.
- Do not spend time fixing unrelated portal issues.

This task is primarily an investigation and execution test.

Stop after providing the findings so we can finalize the precedent material design and begin implementation.
