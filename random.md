Yes, proceed with opening the two existing PRs as
they are, against main.

1. Open agent-workflows first.
2. Open the portal PR as a dependent draft PR.
3. Document the deployment order, rollback order,
   test results, known limitations and memory_mode
   behaviour.
4. Do not merge or deploy anything.
5. Share both PR links and CI results.

Separately, prepare an implementation plan for the
remaining Layer 1 work.

Our agreed design:

- Keep MUSE_MEMORY_ENABLED as the portal's master
  memory switch.
- Reuse the existing Memory page and controls.
  No new UI or UI redesign.
- Persist the individual personal memory preference
  against the signed-in user's account in PostgreSQL.
- Default to enabled when no preference exists.
- Preserve existing user opt-outs.
- Ensure the existing UI can update the persisted
  preference, including when a user re-enables memory.
- Ensure a user's preference follows them across
  browsers, devices and sessions.
- Personal memory OFF must prevent all personal
  memory reads and writes, including personal
  chat-related and project-tagged notes.
- Preserve authorized shared project notes independently
  of the individual personal memory preference.
- Leave Layer 2 project documents and Layer 3
  Understand unchanged.
- Preserve previously stored memories.

Also prepare a separate implementation plan for
enforcing memory-off in the executor and Pi agent
tools, including direct and resumed agent runs.

Identify how direct agent calls can respect a user's
persisted preference without trusting the caller to
declare it.

Reuse memory_mode wherever appropriate and avoid
introducing duplicate controls.

For these additional changes, provide the proposed
database changes, affected repositories, test cases,
dependencies and recommended PR sequence.

Do not implement the additional changes or modify
the database yet. Present the plan for review first.

Keep everything focused on Layer 1.
