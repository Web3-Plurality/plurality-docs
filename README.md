---
description: 'Docs for Plurality: user-owned memory buckets, the AI Context Flow extension and an MCP server that gives ChatGPT, Claude and Cursor your context.'
icon: telescope
metaLinks:
  alternates:
    - https://app.gitbook.com/s/5fQAYcOwyn4lTcBwpkV4/
---

# Plurality Docs: Open Context Layer, AI Context Flow & MCP

> **TL;DR** The Open Context Layer (OCL) is a user-owned system for managing and sharing context across AI agents and apps. You control the context you generate (preferences, identity, history, knowledge, intent) and decide who can access it, when, and how.

The **Open Context Layer (OCL)** is a user-owned, privacy-preserving system for managing and sharing context across AI agents, apps, and digital systems.

#### Why we're building it

The way humans interact with the internet is undergoing a once-in-a-generation transformation. Traditional search, static interfaces, and disconnected apps are giving way to fluid, conversational interactions powered by intelligent agents and large language models. In this new era (the Agentic Web), AI agents act on behalf of users, navigating digital spaces, making decisions, and personalizing services in real time.

But to be truly intelligent, agents need more than the last message. They need _context_: who you are, what you're working on, what you care about. Today, this context is fragmented across apps, owned by platforms, and lost with every session.

> OCL provides the missing foundation: **a portable, persistent, privacy-preserving context layer** that puts users back in control.

Instead of starting from scratch in every app, your preferences, memory, and intent follow you: encrypted, under your control, and shareable only with explicit consent.

OCL turns context into a first-class, programmable primitive: one that powers hyper-personalization without compromising privacy, and lets apps and agents work smarter, together.

Our vision is a world where:

* Context follows users across apps and agents
* AI assistants remember and adapt to your style and goals
* Users control who sees what, when, and how
* Personalization and privacy are balanced by design

This is the backbone of the Agentic Web: a future of AI systems aligned with individuals, not platforms.

#### How OCL works

OCL has three pieces that build on each other:

**Memory Buckets** are the underlying primitive. User-owned, encrypted containers that hold your context. You can have many (work, personal, health) and you decide what goes in each.&#x20;

[**AI Context Flow**](https://chromewebstore.google.com/detail/ai-context-flow-ai-memory/cfegfckldnmbdnimjgfamhjnmjpcmgnf) is the browser extension that makes memory buckets useful day-to-day. It captures context from your existing apps, websites and conversations. It allows you to organize your context, and prepares it to be shared with the AI tools you actually use.

**The Plurality MCP Server** is the bridge. It exposes your memory buckets to any AI agent that speaks the [Model Context Protocol](https://modelcontextprotocol.io) — Claude, Claude Code, ChatGPT, OpenClaw, Cursor, GitHub Copilot, Lovable, LMStudio, and others — so they can read your context (with your permission) without you having to provide context again in each new session.

#### Where to go next

* **New here?** Read [Architecture at a glance](overview/architecture-at-a-glance.md) for a one-page overview of the system.
* **Want to try it now?** Jump to the [Quickstart](overview/quickstart.md) — five minutes to your first context-aware agent.
* **Just interested in connecting MCP?** Jump to the relevant [guides](the-plurality-mcp-server/connect-your-agents-via-mcp/).

## Explore the docs

| Section | What you will find |
| --- | --- |
| [Concepts](concepts/README.md) | Memory buckets, permissions, portable AI memory |
| [Use cases](use-cases/README.md) | Developers, marketers, consultants, agencies, teams, founders, students, AI workflows |
| [How-to guides](how-to/README.md) | Create a bucket, control access, create a token, share, export |
| [Reference](reference/README.md) | MCP tools, supported clients, troubleshooting, glossary |
| [FAQ](faq.md) | Short answers to common questions |

## Frequently asked questions

#### What is Plurality?

Plurality Network builds the Open Context Layer: a user-owned system that stores your context in encrypted memory buckets and shares it with the AI tools you choose.

#### What is AI Context Flow?

The product that makes memory buckets useful: [Memory Studio](ai-context-flow/memory-studio.md) plus a [browser extension](ai-context-flow/browser-extension.md) for ChatGPT, Claude, Gemini, Perplexity and Grok.

#### Which AI tools work with Plurality?

Through the MCP server: Claude, ChatGPT, Claude Code, Cursor, Windsurf, GitHub Copilot, LM Studio, Lovable, TypingMind, OpenClaw, Grok, n8n, Replit and other MCP clients. See [Supported AI clients](reference/supported-ai-clients.md).

#### Who owns my context?

You do. You decide which agent or person can access each bucket, and you can revoke access at any time. See [Permissions and privacy](concepts/permissions-and-privacy.md).

## Join Our Community

Plurality has a healthy user and developer community. Here's how you can connect with us:

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-cover data-type="files"></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><strong>Discord</strong></td><td></td><td></td><td><a href=".gitbook/assets/discord-icon-2048x2048-wooh9l0j.png">discord-icon-2048x2048-wooh9l0j.png</a></td><td><a href="https://discord.com/invite/Mb6ZDgGjcP">https://discord.com/invite/Mb6ZDgGjcP</a></td></tr><tr><td><strong>X</strong></td><td></td><td></td><td><a href=".gitbook/assets/64cebc6c19c2fe31de94c78e_X-vector-logo-download.png">64cebc6c19c2fe31de94c78e_X-vector-logo-download.png</a></td><td><a href="https://x.com/PluralityWeb3">https://x.com/PluralityWeb3</a></td></tr><tr><td><strong>LinkedIn</strong></td><td></td><td></td><td><a href=".gitbook/assets/3-1.png">3-1.png</a></td><td><a href="https://www.linkedin.com/company/pluralitynetwork/">https://www.linkedin.com/company/pluralitynetwork/</a></td></tr></tbody></table>

