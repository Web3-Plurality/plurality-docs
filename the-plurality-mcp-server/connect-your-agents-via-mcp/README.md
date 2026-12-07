---
description: 'Step-by-step guides for connecting Plurality''s MCP server to ChatGPT, Claude, Claude Code, Cursor, Windsurf, GitHub Copilot, LM Studio and Lovable.'
---

# Connect ChatGPT, Claude, Cursor & More to Plurality via MCP

### Overview

Plurality uses the [Model Context Protocol (MCP)](https://modelcontextprotocol.io), an open standard supported by Claude, ChatGPT, Cursor, and most modern AI tools, to connect your memory buckets to the agents you already use. Pick your tool below.

Each guide takes about five minutes. Most use OAuth, so there are no API keys to manage. Once connected, your agent can read and write all of your memory buckets, plus buckets shared with you, with no manual syncing. Name the bucket you want in your prompt.

#### Pick your tool

| Tool                                          | Setup time | Auth         |
| --------------------------------------------- | ---------- | ------------ |
| [ChatGPT](chatgpt.md)                         | 2 min      | OAuth        |
| [Claude Desktop / Web](claude-desktop-web.md) | 2–5 min    | OAuth        |
| [Claude Code](claude-code.md)                 | 1 min      | OAuth        |
| [Cursor](cursor.md)                           | 2 min      | OAuth        |
| [Windsurf](windsurf.md)                       | 2 min      | OAuth or PAT |
| [GitHub Copilot (VS Code)](github-copilot.md) | 2 min      | OAuth or PAT |
| [LM Studio](lm-studio.md)                     | 3 min      | PAT          |
| [Lovable](lovable.md)                         | 2 min      | OAuth or PAT |
| [TypingMind](typingmind.md)                   | 2 min      | PAT          |
| [OpenClaw](openclaw.md)                       | 5 min      |  PAT         |
| [Grok and Grok bots](grok.md)                 | 2 min      | OAuth or PAT |
| [Grok Bots (shared memory)](grok-bots.md)     | 10 min     | OAuth or PAT |
| [n8n](n8n.md)                                 | 5 min      | PAT          |
| [Replit](replit.md)                           | 2 min      | OAuth or PAT |
| [Other MCP clients](other-mcp-clients.md)     | varies     | OAuth or PAT |

> Want to know what's happening under the hood? See The [AI Context Flow MCP Server.](../)

### How do I connect any AI tool in three steps?

1. **Copy the server URL:** `https://app.plurality.network/mcp`
2. **Add it to your AI tool** as a custom connector or MCP server in the tool's settings.
3. **Sign in** with OAuth, or use a [Personal Access Token](../../how-to/create-a-personal-access-token.md) for headless setups.

Then [verify the connection](../../how-to/verify-your-mcp-connection.md).

### Frequently asked questions

#### Should I use OAuth or a Personal Access Token?

Use OAuth for desktop apps and IDEs where a browser window can open. Use a PAT for headless agents, scripts, n8n flows, CI, and clients without OAuth support. The MCP server with OAuth sign-in is included on every plan, including Free. Personal Access Tokens need a paid plan. See [AI Context Flow plans and pricing](https://plurality.network/ai-context-flow/).

#### Can I connect several tools at once?

Yes. Each tool gets its own connection, which you can revoke on its own, and all of them read and write the same buckets.

#### My tool is not listed. Can I still connect?

Yes, if it supports streamable HTTP and OAuth 2.1 with Dynamic Client Registration, or a custom Authorization header. See [Other MCP clients](other-mcp-clients.md).

### Related

* [Supported AI clients](../../reference/supported-ai-clients.md)
* [MCP tools reference](../../reference/mcp-tools.md)
* [Use cases](../../use-cases/README.md)
