---
description: 'Share one memory between ChatGPT and Claude: connect both to the same Plurality memory bucket over MCP or the browser extension, and stop re-pasting context.'
---

# How to Share Memory Between ChatGPT and Claude

> **TL;DR** ChatGPT's memory is not visible to Claude, and Claude's is not visible to ChatGPT. Connect both to the same Plurality memory bucket, through the MCP server or the browser extension, and context saved in one is available in the other.

## Why don't ChatGPT and Claude share memory?

Built-in memory and projects work inside one product only. What ChatGPT remembers about you is not available in Claude. See [Plurality vs built-in AI memory](../concepts/plurality-vs-built-in-ai-memory.md).

## How do I give both the same memory?

1. **Create a bucket** in [Memory Studio](../ai-context-flow/memory-studio.md), for example _Work_. See [Create a memory bucket](../how-to/create-a-memory-bucket.md).
2. **Connect ChatGPT:** [ChatGPT setup guide](../the-plurality-mcp-server/connect-your-agents-via-mcp/chatgpt.md) (Settings → Apps → Create app, paste the server URL).
3. **Connect Claude:** [Claude Desktop/Web setup guide](../the-plurality-mcp-server/connect-your-agents-via-mcp/claude-desktop-web.md) (custom connector, or `mcp-remote` on the free plan).
4. **Verify both:** ask each _"What's in my Plurality memory?"_. See [Verify your MCP connection](../how-to/verify-your-mcp-connection.md).

No MCP? Install the [browser extension](../ai-context-flow/browser-extension.md) and use the same bucket on chatgpt.com and claude.ai.

## How do I move a conversation from ChatGPT to Claude?

1. In ChatGPT, ask: _"Save this conversation to my Work bucket in Plurality."_ The assistant calls `save_conversation`.
2. In Claude, ask: _"Search my Work bucket for the pricing discussion and continue from there."_ Claude calls `search_memory` and `read_context`.

This is also useful when a long Claude chat hits its limit: save it, start a new chat, and pick up from the bucket.

## Frequently asked questions

### Does this copy my whole ChatGPT memory into Claude?

No. Only what you save to a bucket is shared. A connected assistant can reach all of your buckets, plus buckets shared with you, so name the bucket you want in your prompt.

### Does it work with Gemini, Grok and Perplexity too?

Yes. The extension supports all five websites, and Grok and Perplexity can also connect over MCP.

## Related

* [Portable AI memory](../concepts/portable-ai-memory.md)
* [For teams](for-teams.md)
* [Troubleshooting](../reference/troubleshooting.md)
