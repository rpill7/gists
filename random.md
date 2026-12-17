Prepare the dev branch variant locally as well, but do not
push or deploy anything yet.

Before we proceed with the three proposed PRs, I want to
simplify the deployment strategy and avoid unnecessary PRs.

1. Investigate which dlc0-mem0-service deployment the DEV
   portal actually connects to.

   Trace the deployment pipelines, service names, OpenShift
   routes, image tags and branch-specific deployment naming.

   Determine whether main and dev deploy separate instances
   or overwrite the same instance.

   If you cannot confirm this from code, tell me exactly
   what non-sensitive information you need from me.

2. Prepare the minimal dev-based change to enable project
   documents in DEV, reusing the existing configuration
   and Vault mapping.

3. For the portal, investigate moving PROJECT_DOCS_ENABLED
   into ConfigMap with a default of false, keeping only
   PROJECT_DOCS_API_KEY in Vault.

   Follow existing repository conventions and explain any
   trade-offs before changing the prepared approach.

4. Investigate whether we can avoid duplicating the entire
   base secret mapping in the service's DEV overlay.

   Avoid introducing configuration that will become
   difficult to maintain.

5. Confirm whether all three proposed PRs are necessary,
   or whether we can simplify this based on the actual
   deployment strategy.

6. Prepare a small, reusable DEV integration test script
   for the project documents API using synthetic data.

   It should read credentials from environment variables,
   never print secrets, use a unique test project, and
   clean up only its own test data.

   Do not execute it against DEV yet.

I will independently verify the Vault entries and database
permissions.

Do not push, deploy, merge, modify Vault or change any
database permissions.

Do not start automatic indexing or chat retrieval yet.

Give me your final recommended minimum set of PRs and
their deployment order.
