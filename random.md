We have merged the following two PRs into main:

- dlc0-agent-workflows PR #53
- dlc0-portal PR #358

Both address duplicate personal memory injection in Layer 1.

Please perform a read-only verification of the DEV OpenShift environment using oc.

1. Identify the correct cluster and namespaces.
2. Verify that both PRs have successfully deployed by comparing the running image versions with the merged commits and build results.
3. Confirm all relevant pods are healthy and running the expected versions.
4. Verify connectivity between the portal, agent-workflows and Mem0.
5. Check whether personal memory is enabled and identify any configuration issues.
6. Review the merged changes and identify which log entries or traces can confirm whether memory is being injected once or multiple times.
7. Prepare to monitor the relevant logs while I perform manual UI testing.

Do not modify any configuration, restart pods, deploy anything or change code. Do not print secrets, tokens or personal memory contents.

Report what is verified, what remains unverified and whether we are ready for UI testing. If existing logs cannot prove the injection count, tell me explicitly.

Focus exclusively on Layer 1.
