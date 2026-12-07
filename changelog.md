---
description: 'Plurality and AI Context Flow release notes: the public MCP server launch, Personal Access Tokens, version history, rollbacks, team roles and more, newest first.'
icon: clock-rotate-left
---

# Plurality Changelog

> **TL;DR** Notable changes to Plurality, AI Context Flow and the MCP server, newest first.

## December 2026

### Docs

* New [Concepts](concepts/README.md), [Use cases](use-cases/README.md), [How-to guides](how-to/README.md) and [Reference](reference/README.md) sections, plus an [FAQ](faq.md).
* New MCP setup guides for [Grok](the-plurality-mcp-server/connect-your-agents-via-mcp/grok.md), [n8n](the-plurality-mcp-server/connect-your-agents-via-mcp/n8n.md) and [Replit](the-plurality-mcp-server/connect-your-agents-via-mcp/replit.md).
* New pages for [Memory Studio](ai-context-flow/memory-studio.md) and the [browser extension](ai-context-flow/browser-extension.md).

## August 2026

### Team roles, editor updates and activity log

* **Team roles for shared memory buckets.** Share a bucket with teammates as an owner, contributor or viewer. Owners manage the bucket and its members, contributors can add and edit context, and viewers can read it. See [Share a memory bucket](how-to/share-a-memory-bucket.md) and [AI memory for teams](use-cases/for-teams.md).
* **Updates to the built-in editor.** Editing memories in [Memory Studio](ai-context-flow/memory-studio.md) is smoother, so you can refine the context your AI tools use without leaving Plurality.
* **Activity log.** See who changed a memory and when. Open a memory, click the three dots and choose **Version history**.

## June 2026

### Personal Access Tokens, version history, rollbacks and built-in editor

* **Personal Access Tokens (PATs) for the MCP server.** Connect MCP clients that don't support OAuth sign-in, such as automation tools and custom agents, using a token you create in Memory Studio. PATs need a paid plan. See [Create a Personal Access Token](how-to/create-a-personal-access-token.md).
* **Version history.** Every memory keeps a history of its changes, whether you or a connected AI agent made them.
* **Rollbacks.** Restore an earlier version of a memory if an agent saved something wrong. Agents can also roll back over MCP with the [`restore_context_to_version` tool](reference/mcp-tools.md).
* **Built-in editor.** Create and edit memories directly in [Memory Studio](ai-context-flow/memory-studio.md) instead of only saving them from a chat.

## April 2026

### AI Context Flow MCP Server launched publicly

* **The AI Context Flow MCP Server is publicly available.** Connect ChatGPT, Claude, Cursor, Windsurf, GitHub Copilot and any other MCP-compatible client to your Plurality memory buckets at `https://app.plurality.network/mcp`, and carry your context across AI tools. OAuth sign-in is included on every plan, including Free. See [The Plurality MCP server](the-plurality-mcp-server/README.md) and [Connect your agents via MCP](the-plurality-mcp-server/connect-your-agents-via-mcp/README.md).

### Docs

* MCP client guides last updated.
