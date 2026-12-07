---
description: 'Connect any MCP client with streamable HTTP to Plurality: OAuth 2.1 with Dynamic Client Registration, or a Personal Access Token in a header.'
---

# Connect Any MCP Client to Plurality Memory (OAuth or Token)

> **TL;DR** Any MCP client that supports streamable HTTP transport and OAuth 2.1 with Dynamic Client Registration can connect.

#### What you need from the client

The AI Context Flow MCP Server uses standard MCP. Your client needs to support:

* **Streamable HTTP transport** (not just stdio-only clients)
* **OAuth 2.1 with Dynamic Client Registration (DCR)** for the recommended auth path
* _Or_ support for custom Authorization headers, if you'd rather use a Personal Access Token

#### Setup

Point your client at:

```
https://app.plurality.network/mcp
```

**With OAuth (recommended).** Most modern MCP clients handle OAuth automatically: configure the URL, and on first use the client opens a browser window for authentication. Tokens are cached locally by the client.

**With a Personal Access Token.** Personal Access Tokens need a paid AI Context Flow plan. See [AI Context Flow plans and pricing](https://plurality.network/ai-context-flow/). For headless environments (CI pipelines, scripts, server-side agents), generate a PAT in your Plurality dashboard and pass it as an Authorization header:

```
Authorization: Bearer <your_token>
```

See Authentication on the MCP Server page for the full PAT setup.

#### What the server exposes

Once connected, the client has access to 20 tools for finding, reading, saving, editing, organizing, deleting, restoring and versioning your memory. See the [MCP tools reference](../../reference/mcp-tools.md) for the full list.

#### Verify

Call the `get_user_memory_buckets` tool. If it returns your buckets, you're connected.

#### Troubleshoot

**Client doesn't support OAuth DCR.** Use a Personal Access Token instead.

**Connection fails before authentication.** Confirm the URL is `https://app.plurality.network/mcp` exactly: no trailing slash, no extra characters.

**Tools list is empty after connection.** Authentication likely didn't complete. Check the client's logs for OAuth errors, or fall back to PAT auth.

**Need to test the connection without a client?** Use [`mcp-cli`](https://www.npmjs.com/package/mcp-cli) or any MCP debugger to hit the endpoint directly.

#### Example prompts

* _"What's in my Plurality memory?"_
* _"Search my memory for ..."_

#### Limitations

* stdio-only clients cannot connect directly; they need streamable HTTP or a bridge such as `mcp-remote`.

#### Frequently asked questions

**Which memory buckets can my client see?** All of your buckets, plus buckets shared with you. Name the bucket you want in your prompt. Per-bucket permissions for agents are in development. See [Choose what each AI can access](../../how-to/choose-what-each-ai-can-access.md).

**Will context saved here show up in my other AI tools?** Yes. Every connected tool reads and writes the same buckets, so a memory saved from your client is available in ChatGPT, Claude, Cursor and the rest.

#### Related

* [Supported AI clients](../../reference/supported-ai-clients.md)
* [MCP tools reference](../../reference/mcp-tools.md)
* [Verify your MCP connection](../../how-to/verify-your-mcp-connection.md)
* [Troubleshooting](../../reference/troubleshooting.md)
