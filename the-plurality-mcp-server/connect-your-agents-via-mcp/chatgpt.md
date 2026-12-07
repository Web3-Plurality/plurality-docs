---
description: 'Connect ChatGPT to your Plurality memory buckets: create an app with the MCP server URL, sign in with OAuth, and let ChatGPT read and save context.'
---

# Add Plurality Memory to ChatGPT via MCP (Setup Guide)

> **TL;DR** Add `https://app.plurality.network/mcp` as a custom connector in ChatGPT settings. OAuth handles the rest.

#### Prerequisites

* A paid ChatGPT plan (Plus, Pro, Team, Enterprise, or Edu)
* To add MCP servers, a workspace admin must enable **Developer Mode** under \
  **Settings → Admin → Developer Mode**

#### Setup

1. Open **Settings → Apps → Create app**.
2. Enter a name (e.g. _Plurality Memory_) and paste the server URL: `https://app.plurality.network/mcp`
3. Save the connector. ChatGPT discovers the OAuth metadata automatically.
4. Start a new chat. On first use, ChatGPT opens a browser window for OAuth login.
5. Sign in with your Plurality account. Once authenticated, your memory buckets are available in conversation.

<figure><img src="../../.gitbook/assets/image.png" alt="ChatGPT settings showing the Plurality Memory app connected through the MCP server URL"><figcaption></figcaption></figure>

#### Verify

In a new chat, ask: _"What memory buckets do I have in Plurality?"_

If ChatGPT calls the `get_user_memory_buckets` tool and returns your buckets, you're connected.

#### Troubleshoot

**"Add app" doesn't appear in settings.** You're probably on a Free plan, or Developer Mode hasn't been enabled by your workspace admin (Team/Enterprise).

**OAuth login window won't open.** Disable any browser pop-up blockers and try again.

**Connector shows "Disconnected" after authentication.** Sign out of the connector and re-add it. Confirm the URL is exactly `https://app.plurality.network/mcp` with no trailing slash.

#### Example prompts

* _"What's in my Plurality memory?"_
* _"Search my Work bucket for last week's decisions and summarize them."_
* _"Save this conversation to my Work bucket."_

#### Limitations

* ChatGPT decides when to call Plurality tools. If it answers without your memory, ask it explicitly to search your Plurality memory.

#### Frequently asked questions

**Which memory buckets can ChatGPT see?** All of your buckets, plus buckets shared with you. Name the bucket you want in your prompt. Per-bucket permissions for agents are in development. See [Choose what each AI can access](../../how-to/choose-what-each-ai-can-access.md).

**Will context saved here show up in my other AI tools?** Yes. Every connected tool reads and writes the same buckets, so a memory saved from ChatGPT is available in ChatGPT, Claude, Cursor and the rest.

**Can I use the browser extension instead?** Yes. On chatgpt.com the [browser extension](../../ai-context-flow/browser-extension.md) can insert context and optimize prompts without an MCP connection.

#### Related

* [Share memory between ChatGPT and Claude](../../use-cases/share-memory-between-chatgpt-and-claude.md)
* [For marketers](../../use-cases/for-marketers.md)
* [Verify your MCP connection](../../how-to/verify-your-mcp-connection.md)
* [Troubleshooting](../../reference/troubleshooting.md)
