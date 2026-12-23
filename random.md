Let's proceed with completing Layer 2.

We have already established the gaps. Do not perform
another architecture investigation.

Start with the portal configuration changes.

1. Review the existing local-only project document
   configuration branch against the latest ghe/main.

2. Confirm whether any newer PR or branch has already
   addressed these configuration gaps.

3. Prepare the minimum required portal configuration
   changes for project document indexing in DEV. And suggest: if any variable in the world needs to be set to true and maybe the pod needs to be restarted or something like that, then we could do that because you have access to the OpenShift cluster CLI I update the world. We should be able to do that 

4. Confirm the required PROJECT_DOCS_ENABLED setting,
   service URL and dedicated project document API key
   mapping.

5. Tell me exactly what I need to configure in Vault,
   including the expected secret name and location.
   Do not display or hardcode secret values.

6. Keep other environments unchanged and preserve
   existing Layer 1 functionality.

7. Run the relevant tests and configuration validation.

8. Prepare the changes locally for my review.
   Do not push, deploy or modify the cluster yet.

Separately, identify the exact remaining changes for
Issue #343 to connect findRelevant() to project chat.

We will implement that immediately after the
configuration changes.

Reuse our existing RAG implementation. Do not rebuild
document indexing, embeddings or storage.

No Layer 3, Context Manager redesign or other unrelated
changes.
