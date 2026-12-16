We have already merged our memory changes into main. I want
to verify the actual memory execution flow after the merge.

This is a read-only investigation. Do not modify any code,
configuration, deployments or existing PRs.

1. Verify the latest main branch across:
   - dlc0-portal
   - dlc0-agent-workflows
   - dlc0-mem0-service
   - Executor and sandbox repositories, where relevant.

2. Confirm which memory changes are present on main and
   whether those exact changes are deployed to DEV.
   Check deployment pipelines, image tags and running pod
   versions wherever accessible.

3. Trace a single SuperChat request from the portal through
   agent workflows, the sandbox and the model.

4. Investigate memory.py in dlc0-agent-workflows.
   - When is it invoked?
   - What configuration enables it?
   - Is it enabled in DEV?
   - Does it independently retrieve memory even when the
     portal has already injected memory into the prompt?

5. Check the live DEV pod logs and runtime configuration
   if you have authorized access. Never print secrets.

   Correlate a single request across the portal, agent
   workflows and Mem0 service using request IDs and timestamps.

6. Verify:
   - Who retrieves memory?
   - Who saves memory?
   - How many Mem0 calls happen per chat message?
   - Are memories duplicated in the final model prompt?
   - Does the microVM directly communicate with Mem0?
   - Are there unnecessary embedding or LLM calls?

7. If cluster access is unavailable, reproduce the deployed
   configuration locally wherever possible and give me the
   exact read-only commands to verify the remaining questions
   in OpenShift.

Clearly separate what is confirmed from source code,
what is confirmed at runtime and what remains unverified.

If duplicate retrieval exists, recommend the smallest
backward-compatible fix as a separate PR.

Do not implement anything yet.
