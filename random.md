Can we support both local and hosted Mem0 through the existing configuration?

For local mode, confirm that env.sh automatically clones and builds dlc0-mem0-service when required.

For hosted mode, can developers simply provide the deployed Mem0 service URL and API keys without cloning the memory repository or starting PostgreSQL locally?

Check whether our existing configuration already supports this before introducing any new changes.

Keep memory disabled by default and never automatically fall back to the hosted service.
