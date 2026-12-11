# Task 5A — Connect Portal Attachments to Precedent Material Indexing

Task 4 has been successfully implemented and validated locally in the memory service repository.

Repositories:

- ~/Developer/lra0-mem0-service
- ~/Developer/lra0-portal

Memory service branch:
feat/project-docs-indexing

Memory service commit:
8e1ec57

Review the actual implementation and README from Task 4 before making any portal changes.

The objective is to connect the portal's existing attachment functionality to the newly implemented project document APIs.

Reuse the existing portal architecture and build only the missing integration.

## 1. Repository and branch

- Create a separate feature branch for precedent material integration from the appropriate portal base.
- Preserve the existing SuperChat personal memory PR #51.
- Do not mix unrelated changes into the personal memory PR.
- Review existing local changes before starting.

## 2. Implement the portal document API client

Review the existing platform clients, particularly Mem0Client and the client registry.

Introduce a lightweight ProjectDocsClient that follows the existing client patterns and reuses common HTTP functionality wherever appropriate.

Support the five implemented APIs:

- Index or replace an attachment.
- Search project documents.
- Delete an attachment.
- Delete a project.
- Retrieve indexing status.

Follow the actual API contract implemented in Task 4, including:

- Required integer version for indexing and deletion.
- expected_hashes for search.
- missing_attachment_ids.
- outdated_attachment_ids.
- Existing error response structure.

Do not duplicate the memory service's chunking, embedding or PostgreSQL functionality inside the portal.

## 3. Configuration

Introduce or reuse the appropriate configuration for:

- PROJECT_DOCS_ENABLED
- PROJECT_DOCS_URL
- PROJECT_DOCS_API_KEY
- PROJECT_DOCS_SEARCH_TIMEOUT
- PROJECT_DOCS_INDEX_TIMEOUT

Keep the feature disabled by default.

Keep non-sensitive defaults in config.py.

Keep the API key in approved secret configuration.

Do not expose the project document API key or service URL unnecessarily to the frontend.

Reuse the existing local startup and configuration patterns.

## 4. Automatically index uploaded documents

Review the existing ProjectAttachment upload flow.

After an authorized user uploads a document and its extracted text has been successfully saved:

- Submit the project ID, attachment ID, filename, extracted text, source, metadata and version to the document indexing service.
- Reuse the existing text extraction functionality.
- Do not send original binary files to the memory service.
- Do not introduce another document parser.

Use the existing background execution pattern if appropriate, so document indexing does not unnecessarily block the upload response.

Capture the correct attachment content and version when scheduling the indexing operation.

Keep background work bounded.

If indexing fails, preserve the original attachment and report the failure appropriately.

Do not claim that an attachment is indexed until indexing has actually succeeded.

## 5. Document version handling

The memory service now tracks the highest accepted version for each document and project.

Review how the portal stores document creation and update timestamps.

Determine the safest way to generate consistent, increasing document versions using the existing portal data model.

Do not generate a newer version merely because an older background request is retried.

Ensure that:

- A retry uses the original document version.
- A newer replacement supersedes an older indexing request.
- A deleted attachment cannot be recreated by delayed background indexing.
- Deleting a project prevents older attachment indexing operations from restoring its content.

Check whether millisecond timestamps provide sufficient ordering under concurrent operations.

If the existing model cannot guarantee reliable version ordering, report the limitation and recommend the minimum required change.

Do not introduce a database migration unnecessarily.

## 6. Attachment and project deletion

Integrate the document deletion APIs into the existing portal attachment and project deletion flows.

Ensure that:

- Deleting an attachment removes its indexed content.
- Deleting a project removes its indexed project documents.
- Repeated deletion requests remain safe.
- Failed remote deletion can be identified and reconciled.
- Deleted or unauthorized attachments cannot be retrieved through the portal, even if remote cleanup has not completed.

Preserve existing portal deletion behavior.

Do not modify personal memory deletion functionality.

## 7. Understand Publish integration

The previous investigation confirmed that Understand publishes its overview by writing directly to ProjectAttachment.

It does not use the normal document upload path.

Introduce the minimum integration hook necessary so that successfully published or replaced Understand attachments can be indexed using the same common indexing function.

Do not change Understand's graph generation, codebase analysis, GitHub integration, embedding files or persistence architecture.

Keep this hook small and easy to review.

If it conflicts with Ryan's ongoing work, isolate it and report the dependency.

## 8. Project permissions

Review and reuse the existing project membership checks.

Ensure that:

- Only authorized owners or editors can upload, replace or delete project attachments.
- Viewers cannot modify attachments.
- Attachment IDs are validated against the authorized project.
- Unauthorized users cannot initiate document indexing or deletion.
- Guest or unauthenticated access follows the existing approved project access policy.

Keep permission changes focused on the attachment operations required for this feature.

Do not redesign the overall portal authentication system.

## 9. Existing document backfill

Provide a small, reusable mechanism for indexing existing project attachments that already contain extracted text.

The mechanism should:

- Support a specific project or attachment.
- Use the existing document indexing API.
- Skip unchanged documents.
- Respect project permissions and approved operational access.
- Report successful, unchanged, failed and outdated documents.
- Support reconciliation of failed indexing and deletion operations.

Do not automatically process every existing corporate project.

Use synthetic test projects only.

## 10. Local testing

Start the new memory service implementation locally and connect the portal to it.

Use an approved isolated PostgreSQL test environment.

Test:

- Upload a synthetic project document.
- Verify that document sections appear in PostgreSQL.
- Upload documents belonging to two different projects.
- Verify project separation.
- Replace an attachment and verify its new version.
- Delete an attachment and verify indexed content is removed.
- Delete a synthetic project and verify indexed documents are removed.
- Test Understand Publish or its isolated attachment integration.
- Test delayed indexing during replacement and deletion.
- Test unavailable memory service.
- Test unauthorized attachment operations.
- Verify that the existing SuperChat personal memory functionality remains unchanged.

Also review the existing REST integration test configuration issue identified during Task 4.

Avoid relying on a temporary authentication-disabling plugin for repeatable regression testing. Use isolated test configuration and appropriate synthetic test credentials.

Do not weaken actual application authentication.

## 11. Expected deliverables

Provide:

1. Feature branch.
2. Files added and modified.
3. Portal document client implementation.
4. Required configuration.
5. Upload, replacement and deletion integration.
6. Document version handling.
7. Understand Publish integration.
8. Project permission validation.
9. Existing attachment backfill instructions.
10. Unit and live integration test results.
11. Exact local testing instructions.
12. Outstanding limitations and blockers.

## Constraints

- Do not implement automatic document retrieval in project chat or agent prompts yet. That is Task 5B.
- Do not modify SuperChat personal memory.
- Do not redesign the document APIs unless an essential contract issue is identified.
- Do not modify Mem0 internals.
- Do not rebuild Understand.
- Do not implement Jira, Confluence or Notetaker connectors.
- Do not introduce new infrastructure.
- Do not process real corporate documents without approval.
- Do not modify actual Vault secrets.
- Do not deploy, push or merge anything.

Keep the implementation simple and consistent with our existing code.

Stop after validating that portal attachments can be automatically indexed, replaced and deleted through the new memory service APIs.
