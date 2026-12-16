
Before proceeding with the local Mem0 integration, verify the following two dependencies:

1. PostgreSQL with pgvector
   - Check whether pgvector/pgvector:pg16 can be pulled on my local machine from an approved Docker registry, using the existing corporate proxy and certificate configuration.
   - If unavailable, check whether the image exists in the RBC Docker mirror.
   - Start a temporary, isolated container and verify that the vector extension can be enabled and supports storing and searching 1536-dimensional embeddings.
   - Do not modify Raju's existing PostgreSQL container or volumes.

2. Lumina gateway
   - Using our existing approved gateway configuration, verify that we can access the extraction model through /v1/chat/completions and the embedding model through /v1/embeddings.
   - Confirm that the embedding response contains 1536 dimensions.
   - Use minimal synthetic inputs and do not expose credentials in logs or output.

Clean up any temporary test containers and report the results, including any blockers.

Do not modify repository files, existing containers, PR branches or deployment configurations.
