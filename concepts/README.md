---
description: 'Core ideas behind Plurality: memory buckets, permissions and sharing, portable AI memory and how it compares with the memory built into ChatGPT or Claude.'
icon: lightbulb
---

# Plurality Concepts: How User-Owned AI Memory Works

> **TL;DR** Plurality stores your context in **memory buckets** that you own, lets you **share buckets per bucket with people and revoke any agent connection**, and makes that memory **portable** across ChatGPT, Claude, Cursor and any MCP client.

This section explains the ideas behind the product. If you want to set something up, go to the [Quickstart](../overview/quickstart.md) or the [How-to guides](../how-to/README.md).

## What are the core concepts?

| Concept | One-line definition | Read more |
| --- | --- | --- |
| Memory bucket | An encrypted, user-owned container of context, such as _Work_, _Client A_ or _Thesis_. | [Memory buckets](memory-buckets.md) |
| Permissions | Sharing buckets with people per bucket, and separate agent connections you can revoke at any time. | [Permissions and privacy](permissions-and-privacy.md) |
| Portable AI memory | One memory that every connected AI tool reads from and writes to, instead of one memory per app. | [Portable AI memory](portable-ai-memory.md) |
| Built-in AI memory | The memory or projects feature inside a single assistant such as ChatGPT or Claude. | [Plurality vs built-in AI memory](plurality-vs-built-in-ai-memory.md) |
| Open Context Layer (OCL) | The user-owned system that ties these pieces together. | [Overview](../README.md) |

## How do the pieces fit together?

1. **Memory buckets** store your context.
2. **AI Context Flow** lets you capture, organize and share that context. It has three parts: [Memory Studio](../ai-context-flow/memory-studio.md), the [browser extension](../ai-context-flow/browser-extension.md) and the [AI Context Flow MCP server](../the-plurality-mcp-server/README.md), which connects your buckets to MCP-compatible AI agents.
3. **Your AI agents** read the context in your buckets, and can save new context back.

See [Architecture at a glance](../overview/architecture-at-a-glance.md) for the diagram.

## Related

* [Glossary](../reference/glossary.md)
* [FAQ](../faq.md)
* [Use cases](../use-cases/README.md)
