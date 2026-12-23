While the configuration PR is awaiting review, let's
proceed with implementing Issue #343 on a separate
branch from the latest ghe/main.

Follow the implementation plan you identified earlier.

1. Reuse the existing findRelevant() function,
   document indexer and Mem0 service.

2. Integrate retrieval into project chat so that each
   question retrieves relevant passages from the
   currently approved BRD and PRD.

3. Include document name, version, approval date
   and section heading as references.

4. Respect the existing prompt size limits.

5. Enforce project permissions and ensure outdated,
   deleted, unauthorized and draft documents are
   never included.

6. Show whether relevant project documents were
   used, unavailable, outdated or had no matches.

7. Add logging for the number of passages retrieved
   and included, without logging their contents.

8. Ensure chat continues working when document
   retrieval is disabled or unavailable.

9. Preserve all existing Layer 1 functionality,
   including the duplicate memory fix.

10. Add unit and integration tests covering these
    scenarios and run the relevant regression tests.

Keep this separate from the configuration PR.
Do not modify the cluster or Vault.
Do not rebuild existing RAG functionality.
Do not introduce Layer 3 or redesign the Context Manager.

Implement and test locally. Present the changes for
review before pushing.
