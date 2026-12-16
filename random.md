Let's continue without OpenShift access. Do not wait for
pod logs.

I want a complete source-code investigation against the
latest ghe/main across all relevant DLC0 repositories,
followed by local runtime verification using Raju's setup.

1. Trace the complete SuperChat request lifecycle, from
   the user sending a message through the portal, agent
   workflows, executor, microVM and model response.

2. Identify every memory retrieval, injection and saving
   operation, including the exact files, functions and
   conditions that trigger them.

3. Investigate agent-workflows/memory.py thoroughly.
   - Where is it called?
   - Is it enabled by default?
   - What configuration activates it?
   - Does it serve any other use case besides SuperChat?
   - Is it legacy code?
   - Is it compatible with our current Mem0 API?

4. Inspect all deployment configuration available in Git,
   including Helm, ConfigMaps, environment-specific
   overrides and deployment pipelines for DEV and UAT.
   Do not expose secrets.

5. Using our working local Docker setup, reproduce the
   current main branch behaviour and trace actual Mem0
   calls for a single chat message.

6. Verify whether memory is retrieved twice or injected
   twice into the final prompt. Distinguish legitimate
   profile and semantic search calls from duplication.

7. Evaluate whether we should:
   - Leave the existing implementation untouched.
   - Remove redundant workflow-level memory retrieval.
   - Introduce a mechanism to prevent duplicate retrieval.
   - Centralize retrieval in our future Context Manager.

Recommend the simplest solution considering backward
compatibility and our long-term architecture.

Separate source-code findings, locally verified behaviour
and anything that genuinely requires DEV access.

Do not modify code, commit, push or create a PR.
