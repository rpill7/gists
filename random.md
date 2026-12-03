Perform a comprehensive technical review of this entire Data Studio codebase. I am taking ownership of this application and need to understand its current architecture, implementation, execution flow, limitations, and production readiness.

Do not modify any code. Review the actual implementation, not just the README or documentation. Clearly distinguish between fully implemented features, partially implemented features, experimental features, and missing functionality.

Cover the following areas:

1. Application Overview

* What is the application designed to accomplish?
* What are the main functional components?
* What frontend and backend technologies are used?
* What are the application entry points?
* How is the repository organized?
* How does the application integrate with Lyra?

2. End-to-End Architecture

* Provide a complete architecture diagram using Mermaid.
* Explain how the frontend, backend, databases, LLM, catalog, connectors, and agent components communicate.
* Identify the main APIs and their responsibilities.
* Explain what happens during application startup.
* Explain the differences between local execution and deployed execution.

3. Data Source Connectors

For each supported data source, including Snowflake, Databricks, PostgreSQL, and KDB.AI, explain:

* How the connector is implemented.
* Which libraries and drivers are used.
* How connections are established and maintained.
* How authentication works.
* Whether connections are user-specific or shared.
* How credentials and tokens are managed.
* Whether the connector supports connection pooling.
* How queries are executed and results are returned.
* How connection failures and expired sessions are handled.
* Whether a common connector interface exists for adding new data sources.

4. Authentication and Authorization — Detailed Review

This is a particularly important area.

* How does a user currently authenticate into Data Studio?
* Does the application use LDAP, Entra ID, SSO, or its own authentication?
* How does Snowflake external browser authentication currently work?
* How does Databricks authentication currently work?
* Which component initiates the browser authentication?
* Where is the authentication response received?
* Are access tokens, refresh tokens, credentials, or database sessions stored anywhere?
* How is the authenticated application user associated with the database connection?
* Does the application execute queries under the individual user’s identity or a service account?
* Are database connections isolated between users?
* How are AD groups, database roles, and permissions handled?
* What specifically breaks when this application is deployed on Kubernetes instead of running locally?
* Can the existing Lyra authentication mechanism be reused?
* Is there any existing support for OAuth 2.0, delegated authentication, or On-Behalf-Of token exchange?

Provide separate sequence diagrams for the current Snowflake and Databricks authentication flows.

Identify the exact files, classes, and functions responsible for authentication.

5. Data Catalog

Explain the complete catalog lifecycle:

* How are new data sources registered?
* How are databases, schemas, tables, and columns discovered?
* How is data sampled?
* How are table and column descriptions generated using the LLM?
* How are table relationships, primary keys, foreign keys, and joins discovered?
* Where is catalog metadata persisted?
* Is the catalog shared globally or isolated by user or team?
* Can users manually update descriptions?
* Is there a review and approval workflow for data owners?
* Is there any existing integration with Unity Catalog or Collibra?
* How does the application detect and handle changes to underlying schemas?
* How is the catalog searched when a user asks a question?
* Are embeddings, vector search, keyword search, or LLM-based selection used?
* Does catalog discovery respect user-level data permissions?

6. Text-to-SQL and Query Studio

Trace the complete execution flow from the moment a user enters a natural-language question until the query result is displayed.

Explain:

* How relevant data sources and tables are selected.
* How catalog metadata is provided to the LLM.
* Which model and prompts are used.
* How SQL is generated.
* How SQL dialect differences are handled.
* How generated SQL is validated before execution.
* Whether read-only access is enforced.
* How query errors are handled and corrected.
* Whether query timeouts, result limits, and retries are implemented.
* How query results are formatted.
* How charts and visualizations are generated.
* Whether cross-database queries and cross-source joins are actually supported.

Include the actual function call sequence with file and function references.

7. Copilot and Agent Architecture

Explain how the Copilot agent works internally.

* What agent framework, if any, is used?
* Is it a single agent loop or a multi-agent architecture?
* How are tools defined and registered?
* How does the agent decide which tool to invoke?
* How does the agent discover the relevant data source?
* How does it retrieve context from the catalog?
* How does it generate, execute, and correct queries?
* Can it execute multiple queries in parallel?
* How are results from multiple data sources combined?
* How are conversation history and execution state maintained?
* How are agent execution logs and tool calls captured?
* What are the stopping conditions, retry limits, and error handling mechanisms?
* How does the agent prevent unauthorized data access?

Provide a sequence diagram tracing a representative question such as “Which companies hired the most in 2026?” from the UI through catalog discovery, query generation, database execution, and final response.

8. Skills and Query Reuse

* What exactly constitutes a skill in this application?
* How are skills created from successful agent executions?
* Are prompts, SQL queries, tool parameters, or complete execution procedures saved?
* Where are skills stored?
* How are existing skills discovered and selected?
* Are skills shared across users?
* How are permissions enforced when another user executes a saved skill?
* How are skills updated, versioned, and invalidated?
* How are historical queries and discovered joins reused?
* Is there any duplicate detection, cleanup, or consolidation mechanism?

9. MCP Integration

* Is an MCP server currently implemented?
* What tools, resources, and prompts are exposed?
* Does MCP invoke the same backend logic as the UI?
* How is the MCP server hosted?
* How are external agents authenticated?
* How is the original user’s identity propagated to the underlying database?
* Can external agents perform catalog discovery and query execution?
* What functionality is missing?

10. Persistence and Storage

Identify every database, schema, and logical table used by Data Studio itself.

For each table, explain:

* Its purpose.
* Its main fields and relationships.
* Which application components read and write to it.
* Whether the stored information is user-specific or shared.
* How records are created, updated, and deleted.

Cover catalog metadata, discovered joins, query history, agent execution history, conversations, skills, authentication state, and uploaded documents.

11. Document Processing and Unstructured Data

* How are uploaded documents processed?
* How is LlamaParse integrated?
* How are documents and embeddings stored in KDB.AI?
* How does the agent discover and retrieve unstructured data?
* Can structured and unstructured data be combined in a single response?
* Which parts are experimental versus production-ready?

12. Kubernetes and Deployment

* Review Dockerfiles, Helm charts, Kubernetes manifests, CI/CD workflows, and configuration files.
* Explain how the frontend and backend are currently deployed.
* Identify differences between local and deployed configurations.
* Identify assumptions that only work on a developer’s laptop.
* Explain why the currently deployed Lyra version may not be functional.
* Identify required network access, authentication integrations, secrets, persistent storage, and configuration.
* Determine whether the application supports multiple replicas and concurrent users.
* Identify any in-memory state that would cause problems when running multiple pods.
* Review health checks, logging, monitoring, and recovery mechanisms.

13. Security and Production Readiness

Identify existing controls and missing controls related to:

* Authentication and authorization.
* User isolation.
* Database permissions.
* SQL injection and unsafe generated queries.
* Prompt injection.
* Sensitive data exposure.
* Credential and token management.
* Catalog visibility.
* LLM access to sample records and query results.
* Audit logging.
* Rate limiting.
* Concurrency.
* Error handling and recovery.
* Automated testing and AI answer evaluation.

14. Final Assessment

Provide the following:

1. A concise executive summary of the current application.
2. The complete current-state architecture diagram.
3. A feature implementation matrix with the following columns:
    * Component
    * Current implementation
    * Implementation status
    * Relevant files
    * Known limitations
4. The top 10 technical gaps or risks.
5. Dependencies on other internal teams or platforms.
6. Recommended changes required to make the existing application production-ready.
7. A prioritized implementation roadmap divided into immediate, short-term, and long-term work.
8. Open questions that cannot be answered from the codebase.

For all significant findings, reference the relevant file paths, classes, and functions. Do not assume functionality exists simply because it is mentioned in documentation or configuration. If something cannot be verified from the repository, explicitly state that.

Use clear technical English. Be comprehensive but avoid unnecessary code dumps.

Do not expose actual credentials, tokens, secrets, internal hostnames, proprietary datasets, customer information, or sensitive configuration values in the response. Use generic placeholders instead.





# Seller Report — QA Defects and Engineering Review

## Objective

Review the issues identified during the Seller Report QA walkthrough. For each issue:

1. Trace the current implementation across the frontend, backend, database, and processing workflow.
2. Determine whether the issue is reproducible, already fixed, caused by outdated data, or expected behavior.
3. Identify the root cause before making changes.
4. Check whether the issue affects other deals or report types.
5. Propose the smallest safe fix and add appropriate tests.
6. Do not modify shared framework functionality unless the change is necessary and its impact is understood.

**Important:** The QA discussion involved multiple deals, including Dell and GMF. Several problems appear related to job isolation, mapping state, processing results, and Excel output. Investigate whether these issues share an underlying cause rather than treating every symptom as a separate defect.

---

# Section A — Processing and Job Management

## DEF-01: Processing delays and jobs appearing stuck

**QA observation**

During the walkthrough, a monthly Seller Report was uploaded for processing. The same operation had completed relatively quickly earlier in the morning, but during the QA session it took significantly longer.

The team waited while the processing screen continued to show an ongoing job. There were no obvious errors in the logs.

It was mentioned that the additional processing time introduced by the application's LLM calls might be around 30–50 seconds, depending on the gateway, while a larger portion of the overall processing time comes from LlamaParse.

The testers were concerned because they could not determine whether the job was still processing or had become stuck.

**Expected behavior**

- Jobs should progress through clearly defined states.
- The UI should distinguish between queued, processing, completed, and failed jobs.
- A slow job should not appear indefinitely stuck without useful feedback.
- Users should be able to leave the screen and return to see the current job status.
- Long-running jobs should be investigated without assuming that every delay is an application defect.

**Engineering investigation**

1. Trace the job from upload through queue submission, worker execution, LlamaParse, LLM processing, and result storage.
2. Measure the time spent in each stage.
3. Check for jobs waiting in the queue or being claimed by an unexpected worker.
4. Check polling behavior and whether the frontend stops receiving status updates.
5. Review timeout handling and failure reporting.
6. Compare fast and slow runs using the same document where possible.
7. Check whether retries or vendor-side caching contribute to delays.

**Acceptance criteria**

- Processing stages and their durations can be identified in logs.
- A failed or timed-out job reaches a meaningful terminal state.
- The UI continues to reflect the actual backend job status.
- Normal long-running processing is not incorrectly reported as failure.

**Classification:** Reported intermittent issue; root cause not confirmed.

## DEF-02: Opening GMF displays an existing Dell processing job

**QA observation**

During the call, a report was being processed for Dell. The tester then navigated to GMF to upload a separate monthly Seller Report.

Instead of presenting an independent GMF processing experience, the application appeared to return to the existing Dell processing job.

The tester noticed that the displayed information belonged to Dell, even though the intended operation was for GMF.

The team explicitly identified this as a major problem because a business user could leave one deal processing and begin working on another.

**Expected behavior**

Each deal should have an independent processing context.

For example:

- Dell has Job A, which is processing.
- The user opens GMF.
- GMF should display its own mapping and processing state.
- Uploading a GMF report should create Job B associated with GMF.
- Returning to Dell should show Job A.
- The two jobs should never overwrite or display each other's data.

**Engineering investigation**

1. Inspect how the frontend identifies the active deal and active processing job.
2. Check whether the application stores one global active job ID regardless of deal.
3. Review browser state, session state, route parameters, and cached API responses.
4. Verify that every job lookup is scoped to the correct deal and report.
5. Check whether the backend returns the most recent job globally instead of the most recent job for the requested deal.
6. Verify that changing deals clears or refreshes deal-specific frontend state.
7. Test switching between deals while jobs remain active.

**Acceptance criteria**

- Opening GMF never displays Dell's processing data.
- Each new upload is associated with the correct deal.
- Multiple jobs can exist simultaneously without sharing state.
- Refreshing or reopening the browser restores the correct deal-specific job.
- The UI never mixes results, status, mappings, or downloads between deals.

**Classification:** High-priority defect observed during QA.

## DEF-03: Multiple processing jobs are not independently accessible

**QA observation**

The discussion established that processing is asynchronous. When a user uploads a document, the application creates a job ID and places the work into an internal queue.

The processing continues even when the user leaves the screen.

However, the testers questioned what happens when someone opens another browser window or moves to another deal while the first job continues.

The observed Dell/GMF behavior suggested that the application might not properly handle multiple active jobs.

**Expected behavior**

The application should support independent jobs across different deals, even when they are started by the same user.

The user should be able to navigate between those jobs and see the correct status and results.

**Engineering investigation**

- Verify how jobs are created and associated with users, deals, and reports.
- Check whether the frontend supports multiple active job IDs.
- Confirm whether job lookup uses the deal ID and report ID.
- Test two simultaneous uploads for different deals.
- Test two browser tabs using the same authenticated session.
- Verify that completion of one job does not change another job's status.

**Acceptance criteria**

Two independent deals can be processed concurrently without data or state being mixed.

**Classification:** Related to DEF-02; investigate together before creating a separate fix.

## DEF-04: Users cannot cancel an ongoing processing job

**QA observation**

The team explained that once a document is uploaded, the backend job continues running even if the user leaves the processing screen.

There is currently no way for the user to cancel that job midway.

The concern was raised while a processing job appeared to be taking an unusually long time.

**Expected behavior**

The team needs to confirm the intended product behavior.

If cancellation is required, it must be handled by the backend rather than simply hiding the processing screen.

A cancelled job should not later publish results as though it completed successfully.

**Engineering investigation**

1. Determine whether cancellation is part of the current product requirements.
2. Review whether queued jobs can be cancelled before execution.
3. Determine whether active vendor calls can be stopped.
4. Check how a cancellation request would affect database state and temporary files.
5. Ensure cancellation cannot accidentally affect another job.

**Acceptance criteria**

Document the supported cancellation behavior. Do not introduce cancellation without an agreed product requirement.

**Classification:** Product capability gap; not a confirmed defect.

---

# Section B — Mapping and Attribute Management

## DEF-05: Mapped attributes are missing from processing results

**QA observation**

The tester explained that a deal had approximately 45–50 mapped attributes.

After uploading and processing the monthly Seller Report, the results screen did not show the complete expected set.

During the discussion, examples included:

- Approximately 50 attributes configured in the mapping.
- Only around 10 attributes appearing in one processing result.
- Another processing result showing only 3 expected fields.

The team agreed that if 45 fields were saved in the finalized mapping, the processing results should reflect those 45 expected fields.

There was also discussion that backend changes had been deployed recently, so existing results might have been generated using an older implementation.

**Expected behavior**

If the finalized mapping contains 45 applicable attributes, the processing results should account for all 45.

This does not mean every field must have an extracted value.

A field may be successfully extracted, missing, withheld, or require review, but it should not silently disappear from the expected field count.

**Engineering investigation**

1. Retrieve the finalized mapping for the affected deal.
2. Compare the attribute IDs in the mapping against those passed to the processing workflow.
3. Check whether the skills file or extraction instructions contain the expected attributes.
4. Inspect the raw extraction response.
5. Compare the raw response with the stored processing results.
6. Check whether frontend filtering incorrectly removes fields.
7. Verify whether ignored and unused fields are excluded correctly.
8. Determine whether the affected job was processed before or after the latest deployment.

**Acceptance criteria**

- Every applicable finalized attribute is represented in the expected processing results.
- Missing values are shown with an appropriate status rather than silently omitted.
- Expected field counts are consistent across mapping, processing, and review screens.
- Results from older processing versions are distinguishable where necessary.

**Classification:** High-priority defect; possible deployment or mapping-version dependency.

## DEF-06: Mapping screen unexpectedly displays hundreds of attributes

**QA observation**

During mapping setup, the tester recalled reviewing approximately 43–50 attributes for Dell.

However, when the mapping was reopened, the UI displayed counts such as 417 or 479 attributes.

The tester was confident that hundreds of attributes had not been manually reviewed.

The team also noticed that the list included attributes marked Ignore and Not Used.

There was uncertainty about whether the issue came from an older mapping, an incorrect count, or the save process.

**Expected behavior**

The UI should distinguish between:

- All attributes available in the source template.
- Attributes applicable to the deal.
- Attributes requiring user review.
- Attributes marked Ignore or Not Used.
- Attributes included in the finalized mapping.

The displayed count should accurately describe what it represents.

**Engineering investigation**

1. Inspect the raw template attributes and their status.
2. Compare the stored mapping against the attributes displayed in the UI.
3. Check whether ignored and unused attributes are included in the visible count.
4. Review the mapping save and retrieval logic.
5. Determine whether old mappings are being merged with new ones.
6. Check whether duplicate attributes are being introduced.
7. Reproduce the scenario by reviewing approximately 45 attributes, saving, and reopening the mapping.

**Acceptance criteria**

- Mapping counts accurately reflect the intended set of attributes.
- Previously ignored or unused fields do not unexpectedly reappear as active fields.
- Reopening a saved mapping does not introduce additional attributes.
- The UI clearly distinguishes total template attributes from mapped attributes.

**Classification:** Reported defect; exact reproduction still needed.

## DEF-07: Ignore and Not Used attributes appear in user-facing views

**QA observation**

While reviewing the unusually large mapping, the team identified fields that were marked as unused or ignored.

These fields were present in the source template or stored data but were not expected to appear as active fields requiring business review.

The tester specifically questioned why these attributes were visible.

**Expected behavior**

Attributes marked Ignore or Not Used should be handled according to their configured status.

They should not appear as active review items or inflate counts intended to represent applicable mapped attributes.

**Engineering investigation**

- Trace the status of each attribute from the source template through the mapping API.
- Check whether frontend filtering is missing or incorrect.
- Confirm whether ignored fields should remain stored for traceability.
- Verify that ignored attributes are excluded from extraction instructions and expected results where applicable.
- Ensure that the filtering behavior is consistent across screens.

**Acceptance criteria**

Ignored and unused attributes are excluded from the appropriate business-facing views and counts without being incorrectly deleted from the underlying template data.

**Classification:** Defect or filtering inconsistency; product display rules should be confirmed.

## DEF-08: Save Draft accepts mappings without any review

**QA observation**

The tester demonstrated that Save Draft could be clicked even when no attributes had been reviewed or selected.

The application displayed a successful save message.

The tester questioned how the system could determine what had been saved when none of the checkboxes appeared selected.

This led to a broader discussion about whether Save Draft should exist in Phase 1.

**Expected behavior**

The final mapping save action must remain disabled until all required attributes have been reviewed or explicitly ignored.

If draft functionality remains available, its rules must be defined separately. A draft does not necessarily require complete review, but the application must clearly preserve its incomplete state.

**Engineering investigation**

1. Identify the conditions controlling the Save Draft and Save Mapping buttons.
2. Verify whether the frontend and backend enforce the same rules.
3. Check what happens when an empty draft is submitted.
4. Confirm whether an incomplete draft can accidentally replace a finalized mapping.
5. Review whether the Phase 1 decision to remove Save Draft has been implemented.

**Acceptance criteria**

- Final mapping cannot be saved before required review is complete.
- Invalid requests are rejected by the backend as well as the frontend.
- The UI reflects the final product decision about Save Draft.

**Classification:** Confirmed behavior issue; final direction was to remove Save Draft for Phase 1.

## DEF-09: Draft selections and finalized mapping are inconsistent

**QA observation**

The team discussed a scenario where a user selects four attributes, saves a draft, leaves the screen, and returns later.

The expected behavior was that the four selected attributes would still be present.

However, the mapping summary could continue displaying the previously finalized mapping while Edit Mapping opened a partial draft.

The user had no clear indication that an unfinished draft existed.

The team also questioned which mapping version should be used to generate the skills file.

**Expected behavior**

A draft must never silently replace or corrupt a finalized mapping.

If draft functionality exists:

- Draft selections should persist.
- The UI should identify the draft as incomplete.
- The finalized mapping should remain unchanged until the user completes the required review.
- Final processing instructions should be generated only from the appropriate finalized mapping.

**Engineering investigation**

1. Review how draft and finalized mappings are stored.
2. Check whether they have separate version identifiers.
3. Inspect how the summary screen chooses which mapping to display.
4. Check how Edit Mapping selects the version to load.
5. Verify when the skills file is generated.
6. Ensure processing does not accidentally use an incomplete draft.
7. Check whether partial saves overwrite existing attribute decisions.

**Acceptance criteria**

Draft and finalized states are never confused, and processing always uses the intended finalized mapping.

**Classification:** Design and implementation issue; may become unnecessary if draft functionality is removed.

## DEF-10: Remove Save Draft and Edit Mapping from Phase 1

**QA observation**

The team initially considered retaining Save Draft because much of the functionality had already been implemented.

However, further testing exposed problems with incomplete selections, draft versioning, finalized mapping display, and the inability to distinguish an unfinished draft.

The final direction during the call was to remove Save Draft and Edit Mapping from the Phase 1 experience.

**Expected behavior**

- Remove or disable the two options as agreed.
- Keep the initial mapping setup workflow.
- Require complete review before saving the mapping.
- Preserve existing finalized mappings.
- Avoid deleting stored draft data unless explicitly approved.

**Engineering investigation**

Check whether these actions are still visible or accessible through routes or APIs. Confirm that removing them does not break initial mapping setup or existing finalized mappings.

**Acceptance criteria**

Phase 1 users follow one clearly defined mapping completion flow without incomplete draft behavior.

**Classification:** Agreed product change.

---

# Section C — Excel Output and Review Experience

## DEF-11: Excel does not automatically download when entering review

**QA observation**

The tester expected the Excel output to download automatically when entering the TriPN review screen.

During testing, the automatic download did not occur.

The tester was able to download the file manually.

The team suggested refreshing the browser to ensure the latest frontend build was loaded, but the underlying cause was not confirmed.

**Expected behavior**

If automatic download is part of the agreed workflow, opening the completed review screen should trigger the correct Excel download.

The manual download option should continue to work.

**Engineering investigation**

1. Locate the automatic download trigger.
2. Verify whether the download is triggered after processing completes or when the review screen opens.
3. Check whether the browser blocks the download.
4. Inspect frontend errors and download API responses.
5. Verify that the downloaded file belongs to the correct deal and job.
6. Check whether the current deployed frontend contains the functionality.
7. Test both direct navigation and navigation after processing completes.

**Acceptance criteria**

Automatic download works consistently according to the agreed trigger, without downloading an incorrect or incomplete file.

**Classification:** Reported defect; frontend version needs verification.

## DEF-12: Excel cell highlighting does not work consistently

**QA observation**

The tester hovered over extracted attributes in the review interface and expected the corresponding Excel cells to be highlighted.

In one example, a value associated with approximately cell 51 was discussed.

The expected highlight was not immediately visible.

Some other attributes appeared to highlight correctly.

**Expected behavior**

Selecting or hovering over an attribute should identify its corresponding Excel cell.

The relationship between the extracted attribute and the Excel destination must be consistent.

**Engineering investigation**

- Verify that each attribute contains the correct worksheet and cell reference.
- Check whether the frontend uses the correct cell reference.
- Confirm that highlighting works for cells outside the current viewport.
- Test attributes with empty, withheld, and populated values.
- Check whether different worksheets are handled correctly.

**Acceptance criteria**

Every mapped attribute with a valid Excel destination highlights the correct cell.

**Classification:** QA defect.

## DEF-13: Excel does not scroll to the selected cell

**QA observation**

In some cases, the Excel cell appeared to be highlighted, but it was outside the visible area.

The tester had to scroll manually to locate it.

The team acknowledged that the application was not bringing the selected cell into view.

**Expected behavior**

When the user selects an attribute, the Excel preview should automatically navigate to the corresponding cell.

The cell should be visible and highlighted without requiring manual scrolling.

**Engineering investigation**

1. Review how the Excel preview handles selected cell references.
2. Check whether the scroll operation occurs before the cell is rendered.
3. Verify handling of rows and columns outside the visible area.
4. Test worksheet switching.
5. Confirm that scrolling and highlighting remain synchronized.

**Acceptance criteria**

Selecting an attribute automatically scrolls the Excel preview to the correct cell and highlights it.

**Classification:** Confirmed UI defect.

## DEF-14: Withheld values are still written into Excel

**QA observation**

During the review, the tester noticed that some fields were marked Withheld or Needs Review in the UI.

However, the downloaded Excel file appeared to contain values for some of those fields.

The team explained that the current implementation may hide a value from the UI when it fails a validation rule without necessarily preventing the value from being written into Excel.

The tester challenged this behavior because a business user would reasonably expect a withheld value not to be treated as accepted output.

**Expected behavior**

The product must define whether a failed validation rule should prevent a value from being written into the final Excel file.

At a minimum, the UI, validation result, and Excel output must be consistent.

A value that fails validation should not silently appear as an approved final value.

**Engineering investigation**

1. Trace extracted values through validation, status assignment, and Excel generation.
2. Check whether Excel generation uses raw extracted values or validated values.
3. Identify the rules that produce Withheld and Needs Review.
4. Determine whether a failed rule should block Excel population.
5. Verify that rejected values cannot be mistaken for accepted values.
6. Check whether the behavior affects all fields or only certain rule types.

**Acceptance criteria**

Validation status and Excel output follow one agreed policy. Failed values are not silently treated as accepted values.

**Classification:** High-priority behavior inconsistency; final business rule requires confirmation.

## DEF-15: Withheld fields do not display the extracted value

**QA observation**

The team explained that when a field fails a validation rule, the UI may hide the extracted value and display a Withheld status.

For example, a rule might require a value to be above a certain threshold, but the extracted value falls outside the allowed range.

The tester cannot see the original value or understand why it was withheld.

The team acknowledged that the UI should do a better job of showing this information.

**Expected behavior**

For a field that was successfully extracted but failed validation, display:

- The extracted value.
- The validation status.
- The reason the validation failed.
- The expected condition, when appropriate.

A field that could not be extracted should be distinguished from a field that was extracted but failed a rule.

**Engineering investigation**

- Verify whether the backend retains the original extracted value.
- Check whether the API returns the validation failure reason.
- Review whether the frontend intentionally hides failed values.
- Ensure that displaying the raw value does not incorrectly mark it as accepted.
- Check how missing values and failed validation values are represented.

**Acceptance criteria**

Users can understand what value was extracted and why it failed validation.

**Classification:** Confirmed usability issue and requested improvement.

## DEF-16: Needs Review status does not clearly explain the issue

**QA observation**

The tester asked what users were expected to do when fields displayed Needs Review.

The team explained that this status could indicate different situations, including an unsuccessful extraction or a value that failed a configured rule.

However, the UI did not clearly distinguish those situations.

There was also concern that the particular job being reviewed was already returning an incorrect number of expected fields.

**Expected behavior**

The UI should explain why a field needs review.

Examples include:

- Value not found in the source document.
- Value extracted but failed validation.
- Value could not be confidently associated with the correct source.
- Processing encountered an error.

The precise statuses and permitted user actions should follow the agreed business rules.

**Engineering investigation**

Review how the backend assigns review statuses and whether the frontend receives sufficient information to explain them.

**Acceptance criteria**

Users can distinguish extraction failures from validation failures and understand what action, if any, is required.

**Classification:** Reported usability issue; also verify underlying processing results.

## DEF-17: Unexpected values appear in the Excel output

**QA observation**

The tester observed values in the Excel template that did not appear to have been extracted from the PDF.

Some cells were highlighted in yellow.

The team explained that certain values might be fixed values already present in the Excel template, rather than values extracted from the document.

The tester could not easily distinguish these cases.

**Expected behavior**

The application should preserve legitimate fixed template values while clearly distinguishing them from AI-extracted values.

Fields intentionally excluded from extraction should not be reported as extracted values.

**Engineering investigation**

1. Compare the original Excel template against the generated Excel output.
2. Identify cells containing pre-existing formulas or fixed values.
3. Check whether those cells are incorrectly included in extraction results.
4. Review the Ignore and Not Used mapping rules.
5. Confirm that processing does not overwrite fixed values unexpectedly.
6. Verify whether output statistics incorrectly count fixed values as extracted.

**Acceptance criteria**

Fixed template values remain intact, extracted values are correctly identified, and the UI does not misrepresent the source of a value.

**Classification:** Requires investigation; some observed behavior may be expected.

---

# Section D — PDF Source Highlighting

## DEF-18: Extracted values do not always highlight correctly in the PDF

**QA observation**

The team demonstrated source highlighting, where selecting an extracted attribute should identify the corresponding value in the original PDF.

The implementation uses coordinates returned by LlamaParse and maps those coordinates back onto the displayed PDF.

The team explained that the coordinates may sometimes be inaccurate, especially when:

- The document contains very small text.
- OCR does not recognize text accurately.
- The returned coordinates do not align perfectly with the displayed document.

This was described as a known limitation rather than a completely unexpected defect.

**Expected behavior**

When valid source coordinates are available, the application should highlight the correct location in the PDF.

If coordinates are unavailable or unreliable, the application should avoid displaying a misleading highlight.

Excel destination highlighting should continue to work independently.

**Engineering investigation**

1. Inspect the source coordinates returned by LlamaParse.
2. Verify page numbering and coordinate conversion.
3. Check whether the PDF viewer applies scaling correctly.
4. Test small text, tables, and scanned documents.
5. Compare raw vendor coordinates with rendered highlights.
6. Check whether errors are caused by the vendor response or frontend rendering.
7. Avoid assuming that every incorrect highlight requires a change to the extraction logic.

**Acceptance criteria**

Valid coordinates produce accurate highlights. Unreliable or missing coordinates are handled gracefully.

**Classification:** Known limitation; investigate reproducible application-side errors.

---

# Section E — Report Listing and Status

## DEF-19: AI Processing Status does not consistently reflect mapping state

**QA observation**

The team discussed a previously reported issue with the AI Processing Status column.

There was uncertainty about whether the fix had already been deployed.

The backend changes had reportedly been deployed the previous night, while frontend changes were still being completed.

The tester observed Not Started but could not confirm whether Mapping Required was functioning correctly.

The team suggested changing or removing mapping data in the database to verify the behavior because the UI did not provide a way to delete the mapping.

**Expected behavior**

The report listing should show the correct status based on the actual mapping and processing state.

For example:

- Mapping Required: No valid mapping exists.
- Not Started: Mapping exists, but the monthly report has not been processed.
- Completed: Processing has completed successfully.

**Engineering investigation**

1. Inspect how the backend derives AI Processing Status.
2. Verify behavior when mapping data is absent.
3. Verify behavior when mapping exists but no monthly report has been uploaded.
4. Check completed and failed processing states.
5. Confirm the frontend displays the latest backend status.
6. Check whether stale responses cause incorrect status.
7. Verify deployment versions before retesting.

**Acceptance criteria**

The status column accurately reflects the report's current state across all supported scenarios.

**Classification:** Existing defect under verification.

## DEF-20: Column sorting does not work correctly

**QA observation**

The report listing contained sorting arrows, but the tester reported that some columns were not sorting as expected.

The team mentioned that a fix was expected in the frontend build being deployed.

**Expected behavior**

Sorting controls should work consistently for supported columns.

Columns that should not support sorting should not display misleading sorting controls.

**Engineering investigation**

- Inspect the sorting configuration for each column.
- Verify whether sorting occurs on the frontend or backend.
- Check whether status values are sorted by display label or internal value.
- Confirm that the Actions column is handled appropriately.
- Test ascending and descending sorting.
- Verify the latest deployed build.

**Acceptance criteria**

All supported sorting controls work as expected, and unsupported columns do not present nonfunctional controls.

**Classification:** Reported defect; fix may already be in progress.

## DEF-21: Last Modified does not display time

**QA observation**

The tester was trying to determine when a mapping had been modified.

The UI displayed only the date.

This made it difficult to distinguish multiple updates made on the same day.

The team agreed that showing the timestamp would be useful and suggested adding it to the backlog.

**Expected behavior**

Last Modified should display both date and time in a readable format.

**Engineering investigation**

1. Check whether the backend stores the full modification timestamp.
2. Verify whether the API returns the time.
3. Check whether the frontend truncates the timestamp.
4. Confirm consistent timezone handling.
5. Determine whether historical records contain time information.

**Acceptance criteria**

The UI displays the available date and time accurately without inventing time values for older records.

**Classification:** Agreed enhancement; backlog priority.

## DEF-22: Deal name is missing from processing and review screens

**QA observation**

While navigating between Dell and GMF, the tester pointed out that the screen did not clearly identify which deal was being processed.

The deal ID appeared in the URL, but the business-friendly deal name was not visible.

This made the cross-deal processing problem harder to recognize.

The team agreed that a recognizable deal name should be displayed.

**Expected behavior**

The processing and review screens should clearly display the deal name associated with the current report.

**Engineering investigation**

- Check whether the deal name is available from the existing API.
- Verify the relationship between deal ID and canonical deal name.
- Ensure the displayed name changes correctly when navigating between deals.
- Avoid using stale deal information from a previous screen.
- Check whether the report name and reporting month should also appear.

**Acceptance criteria**

Users can identify the active deal without inspecting the URL.

**Classification:** Agreed UI improvement.

---

# Section F — Internal Messages and Developer Features

## DEF-23: Developer option is exposed to business users

**QA observation**

During the demonstration, a developer-oriented option was visible.

The team explained that the functionality had originally been exposed to demonstrate the framework's rule-based validation capabilities.

The rules are used to verify and normalize extracted values before they are accepted or stored.

Examples include date normalization, minimum and maximum values, and expected ranges.

The team discussed either renaming the option in simple business language or changing its visibility.

**Expected behavior**

The product team should decide whether this functionality belongs in the business-user experience.

If retained, the label should clearly describe its purpose, such as validating AI-extracted values using configured rules.

**Engineering investigation**

- Identify the feature and its intended audience.
- Check whether it is controlled by user permissions or a feature flag.
- Verify whether hiding the UI affects backend validation.
- Confirm that rules continue to execute regardless of whether the developer option is visible.

**Acceptance criteria**

Business users see only the agreed functionality, while rule-based validation continues to work.

**Classification:** UI/product improvement.

## DEF-24: Internal AI messages and unnecessary banners appear

**QA observation**

The testers noticed messages and banners containing internal or technical information.

Some appeared to reference internal processing details that were not meaningful to business users.

The team agreed that these messages were unnecessary and should be removed.

**Expected behavior**

Only messages that help users understand the processing status, required action, or result should appear.

Internal debugging information should remain available through appropriate logs rather than being shown in the business interface.

**Engineering investigation**

1. Identify the components generating the messages.
2. Check whether messages come from the frontend, backend, or AI responses.
3. Separate diagnostic messages from user-facing notifications.
4. Remove unnecessary banners without hiding real errors.
5. Confirm that useful processing and validation messages remain visible.

**Acceptance criteria**

Business users no longer see irrelevant internal messages or banners.

**Classification:** Agreed UI cleanup.

---

# Section G — LlamaParse and Processing Consistency

## DEF-25: Vendor-side caching may reuse failed processing results

**QA observation**

The team reported discovering that LlamaParse performs caching behind the scenes.

They believed that results from a previously failed or problematic processing attempt could be reused for up to 24 hours.

A parameter was reportedly identified that could force fresh processing or reset the relevant cache behavior.

The team intended to incorporate this into the framework.

This was raised as a possible explanation for intermittent issues that were difficult to reproduce.

**Expected behavior**

The framework should use vendor caching intentionally.

A retry should not unknowingly reuse an unsuitable result when fresh processing is required.

However, caching should not be disabled globally without understanding its impact on performance and cost.

**Engineering investigation**

1. Verify the exact LlamaParse caching behavior using the installed SDK and current API.
2. Identify the parameter discussed by the team.
3. Determine whether failed results are actually cached and under what conditions.
4. Check whether retries use the same document and processing configuration.
5. Verify whether the application already passes the parameter.
6. Determine when a forced fresh parse is appropriate.
7. Add logging to distinguish cached results from newly processed results where supported.

**Acceptance criteria**

Caching behavior is documented, retries behave predictably, and the application does not unknowingly reuse unsuitable results.

**Classification:** Technical investigation; the reported 24-hour behavior must be verified.

## DEF-26: Mapping, skills, processing, and results may use inconsistent versions

**QA observation**

Several problems raised during the meeting suggested a possible mismatch between mapping configuration and processing results.

Examples included:

- Approximately 45 mapped attributes but only 3 expected fields.
- Hundreds of attributes appearing unexpectedly.
- Draft and finalized mapping confusion.
- Backend and frontend changes being deployed at different times.

The team also explained that rules may exist in skills files or supporting configuration scripts.

The exact cause of these inconsistencies was not established.

**Expected behavior**

Each processing job should use a clearly identified mapping configuration.

The mapping, generated skills, extraction instructions, validation rules, and final results should remain consistent for that job.

**Engineering investigation**

1. Trace the finalized mapping used when a job starts.
2. Check whether the job stores or references a mapping version.
3. Verify how skills files are generated and selected.
4. Determine whether mapping updates can affect jobs already running.
5. Check whether the frontend displays the same mapping version used by the job.
6. Compare the expected attributes against the extraction instructions and output.
7. Verify that deal-specific configuration is not shared incorrectly.

**Acceptance criteria**

A job's mapping and processing configuration can be identified and traced consistently from submission through final output.

**Classification:** Cross-cutting investigation; not a separately confirmed defect.

---

# Section H — QA Delivery and Tracking

## TASK-27: Defects are not linked to their corresponding stories

**QA observation**

During the meeting, the team initially could not find the reported defects on the expected board.

The tester explained that the defects had been created under a fix version.

However, the defects were not linked to the relevant user stories, making it difficult to understand which feature or development work they belonged to.

**Expected behavior**

Each defect should be linked to the appropriate story or feature, assigned to the relevant release, and visible in the team's QA tracking process.

**Action**

Review the existing defects, link them to their parent stories, and ensure that the board shows the correct testing scope.

**Classification:** QA process task, not an application defect.

## TASK-28: Tickets are not clearly marked ready for QA

**QA observation**

The tester asked that tickets be moved to Ready for QA when their fixes were deployed.

The developer explained that backend changes had been deployed first and frontend changes were still being completed.

The intention was to move tickets to QA only after the complete change was available.

**Expected behavior**

QA should not have to guess whether a fix is available.

A ticket should move to Ready for QA only when the necessary frontend and backend changes are deployed to the testing environment.

**Action**

Establish a clear handoff process and record the deployed version or change reference on each ticket.

**Classification:** Delivery process improvement.

---

# Final Instructions to the Coding Agent

Review all 28 items, but do not assume all 28 require separate code changes.

Some are duplicate symptoms, some are expected vendor limitations, and some are product decisions rather than defects.

Prioritize the investigation in this order:

**Priority 1 — Data correctness and isolation**

- DEF-02 and DEF-03: Cross-deal processing and job isolation.
- DEF-05: Missing expected attributes.
- DEF-14: Withheld values being written into Excel.
- DEF-26: Mapping and processing version consistency.

**Priority 2 — Mapping correctness**

- DEF-06 and DEF-07: Unexpected and ignored attributes.
- DEF-08 through DEF-10: Draft and finalized mapping behavior.
- DEF-19: Incorrect processing status.

**Priority 3 — Review experience**

- DEF-11: Automatic Excel download.
- DEF-12 and DEF-13: Excel highlighting and scrolling.
- DEF-15 through DEF-18: Validation explanations and source highlighting.

**Priority 4 — Performance and remaining improvements**

- DEF-01 and DEF-25: Processing delays and caching.
- DEF-20 through DEF-24: Listing, navigation, and UI improvements.
- DEF-04: Cancellation requirements.
- TASK-27 and TASK-28: QA tracking and deployment handoff.

For each item, provide the following results:

| Field | Required information |
|---|---|
| Finding | Confirmed bug, suspected bug, expected behavior, already fixed, or product decision needed |
| Root cause | Why the issue occurs, supported by code or logs |
| Affected components | Frontend, backend, database, worker, mapping, vendor, or Excel generation |
| Reproduction | Exact steps needed to reproduce the issue |
| Proposed fix | Smallest safe code change |
| Shared impact | Whether the fix could affect other deals or use cases |
| Tests | Unit, integration, or end-to-end tests needed |
| Status | Not started, investigating, fix proposed, fixed, or needs clarification |

**Engineering constraints**

- Follow the existing project structure and coding conventions.
- Keep deal-specific behavior separate from shared framework code.
- Do not introduce deal-specific conditions into foundational components.
- Do not modify production data to reproduce QA issues.
- Use isolated test data and test jobs.
- Preserve existing API contracts unless a change is explicitly required.
- Add regression tests for confirmed defects.
- Do not remove functionality merely because it appears unused; verify dependencies first.
- Avoid broad refactoring while fixing targeted defects.
- Clearly identify which findings require product or business confirmation.

**Expected deliverable**

Produce a consolidated engineering review showing confirmed defects, root causes, recommended fixes, affected files, tests, and unresolved questions.

Group issues that share the same root cause so the team can fix them together.

Do not begin making changes until the initial investigation is complete and the findings are reviewed.





-----------
\

Implementation Instructions for Coding Agent — Aiden X Seller Report Mapping
Objective: Improve the existing Seller Report Mapping workflow to support saving drafts, resuming drafts, editing confirmed mappings, and finalizing new mapping versions.
Important: Work on top of the existing implementation. Do not redesign the application, rewrite the workflow, or introduce a new architecture. Reuse existing components, APIs, and backend logic wherever possible.
1. Preserve the existing user interface
Keep the current Aiden X dark theme and existing page structure.
Specifically, preserve:
The Seller Reports landing page.
The Deal View tabs: Last Mapped Data, Previous Reports, and Client SR Mapping.
The existing field-mapping table.
The existing three-pane reconciliation screen: PDF Fields, Excel Template Preview, and Source PDF.
The current upload and AI mapping workflow.
On the Client SR Mapping tab, retain the existing horizontal information banner.
Within that same banner, display:
Template Name
Asset Class
Total Attributes
Last Modified By and Last Modified Date, combined into one item
Current mapping status and, when applicable, draft progress
Remove the redundant Report Name field.
Do not add separate status cards, multiple horizontal banners, or additional page sections.
2. Support three mapping states
The Client SR Mapping page should distinguish between three states.
State A — No confirmed mapping
Display Mapping Required.
The user should be able to select Set Up Mapping, upload PDF reports, and begin the existing reconciliation workflow.
Do not change the existing monthly-processing status logic unnecessarily.
State B — Confirmed mapping exists, no active draft
Display Confirmed Mapping — Active in the existing banner.
Show the latest confirmed mapping’s modification date and user.
Display Edit Mapping.
When the user clicks Edit Mapping, reopen the existing three-pane reconciliation screen with the confirmed mapping loaded.
All previously accepted, reviewed, and ignored selections must be preserved. Users should only need to review fields they change.
State C — Draft mapping exists
Display Draft Mapping — In Progress in the same banner.
Show the draft’s review progress, such as 40 of 479 fields reviewed or ignored. This is an illustrative count; calculate the actual progress from saved data.
Display Continue Draft.
If a confirmed mapping also exists, keep it active for monthly processing while the draft is being edited.
3. Implement Continue Draft using existing functionality
The coding investigation confirmed that Edit Mapping already attempts to resume a DraftSaved run.
Reuse this logic.
Do not build a separate draft editor or duplicate the reconciliation screen.
When Continue Draft is clicked:
Open the existing three-pane reconciliation screen.
Restore the saved PDF references and mapping candidates.
Restore accepted, reviewed, and ignored fields.
Restore the selected candidates and review progress.
Allow the user to continue editing.
The frontend should distinguish mapping drafts from monthly report-processing drafts. Do not reuse the monthly report’s Continue action.
4. Preserve the existing Save Draft / Save Mapping behavior
The coding investigation confirmed that the reconciliation screen currently uses one button whose label changes automatically.
Keep that behavior.
When some fields remain unreviewed, the button displays Save Draft and saves the current mapping without activating it.
When every field is reviewed or explicitly ignored, the button displays Save Mapping and finalizes the mapping.
Reuse the existing POST /srm/update-markers endpoint and its isDraft behavior.
Do not create new endpoints unless an actual capability gap requires one.
Ensure the button is disabled appropriately while data is loading or saving, and provide clear feedback after successful saves.
5. Handle mapping versions correctly
A confirmed mapping represents the currently active version.
When a user clicks Edit Mapping, the existing confirmed version becomes the starting point for the next set of changes.
Saving a draft must not modify or deactivate the confirmed mapping.
When the user finalizes the draft:
Save the new confirmed mapping version.
Make that version active.
Deactivate the previous confirmed version without deleting its historical artifacts.
Clear the current draft state from the user interface.
Update Last Modified By and Last Modified Date to reflect the newly finalized version.
Restore the Edit Mapping action.
Users must be able to repeat this cycle indefinitely.
Confirmed Version 1 → Edit → Draft → Finalize → Confirmed Version 2 → Edit → Draft → Finalize → Confirmed Version 3.
The interface only needs to expose the current draft and current confirmed version. Do not introduce a version-history screen in this change.
6. Fix the identified edge cases
The coding investigation identified two potential problems.
First: Silent fallback to the legacy editor.
Currently, the reconciliation workflow can fall back to the older draft mechanism if it cannot find the expected SRM run.
This can result in a different editor without the expected PDF highlighting.
Do not allow this fallback to happen silently. Preserve any legitimate legacy workflows, but make sure users editing an SRM mapping either reopen the correct mapping or receive a clear error.
Second: Potential stale mapping candidates.
The investigation identified a possible issue in rowsToMarkerUpdates and the backend merge behavior.
If a field’s selected candidate is cleared, an empty SellerReport list may be interpreted as no change rather than an instruction to remove the previous selection.
Verify this behavior through testing. If confirmed, fix the update semantics so explicitly cleared selections do not leave stale candidates behind.
Do not change unrelated mapping logic.
7. Preserve monthly report processing
Mapping setup and monthly report processing are separate workflows.
Saving a mapping draft must never affect monthly processing.
Monthly processing must continue using the latest active confirmed mapping.
When a new mapping version is finalized, it should be used for subsequent processing. Previously completed monthly reports and their workbook overlays must remain unchanged.
Do not modify the existing monthly report-processing workflow unless necessary to preserve this behavior.
8. Reuse the existing code paths
Start by inspecting the existing implementations, including:
src/app/apps/seller-report/_mapping-upload-flow.tsx
src/app/apps/seller-report/_field-mapping-summary.tsx
Existing mapper status and output hooks.
rowsToMarkerUpdates
Backend apply_marker_updates
Existing DraftSaved and MapperDocsReady handling.
Existing active confirmed mapping lookup.
These are starting points identified during the investigation, not instructions to replace them.
Prefer small, targeted changes.
9. Test the complete workflow
Before declaring the implementation complete, verify these scenarios:
A new deal without a confirmed mapping can enter the existing setup workflow.
A user can review some fields, save a draft, navigate away, and reopen it through Continue Draft.
Reopening a draft restores the exact selected candidates and reviewed or ignored states.
Editing a confirmed mapping preserves previously reviewed and ignored fields.
Changing a small number of fields does not require reviewing all 479 fields again.
Finalizing a mapping activates the new version and clears the current draft state.
The Client SR Mapping banner updates its status, modification details, and available action correctly.
A user can click Edit Mapping again and create the next version.
Saving a draft does not affect the active confirmed mapping or monthly processing.
Clearing a selected candidate does not leave stale mapping data.
Missing SRM runs do not silently redirect users to an unintended legacy editor.
Use the project’s existing test framework. Add focused regression tests for the changed behavior.
10. Implementation boundaries and reporting
Do not redesign the landing page, introduce new tabs, change the visual theme, replace the three-pane editor, or refactor unrelated code.
Before changing behavior that is ambiguous, inspect the current implementation and choose the smallest compatible solution. If a decision could alter existing business behavior, report it rather than making an unsupported assumption.
After implementation, provide:
The files changed and why.
What existing functionality was reused.
Any backend changes.
The test cases executed and their results.
Any unresolved issues or assumptions.
Expected result: A user can create a mapping, save and resume a draft, finalize it into an active version, and repeatedly edit that confirmed version to produce new versions—all within the existing Aiden X interface, without disrupting monthly report processing.




-----

Please perform a **read-only architecture and root-cause review** of AIXL-333 and AIXL-355 in the existing `fad0-dip` codebase. Do not modify any code.

We have already established that uploads are stored in corporate ECS, an envelope JSON file contains `object_key`, PostgreSQL holds the job queue, and the worker retrieves the envelope before processing.

I want you to challenge the current solution and determine whether we can permanently eliminate the failure rather than simply increasing retries.

**1. Envelope storage**

- Why is the envelope JSON stored in ECS instead of directly in the PostgreSQL job record?
- What fields does the envelope contain?
- Which fields are required to start processing?
- Does the envelope contain sensitive or large data that makes database storage unsuitable?
- Is the envelope ever updated or overwritten after initial creation?
- Can two requests write to the same envelope key?
- Does the code validate the complete envelope contents before enqueueing?
- Does the existing write verification use HEAD only, or does it verify the actual JSON body and checksum?

**2. PostgreSQL and worker**

- Inspect the existing `job_queue` schema and worker implementation.
- Can `object_key` and the required processing metadata be stored in the database?
- Can the job details and queue entry be committed in the same transaction?
- Would this eliminate the immediate ECS envelope read?
- What would need to change in retry, resume, recovery, and duplicate-submission handling?
- Identify all existing clients or workflows that depend on the current envelope.

**3. ECS storage behavior**

- Determine whether ECS supports reliable read-after-write consistency for this bucket.
- Can the same object key return different contents across successive GET requests?
- Does the storage client reuse connections?
- Could a stale cache, reused object key, or concurrent overwrite explain the missing `object_key`?
- Can we compare the envelope returned immediately after PUT with the envelope returned by the worker?
- What evidence would distinguish an ECS visibility issue from a code-level overwrite or serialization issue?

Do not label any cause as confirmed unless the evidence demonstrates it.

**4. AIXL-355 error handling**

- Trace where `diagnostic_detail` is created, stored, and retrieved.
- Determine whether the exact failed operation can be investigated using an authorized administrator.
- Check whether application logs survive Kubernetes pod replacement.
- Identify whether we can add stable, non-sensitive error categories without exposing internal details to business users.
- Identify which errors should retry automatically and which should fail immediately.

**5. Compare solutions**

Evaluate these three options:

A. Keep the current design and improve GET verification, retries, and monitoring.

B. Store the required envelope metadata in PostgreSQL and let the worker retrieve it from there.

C. Keep the ECS envelope but use immutable object keys, content verification, and an explicit ready state.

For each option, explain:
- Which failure it prevents
- Which failures can still happen
- Required code changes
- Risks to existing workflows
- Expected effect on processing time
- Whether it is a short-term or long-term solution

**6. Final recommendation**

Recommend the safest solution for a shared document-processing engine used by multiple applications.

Distinguish confirmed findings, reasonable hypotheses, and unknowns.

Provide exact file names and function references. Do not implement anything until I approve the plan.





---=========-----
