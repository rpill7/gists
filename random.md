I have now added the following variables to my local portal .env:

- ROUTEX_ENABLED=true
- ROUTEX_API_KEY

Please proceed with validating the RouteX integration.

1. Confirm that all required RouteX environment variables are available, including ROUTEX_URL. Reuse the existing configuration wherever possible.
2. If any variable is missing, provide its exact name, expected value or Vault location so I can configure it.
3. Verify RouteX connectivity and authentication using the existing configuration.
4. Confirm that RouteX no longer returns 401 Unauthorized from the local portal.
5. Send a few synthetic test requests and verify which model RouteX selects.
6. Confirm that the selected models are available through our existing LLM gateway and that chat responses work.
7. Verify that Claude Sonnet 4.6 remains the fallback if RouteX is unavailable.
8. Report any additional configuration required for the deployed Lyra portal, since my local .env changes do not automatically update Kubernetes.

We are not interested in adding or supporting unavailable GPT models at this point.

Do not print API keys, tokens or other credentials. Do not modify Vault, GitOps, authentication logic or deployments.

Keep the Context Manager feature flag disabled for now.

Do not push, merge or create any additional PRs yet.

Return a simple report directly in the conversation showing what works, what is missing, the selected models, response latency and any remaining blockers. Do not create Markdown files.
