The implementation approach looks reasonable. I agree
with the optional memory_mode field and maintaining
backward compatibility.

Before opening either PR, complete the following
validation.

1. AGENT-WORKFLOWS TESTING

Run the Python tests using the prepared environment.

Run the full relevant test suite, including the four
new tests.

Verify that the new tests fail without the change
and pass when the change is restored.

Update the README test counts if required.

2. SHARED PROJECT IDENTITY

Explicitly verify this scenario:

- User A creates a project.
- User B joins that project.
- User B starts a chat or coding-agent execution.

Confirm that User B receives only User B's private
personal memories and authorized shared project
knowledge.

User A's personal memory must never be retrieved
merely because User A owns the project.

Confirm what <owner> represents in every execution path.

Add explicit regression tests where missing.

3. MEMORY-OFF BEHAVIOR

Verify that disabling personal memory prevents:

- Automatic personal memory retrieval.
- Automatic personal memory saving.
- Background personal memory writes.
- Personal memory retrieval during resumed runs.

Check that the new field is determined from trusted
server-side settings.

Verify that direct callers cannot override an
applicable disabled-memory setting.

4. PI AGENT MEMORY TOOLS

You mentioned that memory_search and memory_add
still ignore the portal memory switch.

Investigate this separately.

Explain:
- How these tools are exposed.
- Whether they can read or write personal memory
  when the user has disabled it.
- Which repository should enforce this setting.
- The smallest safe fix.
- Whether this requires a separate PR.

Do not expand the current implementation into
additional repositories without reporting back.

5. MEMORY AVAILABILITY

Confirm that internally we can distinguish between:

- Successfully retrieved memory.
- No relevant memories found.
- Memory service unavailable.
- Memory disabled.
- Memory omitted due to insufficient context space.

Avoid duplicate retrieval in all cases.

Do not introduce unnecessary API changes.

6. END-TO-END VALIDATION

Using synthetic data and local services or suitable
test doubles, verify the complete path from the portal
through agent-workflows to the final model request.

Prove that a unique personal memory appears exactly
once in the assembled request.

Test normal chat, project chat, direct agent execution,
resumed sessions and memory disabled.

Do not log actual personal memory contents.

7. DEPLOYMENT COMPATIBILITY

Confirm compatibility across these combinations:

- Old portal + old agent-workflows.
- Old portal + new agent-workflows.
- New portal + new agent-workflows.
- New portal + old agent-workflows.

Document the deployment and rollback sequence.

Keep Layer 2 unchanged.

Do not push, open PRs, merge or deploy yet.

Provide the final test results, remaining concerns
and your recommendation on whether these two
changes are ready for PR review.
