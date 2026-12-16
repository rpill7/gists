I want to close the remaining DEV runtime verification
before making any further code changes.

Check whether you now have access to the correct DEV
OpenShift cluster.

Perform a read-only investigation.

1. Confirm the deployed portal image corresponds to
   main commit a740fa08 or a newer commit containing #261.

2. Check whether memory is enabled in the running portal
   and agent-workflows pods. Do not expose secret values.

3. Let me know when you're ready. I'll send a test
   message through SuperChat in DEV.

4. Trace that request across portal, agent-workflows
   and Mem0 pod logs.

5. Confirm who retrieves memory, who saves it, whether
   duplicate retrieval occurs and whether the final
   prompt contains duplicate memories.

6. Distinguish intentional profile and semantic search
   calls from duplicate retrieval.

7. Report any missing evidence or logging limitations.

Do not change code, deployments or configuration.
Do not create another PR yet.
