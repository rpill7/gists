o, just to give everyone a quick overview, we've been working on memory and context management across four different layers.

The first layer is personal memory. We've integrated Mem0 directly into SuperChat, so users don't have to explicitly ask the system to remember something or invoke an MCP tool. It automatically identifies useful information, such as user preferences, stores it in PostgreSQL and recalls it across conversations.

The second layer is project context. This is more of a RAG-based approach, where we take the documents associated with a project, index them and retrieve relevant information whenever we're having a project conversation, generating requirements or preparing instructions for coding agents. This knowledge is shared at the project level, rather than being tied to an individual user.

The third layer is codebase understanding. Instead of rebuilding Understand, we're leveraging the existing functionality. Whenever a codebase overview is published, we automatically index it through the same project document retrieval service. We've also built a separate Understand MCP implementation to expose codebase knowledge to agents, but we're keeping that separate until we align with Ryan's enterprise implementation.

The fourth layer is agent execution memory, which is essentially remembering what an agent previously worked on, what was completed, what decisions were made and what is still pending. We've investigated this, but implementation is deferred for now.

What I've been focusing on most recently is the Context Manager, which sits above these layers. Previously, each part of the application independently decided how much information to send to the LLM. We've now introduced a common component that manages that centrally, based on the persona, the task and the available context space.

For example, a project manager might need more business requirements and documentation, whereas a developer might need more codebase information. Those allocations are centrally configurable, and if a particular source doesn't have useful information, we redistribute that space to other eligible sources.

The foundation is now built across chat, document generation and coding-agent build preparation. We're currently going through review and validation in Lyra before adapting these capabilities to DLC0.



<img width="982" height="955" alt="image" src="https://github.com/user-attachments/assets/536d18a4-2e85-422e-97e9-e38419915d45" />

This is the overall direction, not a claim that all four layers are already connected and running. Layer 4 and the new Understand MCP integration are still pending.
3. What exactly is the Context Manager?
Suppose a developer asks:

"Can you implement an authentication mechanism for this application?"

Previously, each part of the portal had its own rules for how much information to pass to the LLM. Some documents were shortened at fixed character limits, regardless of how important they were.

With the Context Manager, we have a common component that decides how to use the available space intelligently, based on configurable rules.

<img width="938" height="751" alt="image" src="https://github.com/user-attachments/assets/33302a5a-9a86-43b6-aed3-2194fdeb44ca" />

The intention isn't necessarily to reduce the number of tokens on every request. It's to make better use of the available tokens, avoid unnecessary duplication and prevent important information from being silently cut off.
4. How does persona-based allocation work?
These are the starting values we've configured.

<img width="963" height="775" alt="image" src="https://github.com/user-attachments/assets/198195ff-3f43-4578-a9bd-b289e1243e31" />

For example, if it's a brand-new application — a greenfield project — there may not be an existing codebase. Instead of wasting the space reserved for codebase context, the manager redistributes it to other eligible sources.

Similarly, if the user doesn't have any relevant personal memories, we don't unnecessarily fill that space.

These percentages are our starting values. We can sit down with Sandeep and adjust them without rewriting the Context Manager.
