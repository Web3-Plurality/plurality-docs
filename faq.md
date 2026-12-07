---
description: 'Answers to common questions about Plurality and AI Context Flow: what it is, supported AI tools, MCP setup, pricing, privacy, sharing and data deletion.'
icon: circle-question
---

# Plurality FAQ: AI Context Flow, MCP and Memory Buckets

> **TL;DR** Plurality gives every AI tool you use one memory that you own. You keep context in memory buckets, connect tools through the browser extension or the MCP server, and decide which tool or person sees each bucket.

## Product

### What is Plurality?

Plurality Network builds the Open Context Layer (OCL), a user-owned system for managing and sharing context across AI agents and apps. Its product, AI Context Flow, lets you save context once and reuse it in ChatGPT, Claude, Gemini, Grok, Perplexity, Cursor, Claude Code and any MCP-compatible tool. See [Overview](README.md).

### What is AI Context Flow?

One AI memory for every agent, tool and team. It has three parts: [Memory Studio](ai-context-flow/memory-studio.md), the web app where your buckets live, the [browser extension](ai-context-flow/browser-extension.md), and the [AI Context Flow MCP server](the-plurality-mcp-server/README.md), which connects the same memory to MCP clients.

### What is a memory bucket?

An encrypted, user-owned container of context, such as _Work_ or _Client A_. See [Memory buckets](concepts/memory-buckets.md).

### How is this different from ChatGPT memory or Claude Projects?

Built-in memory works inside one product only. Plurality keeps one memory outside all of them, with separate buckets, sharing, version history and full control. See [Plurality vs built-in AI memory](concepts/plurality-vs-built-in-ai-memory.md).

### Who is it for?

Developers, marketers, consultants, agencies, teams, founders, students and anyone running AI agents or automations. See [Use cases](use-cases/README.md).

## Setup

### Which AI tools are supported?

See [Supported AI clients](reference/supported-ai-clients.md) for the full list with auth methods and guides.

### How do I connect an AI tool?

Add `https://app.plurality.network/mcp` as a custom connector or MCP server in the tool's settings and sign in with OAuth, or use a Personal Access Token for headless setups. See [Connect your agents via MCP](the-plurality-mcp-server/connect-your-agents-via-mcp/README.md).

### Can I use Plurality without the browser extension?

Yes. Connect any MCP client to the server URL and sign in, and manage everything in Memory Studio in any browser.

### Does the extension work in Firefox or Safari?

No. It works in Chrome, Edge and Brave. On other browsers, use Memory Studio and MCP.

### Is there a mobile app?

Not yet.

### How do I know my connection works?

Ask _"What's in my Plurality memory?"_. See [Verify your MCP connection](how-to/verify-your-mcp-connection.md).

## Pricing

### Is Plurality free?

Yes. There is a free plan. The MCP server with OAuth sign-in is included on every plan, including Free. Personal Access Tokens need a paid plan. See [AI Context Flow plans and pricing](https://plurality.network/ai-context-flow/).

## Privacy and data

### Who can see my memory?

People you share with see only the buckets you share with them, per bucket, with viewer or contributor access. A connected AI agent can reach all of your buckets, plus buckets shared with you; per-bucket permissions for agents are in development. You can revoke any agent connection or person's access at any time, and revocation is instant. See [Permissions and privacy](concepts/permissions-and-privacy.md).

### Is my data used to train AI models?

No. Plurality does not sell your data or use it to train AI models. See [AI Context Flow](https://plurality.network/ai-context-flow/).

### Can I export or delete my data?

Yes. Export individual memories as Markdown, delete individual memories, or delete your account. See [Export or delete your data](how-to/export-or-delete-your-data.md).

### Can I share a bucket with my team?

Yes, with viewer or contributor access. See [Share a memory bucket](how-to/share-a-memory-bucket.md).

## Smart Profiles

### What happened to Smart Profiles?

Smart Profiles are a previous product iteration. Memory buckets grew out of the Smart Profile model. See [Smart Profiles and memory buckets](smart-profiles/smart-profiles-and-memory-buckets.md).
