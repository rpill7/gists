
<img width="1093" height="1088" alt="image" src="https://github.com/user-attachments/assets/0a1939d8-7b98-4049-ba33-f81edff9c5cc" />


<img width="897" height="1092" alt="image" src="https://github.com/user-attachments/assets/f8c5c14a-bf8a-4875-895c-99d3c61b3e06" />


# Task 2 — Build the Context Manager Foundation in Lyra

The Layer 2 document service has been successfully validated against the real dev memory service and PostgreSQL. Full UI validation is temporarily blocked by application-code membership.

We want to continue building independently rather than wait for UI access.

Our next objective is to introduce a common Context Manager above the existing memory layers, following Sandeep's direction.

## 1. Branch and architecture

Work in lra0-portal on a separate feature branch from the latest appropriate Lyra base.

Do not include the unrelated project-access-role-matrix commits.

Review the previous Task 1 REPORT.md and the existing context preparation code.

Reuse existing clients, retrieval functions, configuration patterns and prompt builders wherever possible.

The Context Manager should coordinate existing capabilities rather than create another memory storage or retrieval system.

## 2. Context Manager

Implement a reusable module, preferably under backend/app/services/context/ if appropriate for the existing architecture.

It should support:

- Personal memory.
- Project document context.
- Codebase context.
- Conversation history.
- System instructions.
- Tool definitions and tool results.
- A future extension point for Layer 4 execution memory.

Layer 4 must remain disabled and must not be a dependency.

Separate context selection, allocation and assembly in a clean and maintainable way without unnecessary abstraction.

## 3. Persona and task-based allocation

Support configurable policies for different personas, initially including:

- General chat.
- Project manager.
- Developer.
- Security reviewer.

The project manager may need more business and project documentation, while the developer may need more codebase and technical context.

Use simple configurable rules initially. Do not introduce another LLM call to determine the allocation.

Treat percentages as configurable starting values, not fixed requirements.

Support redistribution of unused context space between relevant and authorized sources.

Do not retrieve unnecessary information simply to fill an allocation.

Handle greenfield and brownfield projects appropriately.

## 4. Context budget management

Review the existing character limits and model output limits.

Introduce a common model-aware context budget where practical.

Account for:

- Mandatory system instructions.
- Current user request.
- Conversation history.
- Retrieved memory and documents.
- Codebase information.
- Tool definitions and responses.
- Reserved model output space.

Protect mandatory instructions and the current user request from accidental truncation.

Use an existing tokenizer where appropriate. If exact token counting is unavailable, use a conservative estimate and clearly document its limitations.

Avoid silently exceeding model or downstream request limits.

Identify how the final budget will be enforced across subsequent tool-call rounds without breaking tool messages or responses.

## 5. Security and privacy

Persona determines relevance, not authorization.

Preserve all existing project membership and user identity checks.

Personal memory must remain private.

Do not inject private personal memories into shared project artifacts, build instructions or documents.

Project and codebase context must only be retrieved from authorized projects.

Treat retrieved information as reference material, not trusted system instructions.

Do not modify existing permissions or database schemas.

## 6. Initial integration

Review the existing SuperChat and project chat flows.

Where practical, integrate the Context Manager behind a disabled-by-default feature flag for these initial flows.

Preserve existing behavior when disabled.

Reuse existing personal memory, precedent retrieval and Understand helpers.

Do not automatically expand which memory sources a flow can access.

Do not rewrite every BRD, PRD, design, technical specification or build route in this task.

Identify how those flows can be integrated in the next iteration.

Understand MCP itself will be handled separately.

## 7. Logging and measurements

Add lightweight, content-free measurements for:

- Selected persona and task type.
- Allocated context budget per source.
- Actual context size per source.
- Token counts or clearly labelled estimates.
- Retrieved item counts.
- Context preparation time.
- Truncation and unused budget.

Never log personal memory content, document contents, prompts, credentials or tokens used for authentication.

Reuse existing logging mechanisms where possible.

## 8. Testing

Use isolated synthetic inputs and existing test patterns.

Test:

- Different persona allocations.
- Greenfield versus brownfield behavior.
- Missing context sources.
- Redistribution of unused budgets.
- Oversized documents and conversation history.
- Protection of system instructions and the current request.
- Unauthorized project access.
- Personal and project memory separation.
- Layer 4 disabled.
- Memory service unavailable.
- Duplicate retrieval avoidance.
- Feature flag disabled behavior.
- Existing functionality regression.

Run the relevant existing tests and compare against the base branch.

Ensure the new tests do not depend on credentials or settings from the developer's local .env.

Do not weaken authentication to make tests pass.

## 9. Deliverables

Provide:

- Architecture and implementation summary.
- Files created and modified.
- Example persona configurations.
- Example context allocation and actual usage for each persona.
- Test results.
- Existing test failures versus newly introduced failures.
- Performance measurements.
- Remaining integration points.
- Limitations and recommended next steps.

Keep the implementation small, reusable and easy to port to DLC0 later.

Do not modify the memory service, PostgreSQL tables, GitOps, Vault, Understand internals or Layer 4.

Do not push, merge or deploy.

Complete the implementation and local testing, then report back.

