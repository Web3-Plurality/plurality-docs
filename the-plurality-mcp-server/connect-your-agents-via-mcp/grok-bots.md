---
description: 'Give a team of Grok Bots one shared memory with the AI Context Flow MCP server: one bucket per bot, a human approval step, and a GTM case study.'
---

# Give Grok Bots Shared Memory with AI Context Flow

> **TL;DR** Connect each Grok Bot to the AI Context Flow MCP server at `https://app.plurality.network/mcp` and give every bot its own memory bucket. All your bots, plus your Claude and ChatGPT chats, then read and write the same memory, so no bot starts from zero.

#### Prerequisites

* A Plurality account → [sign up](https://app.plurality.network)
* One or more Grok Bots
* For Personal Access Token setup: a paid AI Context Flow plan.

#### Setup

1. Add `https://app.plurality.network/mcp` as a connector for your Grok Bot and sign in with your Plurality account when asked. See [Grok and Grok bots](grok.md) for the connector steps.
2. Create one memory bucket per bot, named after the bot in capital letters, like _BUILD_ or _NETWORK_. Each bot then knows exactly where to read from and write to.
3. Tell each bot which bucket is its own, and which shared buckets (for example your brand guidelines or ICP notes) it should read before it starts a task.

#### Keep a human in the loop

Grok Bot can ask you before it acts. Turn on Auto-review and add custom rules so the bot asks first before it posts on social media, sends an email or message, makes a payment, or deletes files, tasks or memory. Reading and saving to your AI Context Flow memory can be allowed automatically.

#### Case study: automating GTM work with a team of Grok Bots

Mark Smith, a consultant and AI Context Flow power user, handles his own go-to-market with a team of Grok Bots. The bots research and enrich leads, draft personalized outreach, build campaign briefs and keep ICP and messaging notes in one place. They share one memory through AI Context Flow, track their work on one task board, and stop for his approval before anything is posted, sent or paid for.

Read the full setup: [Grok Bot Agent Team: Shared Memory + Human Approval](https://plurality.network/blogs/grok-bot-agent-team-shared-memory/).

#### Example prompts

* _"Read the NETWORK bucket and draft this week's LinkedIn post in my voice."_
* _"Research these five leads, save the notes to my ICP bucket and add a task for my approval."_
* _"Check what the BUILD bot saved yesterday before you start on the landing page."_

#### Related

* [Grok and Grok bots](grok.md)
* [For AI workflows](../../use-cases/for-ai-workflows.md)
* [MCP tools reference](../../reference/mcp-tools.md)
* [Connect your agents via MCP](README.md)
