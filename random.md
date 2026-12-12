Continue from the existing DLC0 portal branch feat/superchat-personal-memory.

Following our discussion internally, we are delivering Layer 1 first. Layers 2 and 3 will be handled through separate PRs later.

The immediate goal is to finalize personal memory and prepare the PR.

### 1. Confirm chat routing

- Check the latest ghe/main and relevant active branches.
- Identify which chat execution path the current DLC0 UI actually uses.
- Ensure personal memory works through the active chat routes.
- Review the orchestrator /v1/chat path and determine whether it requires integration.
- Avoid duplicate memory retrieval and storage.
- Check for overlap with Jacob's and Ryan's changes.

### 2. Finalize personal memory behavior

- Retrieve relevant memories automatically before the agent processes the request.
- Store memories asynchronously after successful conversation completion wherever the existing architecture supports it.
- Investigate the start-and-poll path, which currently stores memory when a run is accepted rather than completed.
- Derive the memory identifier consistently from the authenticated server-side LAN ID.
- Ensure credential screening covers both user messages and any included assistant context.
- Preserve existing conversation history, prompt limits, authentication and routing.
- Ensure chat continues normally when memory is unavailable.

Do not introduce unnecessary architectural changes.

### 3. Test against the deployed memory service

Srijit helped deploy the DLC0 memory service to OCP, and we now have an endpoint.

Identify the correct service URL and required authentication configuration.

Validate actual memory storage and retrieval using synthetic test data.

Where possible, validate:

- Automatic memory storage.
- Recall across new conversations.
- Separation between two authenticated users.
- Asynchronous storage.
- Search and write latency.
- Failure handling.

Investigate any endpoint or authentication issues without weakening security or exposing secrets.

If live testing is blocked by missing configuration, tell me exactly what is needed.

### 4. Prepare the PR

Run the relevant tests and compare the results against the base branch.

Review the changes for unnecessary code, duplicate clients and unintended changes to existing functionality.

Commit any necessary fixes to the existing feature branch.

Provide:

- Final implementation summary.
- Files changed.
- Test results.
- Live integration results.
- Required environment variables and Vault configuration.
- Remaining limitations.
- PR title and description.
- Required GitHub issue reference.

Do not push until I confirm.

### Out of scope

- Layer 2 precedent material.
- Layer 3 Understand.
- Layer 4 agent execution memory.
- Shared project chat permission changes.
- Document upload and extraction.
- Context manager.
- Changes to the underlying memory service unless a genuine compatibility issue is identified.

Do not merge or deploy anything.

Keep this PR strictly focused on DLC0 SuperChat personal memory.
