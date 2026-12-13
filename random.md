We have completed most of the memory and Context Manager implementation in LRA0/Lyra. Our next objective is to bring these capabilities into DLC0 while respecting the existing enterprise architecture.

**1. Repository access**

Before accessing any DLC0 repository, read the CLAUDE.md file inside the local dlc0-portal repository. It contains the instructions for accessing GitHub Enterprise (GHE), including how to authenticate, fetch, clone, pull and push.

Follow those instructions. Do not assume that DLC0 repositories use the same GitHub host or authentication as LRA0.

Review the latest code, relevant feature branches and open or recently merged PRs in:

- dlc0-portal
- dlc0-mem0-service
- dlc0-context-engine
- dlc0-mcp
- dlc0-agent-workflows
- dlc0-orchestrator and Kitaru executor, if relevant

This is a read-only investigation. Do not push, merge, deploy or modify any existing branches. Do not expose credentials.

**2. Use our existing Lyra implementation as the reference**

Review the following work in LRA0:

- Memory service PR #15: PostgreSQL persistence.
- Memory service PR #17: Project document indexing and retrieval.
- Portal PR #51: SuperChat personal memory.
- Portal PR #55: Precedent material retrieval and Understand published overview integration.
- Portal PR #56: Persona-based Context Manager.
- Portal PR #57: Gateway output-limit handling.
- The separate Understand MCP implementation on feat/understand-mcp, including its latest PR status if one exists.

Review the actual changes, not just the PR descriptions. Remember that #56 and #57 are still pending review, so treat them as reference implementations rather than approved enterprise changes.

**3. Layer 1 — Personal memory**

We believe a DLC0 personal memory PR has already been raised and is awaiting approval.

- Find that PR and confirm its number, branch, review status and CI results.
- Check whether recent DLC0 changes affect the implementation.
- Confirm which conversational paths actually use personal memory.
- Verify compatibility with the current DLC0 memory service and enterprise authentication.
- Identify any remaining integration or testing gaps.

Do not create another Layer 1 PR or modify the existing PR at this stage.

**4. Layer 2 — Project context and precedent material**

Review how DLC0 currently handles:

- Document uploads and text extraction.
- Project document storage.
- Jira, Confluence and other context sources.
- Document indexing, replacement, deletion and retrieval.
- Project chat, requirements generation and coding-agent context.

Determine whether the project-documents APIs we built are already available in dlc0-mem0-service.

Identify what is missing on the portal or context-engine side and where the integration should live.

Project knowledge must be shared among authorized project members, not scoped to the uploader. Personal conversations and personal memory must remain private.

Do not create a second document management system if the enterprise team already has one under development. Identify the relevant branches, PRs and dependencies.

**5. Layer 3 — Understand and MCP**

Review Ryan's latest implementation, particularly feat/ep005-understand, feature 015 and any newer branches or merged changes.

Compare the enterprise Understand MCP tools with our Lyra implementation.

Identify:

- Existing tools and their capabilities.
- Project-level authorization and signed user identity.
- Multi-repository support and commit SHA tracking.
- How coding agents access Understand inside microVMs.
- Whether the executor-side MCP integration is complete.

Prefer reusing the enterprise Understand MCP rather than introducing another competing MCP server.

Also identify any useful enterprise capabilities we could eventually bring back into Lyra.

**6. Context Manager**

Compare our Lyra Context Manager in backend/app/services/context/ with the existing DLC0 context preparation and agent execution architecture.

Preserve the following design principles:

- Centrally configurable persona weights.
- Different allocations based on persona, task and project type.
- Token-based budgeting rather than independent fixed character limits.
- Redistribution of unused space among eligible sources.
- Protection of mandatory requirements and system instructions.
- Removal of duplicate context.
- Reserved space for tool results and model responses.
- Personal memory excluded from shared artifacts and coding-agent build briefs.
- Authorization enforced independently of persona selection.
- Content-free timing and token-usage logs.

The current Lyra persona weights and token limits are configurable starting values, not finalized enterprise standards.

Determine where this logic should live in DLC0: portal, agent-workflows, context engine or a shared component. Clearly distinguish initial context preparation from context management during agent execution inside the microVM.

Do not blindly copy the Python implementation into the TypeScript portal. Reuse the design and adapt it to the enterprise architecture.

**7. Gateway compatibility**

Check whether DLC0 already handles output token limits correctly. Only recommend porting the equivalent of PR #57 if the same problem exists.

Do not spend additional time investigating RouteX, unavailable GPT models or unrelated gateway functionality.

**8. Return an actionable integration plan**

For each layer and the Context Manager, provide:

- What already exists in DLC0.
- What we built in Lyra.
- What can be reused.
- What needs to be adapted or implemented.
- The repository and files where changes would belong.
- Dependencies and potential conflicts with other developers.
- Which changes can be prepared independently while Layer 1 awaits approval.
- Recommended separate PRs and their implementation order.
- Required testing and remaining blockers.

Separate verified code findings from assumptions and untested runtime behavior.

Keep Layer 4 agent execution memory out of scope for now.

Do not implement anything yet. Do not create Markdown files, change repository configuration, modify Vault or GitOps, or open any new PRs.

Return the complete comparison and recommended plan directly in the conversation so we can review it and then proceed with implementation one piece at a time.
