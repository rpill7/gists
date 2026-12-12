
# Task 3B — Understand MCP Cleanup and Integration Readiness

Continue on the existing feat/understand-mcp branch.

The initial Understand MCP implementation looks good. Before proceeding with integration, address the following.

## Tool naming

Since this is a dedicated Understand MCP server, simplify the tool names:

- understand_list_projects → list_projects
- understand_overview → overview
- understand_search → search
- understand_relationships → relationships
- understand_impact → impact

Keep the server identity as Understand. Check whether our consuming applications can distinguish tools with identical names across different MCP servers.

Update tool descriptions, tests, README and examples accordingly.

## Ryan's implementation

Ryan's work is likely in the DLC0 portal rather than the Lyra portal.

Our previous investigation identified feat/ep005-understand in the DLC0 repository.

Inspect the latest available implementation in read-only mode to understand potential overlap, API differences and future integration requirements.

Do not modify or port anything into DLC0 yet.

## Code quality and dependencies

Review the implementation for redundant code, unnecessary abstractions and proper reuse of the HTTP client.

Review the FastMCP dependency declaration. Align it with the version actually tested, rather than claiming compatibility with untested older versions.

Verify that insecure HTTP configuration is restricted to approved local testing.

Review authentication for MCP discovery and tool invocation. Do not weaken authentication or expose project information through unverified tokens.

## Project authorization

I understand that the current service API only authorizes by appcode and namespace and cannot access UI-created portal projects.

Document the smallest appropriate changes needed to support verified user identity and project-level authorization.

Review whether the existing platform authentication can support this without introducing a new authentication system.

Do not implement a new token issuer, invent project mappings or modify Understand backend APIs yet.

Keep the existing SuperChat Understand tools unchanged until this is resolved.

## Validation

Rerun all existing tests, including actual MCP discovery and invocation with the simplified tool names.

Clearly distinguish real local tests, mocked tests and untested deployed functionality.

Keep Understand MCP separate from the Mem0 service.

Commit the completed work locally and provide the commit ID, test results, limitations and remaining integration dependencies.

Do not push, merge or deploy. Do not modify the Context Manager branch or work on Layer 4.






<img width="1013" height="915" alt="image" src="https://github.com/user-attachments/assets/34978f0b-c0c1-4528-ad7b-0bcbc4b61ee4" />
