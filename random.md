I'll generate and approve the PRD in parallel. Please monitor the logs and verify indexing and direct retrieval as you did for the BRD.

In the meantime, proceed with the following for #343.
- Review the final changes against the latest GHE main.
- Confirm that the retrieval budget can eventually be supplied by the Context Manager instead of depending exclusively on environment settings.
- Keep the three existing configurable defaults for now.
- Keep the visible chat status indicator as a separate follow-up issue.
- Run the type checks with the correct dependencies and document any existing unrelated test failures.
- Push the branch and create a draft PR targeting main, linked to #343.
- Include the implementation summary, test results, remaining limitations and DEV verification checklist.
Do not merge or deploy yet. Share the PR link once ready.
