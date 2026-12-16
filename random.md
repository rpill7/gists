Implement local Mem0 integration within Raju's existing AI-DLC local development setup.

## Context

We are working on the AI-DLC memory and context management initiative.

Our existing dlc0-mem0-service provides:
- Personal memory saving and retrieval.
- Project-document indexing and retrieval.
- PostgreSQL with pgvector for persistent storage.
- Lumina gateway for memory extraction and 1536-dimensional embeddings.

Raju has introduced an end-to-end local development environment using Docker Compose.

We have now successfully validated:
- Docker CLI and Colima.
- PostgreSQL 16 with pgvector.
- 1536-dimensional vector storage, cosine search and HNSW.
- Real Lumina gateway connectivity.
- 29/29 memory and project-document integration checks against both main and dev.

Our objective is to make memory available within Raju's local setup without depending on hosted memory services or databases.

## 1. Branch and repository preparation

- Discover the relevant repositories, directories, configuration files and repository instructions yourself.
- Fetch the latest changes and verify that Raju's local setup PR has landed on main.
- Confirm that the remaining Docker image pulls and registry checks work.
- Create a new independent branch from the latest dlc0-portal main, preferably feat/local-memory-integration.
- Preserve all existing working changes and PR branches.

This implementation must be a separate PR. Do not add changes to PR #261, #278, #7 or Raju's existing PR.

## 2. Local PostgreSQL

- Keep Raju's existing PostgreSQL container and database unchanged.
- Introduce a separate PostgreSQL 16 container using the verified pgvector image.
- Use a persistent Docker volume.
- Automatically initialize the context_engine database, vector extension, mem0 schema, runtime roles and required permissions.
- Make initialization repeatable and safe.
- Reuse the memory service's existing automatic table and index creation.

Follow the existing local setup conventions. Do not modify or reset existing database volumes.

## 3. Local Mem0 service

- Integrate the existing dlc0-mem0-service from main into Raju's Docker Compose setup.
- Reuse the existing service implementation rather than duplicating its logic.
- Connect it to the new local PostgreSQL container.
- Configure health checks, startup dependencies and persistent storage.
- Generate separate local API keys for personal memory and project documents.
- Make memory optional so Raju's original setup continues to work without memory enabled.

Prefer keeping all necessary changes within the portal's existing local development configuration. Only propose memory-service repository changes if genuinely required.

## 4. Lumina gateway

- Reuse the existing approved Lumina gateway configuration and credentials.
- Use real gateway calls for memory extraction and embeddings.
- Retain the existing 1536-dimensional embedding configuration.
- Do not introduce local embedding models, mock embedding services or additional gateways.
- Follow the existing local environment and secret-management conventions.
- Never commit or expose credentials.
- Provide a clear configuration or connectivity error when required gateway credentials are missing or invalid.

## 5. Portal integration

- Configure the local portal to connect to the local Mem0 service.
- Reuse the existing personal-memory implementation available on main.
- Preserve session-derived user identity and memory isolation.
- Configure the existing project-document service connection.
- Do not add new project-document lifecycle or retrieval hooks as part of this PR.
- Do not introduce new MCP tools, sandbox network access or authentication changes.

Everything should remain local except the explicitly configured Lumina gateway.

## 6. Local setup experience

Extend Raju's existing startup scripts and environment configuration so developers can easily:

- Enable or disable memory.
- Start, stop and restart the local memory components.
- Configure their approved gateway credentials.
- Check service health.
- Run repeatable memory validation tests.

Do not introduce a separate development setup or unnecessary scripts if Raju's existing ones can be extended.

Update the existing README and local setup documentation where appropriate. Do not create additional Markdown report files.

## 7. End-to-end validation

Actually start and test the integrated local environment using Colima and Docker Compose.

Validate:
- Existing local setup with memory disabled.
- Local PostgreSQL and Mem0 startup.
- Real Lumina extraction and embeddings.
- Personal memory saving through SuperChat.
- Memory retrieval across new conversations.
- Isolation between two synthetic users.
- Memory relevance and prompt-size controls.
- Actual memory included in the outgoing model context.
- Persistence after service restart.
- Chat behavior when memory or PostgreSQL is unavailable.
- Project-document indexing, searching, replacement and deletion through the existing APIs.
- Separate authentication between personal memory and project documents.
- No unintended connections to hosted memory services or databases.

Use synthetic test data. Clearly distinguish real end-to-end tests from direct API tests and mocked tests.

## 8. Implementation boundaries

Keep this PR focused exclusively on local memory integration.

Do not expand the scope to include:
- Main/dev memory-service reconciliation.
- Context Manager development.
- Artifact classification or DLP.
- Understand integration.
- Execution memory.
- Production or DEV deployment changes.

If you identify unrelated issues, report them separately rather than expanding the implementation.

## 9. Final delivery

Once implementation and testing are complete, provide:

- Branch name and base commit.
- Repositories and files changed.
- How developers can enable and start memory locally.
- Required environment variables and configuration.
- Tests executed and their results.
- Any remaining limitations or blockers.
- Proposed PR title and description.

Do not push, raise the PR or merge anything until I have reviewed the implementation and test results.

If a required dependency fails, stop and report the blocker rather than bypassing security controls or claiming successful integration.
