---
description: 'Connect Grok and Grok bots to your Plurality memory buckets as a remote MCP server, with OAuth or a Personal Access Token, so every bot shares one memory.'
---

# Add Plurality Memory to Grok and Grok Bots via MCP

> **TL;DR** In Grok, open **Settings → Connect Apps → Add a custom connector**, add `https://app.plurality.network/mcp` and sign in. Every Grok bot you connect reads and writes the same memory buckets.

#### Prerequisites

* A Plurality account → [sign up](https://app.plurality.network)
* A Grok account with access to custom connectors

#### Setup

1. In Grok, open **Settings → Connect Apps** and click **Add a custom connector** at the bottom of the list.
2. Enter a name (for example _Plurality Memory_) and paste the server URL: `https://app.plurality.network/mcp`
3. Sign in with your Plurality account when the OAuth window opens.
4. For bots that cannot complete a sign-in, use a [Personal Access Token](../../how-to/create-a-personal-access-token.md) in an `Authorization: Bearer` header instead. Personal Access Tokens need a paid AI Context Flow plan. See [AI Context Flow plans and pricing](https://plurality.network/ai-context-flow/).

#### Verify

In a new chat, ask: _"What's in my Plurality memory?"_ If Grok calls `get_user_memory_buckets` and lists your buckets, you are connected. See [Verify your MCP connection](../../how-to/verify-your-mcp-connection.md).

#### Example prompts

* _"Read my SOCIAL bucket and draft today's post in my voice."_
* _"Save these three research summaries to my LEARN bucket."_

#### Troubleshoot

**Add a custom connector is missing.** Check that your Grok account has access to custom connectors.

**OAuth completes but no tools appear.** Check the URL: no trailing slash, no extra characters.

#### Related

* [Grok Bots: shared memory for a team of bots](grok-bots.md)
* [For AI workflows](../../use-cases/for-ai-workflows.md)
* [MCP tools reference](../../reference/mcp-tools.md)
* [Connect your agents via MCP](README.md)
