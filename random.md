vision	Our implementation
Agents should understand all reference material associated with a project.	Store and search project-specific documents.
Users should be able to bring in Jira, Confluence, meeting notes and other documents.	Build a common document indexing service that can eventually accept all these sources.
Agents should use relevant precedent material when building applications.	Automatically retrieve relevant document sections before agents perform their tasks.
Users should be able to select which reference material to use.	Support filtering by selected document IDs.
Reference material should remain up to date.	Support document replacement, change detection and re-indexing.
Understand the existing codebase.	Reuse Ryan's Understand functionality and index its published documentation.
Avoid rebuilding existing capabilities.	Reuse the portal, PostgreSQL, Lumina Gateway and existing memory service.
