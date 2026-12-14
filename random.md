For Layer 2, the underlying document indexing and retrieval capability has already been built and tested in Lyra. We've also confirmed that the same service implementation is available in DLC0.

What I'm currently working on is connecting that service to the enterprise portal, so whenever someone adds reference material to a project or generates requirements, we can retrieve the relevant information automatically.

From a development perspective, I'm not blocked. I can continue using the existing project documents and reference materials.

There are a few dependencies for the complete integration. One is connectivity to Jira and Confluence, including the QTS instances. The second is the decision on where generated artifacts will be stored. The third is the project collaboration and permissions model, particularly when we have multiple users, repositories and application codes within the same project.

None of these prevent me from continuing with the core functionality. They determine how we extend it and make it available securely to users.

In parallel, I'm working on the Context Manager, which sits above these layers and determines what information to send to the LLM based on the persona, task and available context space.
