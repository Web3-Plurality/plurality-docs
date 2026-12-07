---
description: 'Every AI tool that works with Plurality: ChatGPT, Claude, Claude Code, Cursor, Windsurf, Copilot, LM Studio, Lovable, Grok, n8n and more, with auth and setup.'
---

# Supported AI Clients for Plurality Memory

> **TL;DR** The browser extension works on ChatGPT, Claude, Gemini, Perplexity and Grok in Chrome, Edge and Brave. The MCP server works with Claude, ChatGPT, Claude Code, Cursor, Windsurf, GitHub Copilot, LM Studio, Lovable, TypingMind, OpenClaw, Grok, n8n, Replit and any MCP client with streamable HTTP.

## Which tools connect through MCP?

| Tool | Auth | How | Guide |
| --- | --- | --- | --- |
| ChatGPT | OAuth | Settings → Apps → Create app, paste the server URL | [ChatGPT](../the-plurality-mcp-server/connect-your-agents-via-mcp/chatgpt.md) |
| Claude (web and desktop) | OAuth | Custom connector, or config file with `mcp-remote` on the free Desktop plan | [Claude Desktop/Web](../the-plurality-mcp-server/connect-your-agents-via-mcp/claude-desktop-web.md) |
| Claude Code | OAuth | One `claude mcp add` command | [Claude Code](../the-plurality-mcp-server/connect-your-agents-via-mcp/claude-code.md) |
| Cursor | OAuth | `mcp.json`, global or per project | [Cursor](../the-plurality-mcp-server/connect-your-agents-via-mcp/cursor.md) |
| Windsurf | OAuth or PAT | `mcp_config.json` | [Windsurf](../the-plurality-mcp-server/connect-your-agents-via-mcp/windsurf.md) |
| GitHub Copilot (VS Code) | OAuth or PAT | Command palette → MCP: Add Server → HTTP | [GitHub Copilot](../the-plurality-mcp-server/connect-your-agents-via-mcp/github-copilot.md) |
| LM Studio | PAT | `mcp.json` in Developer Mode | [LM Studio](../the-plurality-mcp-server/connect-your-agents-via-mcp/lm-studio.md) |
| Lovable | OAuth or PAT | Connectors → Chat connectors → New MCP server | [Lovable](../the-plurality-mcp-server/connect-your-agents-via-mcp/lovable.md) |
| TypingMind | PAT | Plugins → MCP Connectors → Add Connector | [TypingMind](../the-plurality-mcp-server/connect-your-agents-via-mcp/typingmind.md) |
| OpenClaw | PAT | `openclaw.json` | [OpenClaw](../the-plurality-mcp-server/connect-your-agents-via-mcp/openclaw.md) |
| Grok and Grok bots | OAuth or PAT | Settings → Connect Apps → Add a custom connector | [Grok](../the-plurality-mcp-server/connect-your-agents-via-mcp/grok.md) |
| n8n and agent workflows | PAT | Call the server over HTTP | [n8n](../the-plurality-mcp-server/connect-your-agents-via-mcp/n8n.md) |
| Replit | OAuth or PAT | Remote MCP server | [Replit](../the-plurality-mcp-server/connect-your-agents-via-mcp/replit.md) |
| Gemini CLI | OAuth | Add the server URL to `~/.gemini/settings.json` | No guide yet |
| Perplexity | OAuth | Remote MCP connector | No guide yet |
| Any other MCP client | OAuth or PAT | Streamable HTTP plus OAuth 2.1 with DCR, or a custom Authorization header | [Other MCP clients](../the-plurality-mcp-server/connect-your-agents-via-mcp/other-mcp-clients.md) |

{% hint style="warning" %}
**[verify]** Gemini CLI and Perplexity are listed as MCP clients on the supported platforms page, but have no docs guide. Confirm the auth method and setup, then add guides. The Replit auth method is also unconfirmed.
{% endhint %}

## Which AI websites does the browser extension support?

| Website | Insert context and optimize prompts | Save context from the chat |
| --- | --- | --- |
| ChatGPT | Yes | Yes |
| Claude | Yes | Yes |
| Gemini | Yes | Yes |
| Perplexity | Yes | Yes |
| Grok | Yes | Yes |
| Any other website | Capture content | Yes |

Browsers: Chrome, Edge and Brave. Firefox and Safari are not supported. See [Browser extension](../ai-context-flow/browser-extension.md).

## What are the current limitations?

* There is no mobile app yet.
* The extension does not run in Firefox or Safari.
* In the Gemini app, custom MCP connectors have reached only some personal accounts. Use the extension or Gemini CLI.
* Over MCP, the AI decides when to read or save memory. The extension inserts context only when you ask.

## Related

* [Connect your agents via MCP](../the-plurality-mcp-server/connect-your-agents-via-mcp/README.md)
* [Troubleshooting](troubleshooting.md)
