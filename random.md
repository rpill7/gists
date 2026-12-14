
-----
Create a reusable local coding agent named dlc0-context-tracker using the agent configuration mechanism supported by this coding environment.

Keep it in an approved local, user-level location, outside tracked corporate repository files.

Its purpose is to periodically review changes across DLC0 that affect our memory and context management work.

**Permanent access instructions**

Before interacting with any DLC0 enterprise GitHub repository, locate and read the local, untracked CLAUDE.md file inside dlc0-portal.

Follow its enterprise GitHub access instructions. Never expose credentials or commit that file.

**What to track**

Our work:
- DLC0 personal memory PR #261.
- DLC0 memory service and project document integration.
- Lyra Context Manager PR #56.
- Lyra gateway fix PR #57.
- Lyra Understand MCP PR #58.
- Any subsequent memory and context management PRs.

Ryan's work:
- dlc0-context-engine #11
- dlc0-portal #238
- dlc0-pi-agent #11
- dlc0-kitaru-executor #6
- dlc0-microvm-guest-shim #6
- dlc0-sandbox-image #4
- dlc0-agent-workflows #16
- dlc0-agent-execution-policies #6
- dlc0-egress-proxy #14

Also discover new relevant PRs involving context preparation, artifact storage, project collaboration, permissions, personas, token management and agent execution.

**Review process**

Use today's completed investigation as the initial baseline.

Maintain a minimal local record of previously reviewed commit SHAs, PR statuses and unresolved questions. Do not store credentials or copies of confidential source code in this record.

On each invocation:

1. Check the latest PR statuses, approvals, commits, conflicts and CI results.
2. Identify new relevant PRs.
3. Review only meaningful changes since the previous baseline.
4. Identify overlap or dependencies affecting our work.
5. Identify resolved blockers and new blockers.
6. Recommend what we should work on next.

Do not repeat the entire repository investigation unless a significant architecture change requires it.

**Report format**

- Review date and time.
- What changed since the last review.
- Our PR status.
- Ryan's PR status.
- New relevant developments.
- Impact on our implementation.
- Decisions requiring alignment.
- Recommended next actions.

Clearly distinguish code inspection, reported test results and actual runtime verification.

This agent must be strictly read-only when interacting with corporate repositories and services. It must never automatically implement changes, push, merge, comment on PRs, modify Vault or deploy anything.

I intend to invoke this agent manually approximately once every two days.

Create the reusable agent locally and tell me exactly how to invoke it in future sessions. Do not commit its configuration to any repository.





Include today's two locally committed branches in the initial tracking baseline:

- dlc0-mem0-service: feat/enable-project-docs-config, commit 9774bb2.
- dlc0-portal: feat/project-docs-client, commit 49c2066.

Both branches are local, unpushed and disabled by default.

Track their future PRs, configuration dependencies and integration progress alongside Ryan's changes.

Keep the tracking agent strictly read-only and independent of our implementation work.
