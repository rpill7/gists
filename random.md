Go ahead with the minimal RouteX TLS configuration fix.

All three RouteX environment variables are now configured in my local .env.

- Create a separate branch off the latest lyra.
- Update the RouteX client to reuse the portal's existing TLS configuration and approved corporate certificate trust settings.
- Ensure certificate verification remains enabled. If an approved corporate CA certificate is required, tell me what needs to be configured.
- Do not introduce an authentication bypass or disable certificate verification.
- Add regression tests covering the HTTPS connection, certificate verification and existing fallback behavior.
- Restart the local backend and validate RouteX through the actual application without the temporary test wrapper.
- Confirm that authentication, model selection and streamed chat responses work.
- Confirm that the fallback to Claude Sonnet 4.6 still works when RouteX is unavailable.

Keep this change independent of Context Manager PR #56 and the gateway output-limit fix.

Do not change RouteX's model-selection logic, Mem0, Understand, PostgreSQL, Vault or GitOps.

Do not investigate unavailable GPT models.

Commit the fix locally if the tests pass, but do not push, merge or deploy anything.

Return the results directly in the conversation. Do not create Markdown files.
