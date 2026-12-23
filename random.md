The previous portal project-document configuration PR has
been approved. Let's proceed with Layer 2 DEV verification.

Please use your existing GitHub Enterprise and OpenShift
access to perform the following checks.

STEP 1 — Verify deployment

- Identify the PR associated with
  feat/project-docs-ocp-config-cm.
- Confirm whether it is approved, merged and deployed.
- Verify the running portal image against the merged commit.
- Confirm all relevant pods are healthy.
- Confirm the project document Vault mappings are deployed.
- Check PROJECT_DOCS_ENABLED in the portal and Mem0 service.
- Confirm PROJECT_DOCS_API_KEY is configured without
  displaying its value.
- Verify the portal is using the correct Mem0 service URL.

If anything is missing, explain exactly what I need to do.

STEP 2 — Prepare for indexing verification

Once configuration is confirmed, prepare to monitor
the portal and Mem0 logs while I manually create and
approve a synthetic BRD or PRD through the Projects UI. (not sure how I could do this but go thru the current code and tell me what to do on the UI ? I'll go into the projects tab and have mem0 project which is already there) what am I supposed to do there ? I don't have a BRD or PRD, if needed and incase if I need to upload that to the UI, can you create a document and then save it in the Downloads folder or somewhere so that I can copy those, etc.? 

Watch for:
- project_docs.sync_indexed
- Document processing and indexing requests
- Successful Mem0 project-docs responses
- Indexing failures or authentication errors
- Document version and indexed status, where available

Confirm whether the approved document is actually
searchable using the existing authorized service interfaces.

STEP 3 — Check retrieval implementation

Independently confirm the current status of the work
associated with Issue #343.

- Has it been implemented locally?
- Has a PR been created?
- Has it been merged and deployed?
- Does project chat actually call findRelevant()?
- Are retrieved passages included in the model request?
- Are document name, version and section references supported?

RULES

- DEV environment only.
- Read-only verification initially.
- Do not merge, deploy, restart pods, change Vault or
  modify code without my approval.
- Never print secrets, tokens or document contents.
- Do not repeat the previous architecture investigation.
- Reuse existing functionality.
- Focus exclusively on Layer 2.

Report the results as PASS, FAIL or BLOCKED.

Tell me when I am ready to begin the manual UI test
and give me one instruction at a time.
