---
description: 'Portable AI memory means one memory that ChatGPT, Claude, Cursor and any MCP tool share. How Plurality enables you to carry context between AI tools.'
---

# What Is Portable AI Memory? One Memory Across AI Tools

> **TL;DR** Portable AI memory is context that lives outside any single AI product, so every tool you use can read from and write to the same memory. With Plurality, that memory is a set of memory buckets you own, connected to ChatGPT, Claude, Cursor and other tools. We recommend the MCP server wherever your tool supports it, and the browser extension as the fallback.

## Why does AI memory need to be portable?

Today you re-explain yourself to every AI tool: your role, your project, your preferences. Memory built into one assistant stays inside that assistant. What ChatGPT remembers is not available in Claude, and neither reaches Cursor, Claude Code or your own agents.

Portable memory flips this. You set up your context once, and every connected tool can use it. Because it lives in _your_ memory buckets, you keep it when you switch tools.

## How does Plurality make memory portable?

There are two ways in, and both use the same buckets:

| Way in | Where it works | How context gets in |
| --- | --- | --- |
| [MCP server](../the-plurality-mcp-server/README.md) (recommended) | Claude, ChatGPT, Cursor, Claude Code, GitHub Copilot, Windsurf, LM Studio, Lovable, TypingMind, OpenClaw and any MCP client | The AI reads and saves memory itself when it needs it |
| [Browser extension](../ai-context-flow/browser-extension.md) (fallback) | ChatGPT, Claude, Gemini, Perplexity and Grok websites in Chrome, Edge and Brave | You pick a bucket and insert context or optimize a prompt |

Context saved in one tool is available in the others. For example, a decision saved from Cursor is available in Claude or ChatGPT with no manual syncing.

### Which one should I use?

Use the MCP server wherever possible. It connects directly to your AI tool, so the AI reads and saves memory on its own without copy and paste.

Use the browser extension as a fallback when:

* your AI tool doesn't support MCP, or
* you need to capture web pages or web chats as context.

## What does this look like in practice?

* Discuss an architecture decision in Claude, save it, and let Cursor apply it. See [For developers](../use-cases/for-developers.md).
* Keep one brand voice that ChatGPT, Claude and Grok all follow. See [For marketers](../use-cases/for-marketers.md).
* Move a long conversation from ChatGPT to Claude without pasting it. See [Share memory between ChatGPT and Claude](../use-cases/share-memory-between-chatgpt-and-claude.md).

## Frequently asked questions

### Is portable memory the same as exporting my chat history?

No. Portable memory is a live sync, not an export. An export gives you a static file that goes out of date. With portable memory, every connected tool reads the current version of your buckets and writes back to them, so a change saved in one tool is available in the others right away.

### Do I need to use the same AI model everywhere?

No. The memory is model-independent. Any MCP client, or any supported AI website with the extension, can use it.

## Related

* [Plurality vs built-in AI memory](plurality-vs-built-in-ai-memory.md)
* [Supported AI clients](../reference/supported-ai-clients.md)
* [Quickstart](../overview/quickstart.md)
