Let's proceed with implementing Issue #343 on a separate
branch from the latest ghe/main in dlc0-portal.

The project document configuration PR has been approved
and is being verified separately. Do not modify that branch.

Check for any existing implementation or overlapping PR
before proceeding.

Implement the following:

1. Reuse the existing findRelevant() function, document
   indexer and Mem0 service.

2. Integrate retrieval into project chat so each question
   retrieves relevant passages from the currently approved
   BRD and PRD.

3. Include document name, version, approval date and
   section heading as references.

4. Respect existing prompt size limits.

5. Enforce project permissions and exclude outdated,
   deleted, unauthorized and draft documents.

6. Display whether project documents were used,
   unavailable, outdated or had no relevant matches.

7. Add logging for the number of passages retrieved
   and included without logging their contents.

8. Ensure chat continues working when retrieval is
   disabled or unavailable.

9. Preserve all existing Layer 1 functionality,
   including the recent duplicate memory fixes.

10. Add unit and integration tests, including regression
    tests for Layer 1.

Keep this implementation independent of the configuration
PR. Use a separate working directory if necessary.

Do not rebuild existing RAG infrastructure.
Do not modify OpenShift or Vault.
Do not introduce Layer 3 or redesign the Context Manager.

Implement and test locally. Present the changes for
my review before pushing or creating a PR.
