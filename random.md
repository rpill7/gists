Proceed with Option 2 — Double memory injection.

Start with agent-workflows, followed by the portal.
I agree with the two-PR approach for backward compatibility.

Follow the detailed instructions in my previous prompt.

Ensure:
- Personal memory is retrieved only once.
- Memory-off settings are respected everywhere.
- Direct agent execution continues to work.
- User and project isolation are preserved.
- The solution is compatible with our future Context Manager.
- Existing Layer 2 functionality remains unchanged.

Implement and test both changes locally first.

Do not push, open PRs, merge or deploy yet.
Show me the implementation, test results and recommended
deployment order before proceeding.

Keep chat retrieval (#343), DEV configuration and issue
reopening separate. We will address those subsequently.
