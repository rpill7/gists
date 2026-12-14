Additionally, add a non-blocking review comment to PR #238 highlighting the overlap with our personal memory PR #261.

Mention that both PRs modify readChat(), agent-workflows.ts, agent-workflow-runs.ts and config.ts.

Our local combined test passed all 2,704 tests after preserving both implementations. Whichever PR merges second will need to reconcile these changes to retain both personal memory and project/Understand context.

We should also add a regression test confirming that both capabilities work together in the same conversation.

This is for coordination only, not a merge blocker. Do not modify any code or merge anything.
