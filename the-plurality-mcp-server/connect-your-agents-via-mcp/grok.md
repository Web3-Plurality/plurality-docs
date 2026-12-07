---
description: 'Connect Grok and Grok bots to your Plurality memory buckets as a remote MCP server, with OAuth or a Personal Access Token, so every bot shares one memory.'
---

# Add Plurality Memory to Grok and Grok Bots via MCP

> **TL;DR** Add `https://app.plurality.network/mcp` to Grok as a remote custom connector and sign in. Every Grok bot you connect reads and writes the same memory buckets.

#### Prerequisites

* A Plurality account → [sign up](https://app.plurality.network)
* A Grok plan that supports custom connectors

{% hint style="warning" %}
**[verify]** The supported platforms page lists the path **Settings → Connectors → Custom connector → Remote** and says it needs a Pro, Max or Enterprise plan. Confirm the menu path and plan names in the current Grok UI before you publish.
{% endhint %}

#### Setup

1. In Grok, open **Settings → Connectors → Custom connector → Remote**.
2. Enter a name (for example _Plurality Memory_) and paste the server URL: `https://app.plurality.network/mcp`
3. Sign in with your Plurality account when the OAuth window opens.
4. For bots that cannot complete a sign-in, use a [Personal Access Token](../../how-to/create-a-personal-access-token.md) in an `Authorization: Bearer` header instead.

#### Verify

In a new chat, ask: _"What's in my Plurality memory?"_ If Grok calls `get_user_memory_buckets` and lists your buckets, you are connected. See [Verify your MCP connection](../../how-to/verify-your-mcp-connection.md).

#### Example prompts

* _"Read my SOCIAL bucket and draft today's post in my voice."_
* _"Save these three research summaries to my LEARN bucket."_

#### Troubleshoot

**Connector does not appear.** Check that your plan supports custom connectors.

**OAuth completes but no tools appear.** Check the URL: no trailing slash, no extra characters.

#### Related

* [Grok Bots: shared memory for a team of bots](grok-bots.md)
* [For AI workflows](../../use-cases/for-ai-workflows.md)
* [MCP tools reference](../../reference/mcp-tools.md)
* [Connect your agents via MCP](README.md)
