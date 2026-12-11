Now, whenever an authorized user uploads a project document:
- The portal saves the original document and extracts its text.
- The extracted text is sent to our memory service in the background.
- The memory service splits the text, generates embeddings and saves them in PostgreSQL.
- If the document is replaced or deleted, the indexed information is updated accordingly.
- Understand-generated documents are also indexed automatically when published.
