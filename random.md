The implementation looks promising. Let's finish validating
the current work before opening any PRs.

I have already verified the required Vault variables and
database permissions.

Please focus on the following remaining items.

1. Complete portal validation

- Install the correct dependencies using the repository's
  lockfile and existing installation conventions.
- Resolve the missing Mermaid dependency in the isolated
  worktree without introducing unrelated dependency changes.
- Run typecheck, lint, build and the full test suite.
- Compare any failures against untouched latest main using
  the same environment.
- Confirm whether our changes introduce any regressions.

2. Review indexing reliability

Currently, indexing retries three times and then requires
a reapproval if all attempts fail.

Investigate existing retry mechanisms, background workers,
scheduled jobs or Temporal workflows already available
within the platform.

Recommend the simplest reliable approach to recover failed
indexing automatically without requiring user intervention.

Also consider:
- Application restarts during indexing.
- Multiple portal replicas.
- Concurrent document approvals.
- Project deletion while indexing is in progress.
- Failed cleanup of previously indexed sensitive documents.
- Preventing outdated documents from becoming searchable.

Do not introduce a new database migration or infrastructure
dependency without explaining why it is necessary first.

3. Perform a full local application test

Where possible, use the actual locally running portal,
its real local PostgreSQL database, existing local sign-in
mechanism, real memory service and gateway embeddings.

Use synthetic documents only.

Create a project, approve a BRD and PRD through the actual
application flow and verify the resulting database records.

Test replacement, deletion and isolation between users
and projects.

Confirm personal memory still works through the portal.

Include a long document that generates multiple chunks,
rather than relying only on short, single-chunk documents.

4. Review sensitive-content screening

Verify that real credentials are rejected while ordinary
business requirements containing words such as password,
authentication, token or API are handled correctly.

Explain any remaining screening limitations.

5. Finalize PR readiness

Keep the following work separate:
- Memory service DEV enablement.
- Portal automatic indexing.
- Portal deployment configuration.

Prepare the final PR descriptions, including testing evidence,
known limitations and deployment order.

Do not repeat previous configuration investigations unless
something has changed.

Do not push, deploy, open PRs or modify shared infrastructure.

Do not start chat retrieval yet.

Give me a concise go/no-go recommendation for each PR once
these checks are complete.
