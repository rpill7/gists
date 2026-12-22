Before opening the two PRs for the duplicate memory fix,
I want to clarify our intended personal memory design
and verify what already exists.

Our intended design:

1. Platform-level control through MUSE_MEMORY_ENABLED.
   This is the master switch and always takes precedence.

2. Individual user-level personal memory preference,
   defaulting to true for users without an existing
   preference. Preserve existing user opt-outs.

3. Backend support for individual preferences is sufficient
   for now. We can expose a UI toggle later. Do not build
   any new UI at this stage.

4. When personal memory is disabled, no personal memory
   should be retrieved or saved, including background
   operations and agent-initiated memory tools.
   Previously stored memories should remain intact.

5. Personal memory controls must remain independent of
   shared project notes, Layer 2 project documents and
   Layer 3 Understand.

Please investigate the following:

- What controls already exist on main and in our current
  local changes?
- Is there already a user-facing memory toggle?
- Are individual preferences persisted across sessions?
- Does disabling personal memory affect shared project
  notes or project document retrieval?
- Do SuperChat, project chat, agent-workflows, executor
  and Pi agent tools consistently honour these settings?
- What happens when an agent is invoked directly without
  going through the portal?
- Does the current memory_mode implementation support
  our intended design and future Context Manager?

Provide a simple table showing each control, default value,
scope, actual behaviour, gaps and recommended changes.

For the existing duplicate memory fix:

- Preserve the current local changes and tests.
- Confirm whether the two existing changes are ready for
  PR review independently of the remaining gaps.
- Identify any changes required before opening the PRs.
- Keep the Pi agent memory enforcement and any additional
  work separate unless essential to correctness.
- Confirm deployment order and rollback requirements.

This is a read-only investigation for now.
Do not change code, push, open PRs, merge, deploy, modify
Vault or change feature flags.

Separate verified findings from assumptions.
Avoid duplicate implementations and unnecessary redesign.
Keep the response concise and focused on Layer 1.
