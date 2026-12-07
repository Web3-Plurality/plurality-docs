---
description: 'Definitions of Plurality terms: memory bucket, AI Context Flow, Memory Studio, MCP, Open Context Layer, Personal Access Token, OAuth 2.1 DCR and more.'
---

# Plurality Glossary

> **TL;DR** Short definitions of the terms used across the Plurality docs.

**AI Context Flow.** Plurality's product for capturing, organizing and sharing context with AI. It has three parts: [Memory Studio](../ai-context-flow/memory-studio.md), the [browser extension](../ai-context-flow/browser-extension.md) and the [AI Context Flow MCP server](../the-plurality-mcp-server/README.md). See [AI Context Flow](../user-guides.md).

**Browser extension.** The AI Context Flow extension for Chrome, Edge and Brave. It inserts saved context and optimizes prompts on ChatGPT, Claude, Gemini, Perplexity and Grok, and captures content from any website.

**Context.** What an AI needs to know about you to help well: preferences, identity, history, knowledge and intent.

**Dynamic Client Registration (DCR).** Part of OAuth 2.1 that lets an MCP client register itself with the server automatically. Clients that support it can connect to Plurality with OAuth and no API key.

**MCP (Model Context Protocol).** An open standard, originally developed by Anthropic, for connecting AI models to external data and tools. See [modelcontextprotocol.io](https://modelcontextprotocol.io).

**MCP server (Plurality).** The bridge at `https://app.plurality.network/mcp` that exposes your memory buckets to MCP-compatible agents. See [The AI Context Flow MCP Server](../the-plurality-mcp-server/README.md).

**MCP tool.** A function an agent can call on an MCP server. The AI Context Flow MCP server exposes 20. See [MCP tools](mcp-tools.md).

**Memory bucket.** An encrypted, user-owned container of context, for example _Work_ or _Client A_. See [Memory buckets](../concepts/memory-buckets.md).

**Memory Studio.** The web app at [app.plurality.network](https://app.plurality.network) where you create, organize and share buckets.

**OAuth 2.1.** The default way to sign in to the AI Context Flow MCP server from a client: a browser window opens and you log in. Tokens are cached locally by the client.

**Open Context Layer (OCL).** The user-owned, privacy-preserving system for managing and sharing context across AI agents and apps. See [Overview](../README.md).

**Optimize.** The browser extension action that improves your prompt and adds relevant context from the selected bucket.

**Personal Access Token (PAT).** A token (starting `plur_pat_`) for headless agents, scripts and CI, sent as `Authorization: Bearer <token>`. See [Create a Personal Access Token](../how-to/create-a-personal-access-token.md).

**Portable AI memory.** One memory that every connected AI tool reads from and writes to. See [Portable AI memory](../concepts/portable-ai-memory.md).

**Smart Profile.** Plurality's earlier decentralized, user-owned data container, controlled through DIDs. Memory buckets grew out of it. See [Smart Profiles](../smart-profiles/README.md).

**Streamable HTTP.** The MCP transport the Plurality server uses. Remote, with nothing to install for most clients.

**Viewer / contributor.** Sharing roles for a bucket. Viewers can read but not add information; contributors can add and change context.
