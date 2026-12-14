Hey Ryan, one thing I noticed during the review is that your #238 and my personal memory PR #261 have overlapping changes in agent-workflows.ts, agent-workflow-runs.ts and config.ts.

I tested both implementations together locally, and all 2,704 tests passed after resolving the conflicts.

Whichever PR merges first should be fine, but the second one will need to reconcile those changes to preserve both functionalities. I've also flagged this in the PR comments.

How do you want to handle this? I'm happy to take care of the integration once one of the PRs is merged.
