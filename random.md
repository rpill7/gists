Hey, could you please review and approve these two PRs when you get a chance?

We identified an issue where both the portal and agent-workflows were independently retrieving personal memory from Mem0, resulting in duplicate information being passed to the LLM.

These changes ensure personal memory is included only once and that agent-workflows respects the portal's memory setting during automatic retrieval. The changes have been tested locally.

Agent-workflows needs to be deployed first, followed by the portal, for compatibility.
