The local validation results look good. Let's move toward PR readiness
without repeating the previous investigations.

1. Prepare PR A for dlc0-mem0-service using the existing
   feat/project-docs-dev-flag branch, pending confirmation of the
   deployed portal's Mem0 hostname.

2. Rebase the portal automatic indexing branch on the latest main.
   Preserve all existing functionality and rerun relevant checks.

3. Prepare the Layer 2 GitHub issue description and PR descriptions
   for PR A and PR B, including testing evidence and known limitations.

4. Keep PR C separate and disabled by default.

5. On a separate local branch, implement the recommended automatic
   recovery job using the existing scheduler and database locking.
   Ensure it handles missed indexing, outdated versions, service
   outages and sensitive document removal.

6. Propose a reliable solution for failed project deletion cleanup.
   Explain any database changes required before implementing them.

7. Track DLP, document classification, confidential uploads and
   stronger credential detection as separate follow-up requirements.

8. Prepare the implementation plan for project chat retrieval using
   the existing #278 client, including project access checks,
   current approved versions, source references and context limits.

Do not modify my existing local environment, Vault, shared databases
or deployments. Use synthetic data only.

Do not push or open PRs yet. Give me the final PR-ready summary,
branch names, issue descriptions and exact deployment sequence.

Keep the response concise and focus on execution.
