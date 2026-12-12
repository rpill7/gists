Good findings. This confirms that our Layer 2 storage design is aligned with the intended architecture. Project knowledge should be shared across authorized project members, while personal memory and individual chat conversations should remain private.

Proceed with the following:

1. Add permanent role-matrix regression tests so we can preserve the findings from this investigation.

2. Investigate the smallest safe change that allows authorized project members to use project chat and retrieve shared project knowledge without exposing the owner's historical conversations or allowing members to modify each other's conversations.

3. If this requires a database schema change, explain exactly why, what columns are required, and how existing conversations would be handled. Do not implement the schema change yet.

4. Document the existing viewer permission issues separately, including document modification, requirement creation and Understand graph deletion.

5. Leave attachment download permissions, manual project memory, personal memory and the project document storage architecture unchanged for now.

6. Identify any implications for the DLC0 implementation so that we don't repeat these permission issues in the enterprise portal.

Do not push, deploy or modify existing permissions yet. Report the recommended approach, test results, affected files and any decisions required from me.
