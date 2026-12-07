---
description: 'Connect any MCP-compatible agent to your Plurality memory buckets. Server URL, OAuth 2.1 and token auth, the 20 tools it exposes, and permissions.'
icon: link-simple
---

# AI Context Flow MCP Server: Give AI Agents Persistent Memory

> **TL;DR** The AI Context Flow MCP Server exposes your memory buckets to any AI agent that speaks the Model Context Protocol. Connect once per tool, authenticate (via OAuth or a personal access token), and your context flows automatically (in both directions).

### Quick facts

| | |
| --- | --- |
| Server URL | `https://app.plurality.network/mcp` |
| Transport | Streamable HTTP (remote, nothing to install for most clients) |
| Authentication | OAuth 2.1 with Dynamic Client Registration, or a Personal Access Token |
| Tools | 20 ([reference](../reference/mcp-tools.md)) |
| Source code | [github.com/Web3-Plurality/plurality-mcp-server](https://github.com/Web3-Plurality/plurality-mcp-server) |
| Listed on | [Glama](https://glama.ai/mcp/servers/Web3-Plurality/plurality-mcp-server), [mcpservers.org](https://mcpservers.org/servers/web3-plurality/plurality-mcp-server), [mcp.so](https://mcp.so/servers/plurality-mcp-server) |

### What is MCP?

The [Model Context Protocol](https://modelcontextprotocol.io) is an open standard, originally developed by Anthropic, for connecting AI models to external data and tools. Think of it as a universal adapter: any agent that speaks MCP can talk to any data source that speaks MCP, without custom integration work on either side.

MCP support is now standard across the agent ecosystem. Claude Desktop, Claude Code, Cursor, Windsurf, GitHub Copilot, LM Studio, Lovable, Replit, ChatGPT (via custom connectors), OpenClaw, and many others speak it natively.

### What the AI Context Flow MCP Server does

The AI Context Flow MCP Server is the bridge between your memory buckets and the AI tools you use. It runs at:

```
https://app.plurality.network/mcp
```

When an AI agent connects to this URL, it gains **read and write access** to your Plurality memory layer (your documents, notes, conversations, and files stored across memory buckets). It can reach all of your buckets, plus buckets shared with you.

The server is the _only_ component that talks to outside agents. Your memory buckets never leave your control; the MCP Server retrieves context for an agent only in the moment it's requested.

### How it fits

```
   ┌──────────────────────────────────────┐
   │  Your AI agent (Claude, Cursor, ...) │
   └─────────────────┬────────────────────┘
                     │  MCP request
                     ▼
   ┌──────────────────────────────────────┐
   │  AI Context Flow MCP Server          │
   │  ─ verifies authentication           │
   │  ─ checks permissions                │
   │  ─ fetches/writes context            │
   └─────────────────┬────────────────────┘
                     │
                     ▼
   ┌──────────────────────────────────────┐
   │  Your memory buckets                 │
   └──────────────────────────────────────┘
```

### What's exposed

The AI Context Flow MCP Server exposes 20 tools to connected agents:

| Group | Tools |
| --- | --- |
| Find and read | `get_user_memory_buckets`, `list_items_in_memory_bucket`, `search_memory`, `read_context`, `get_bucket_activity`, `get_bucket_access` |
| Save and create | `save_memory`, `save_conversation`, `create_memory_bucket` |
| Edit and organize | `update_context_metadata`, `replace_context_content`, `move_context`, `copy_context`, `rename_bucket`, `duplicate_bucket` |
| Delete and restore | `delete_context`, `restore_context` |
| Version history | `get_context_versions`, `read_context_version`, `restore_context_to_version` |

See the [MCP tools reference](../reference/mcp-tools.md) for what each tool does.

Connected agents can **read** your context and **write** new context back to your buckets. For example, context saved from Cursor is immediately available in Claude or ChatGPT, with no manual syncing.

### Authentication

The AI Context Flow MCP Server supports two authentication methods. Most users will use OAuth; API keys are available for advanced and programmatic use cases.

#### OAuth 2.1 (default)

OAuth is the recommended option for connecting interactive AI tools like Claude Desktop, ChatGPT, Cursor, Windsurf, GitHub Copilot, Lovable, Replit, LM Studio, OpenClaw, and others.

When you connect a tool, it opens a browser window and redirects you to Plurality's login flow. After you authenticate, the tool receives an access token scoped to your account. The tool stores this token locally; Plurality never sees the tool's session.

**Why use it:**

* No credentials to copy or paste
* Standard flow supported natively by every major MCP client

The AI Context Flow MCP Server implements OAuth 2.1 with **Dynamic Client Registration (DCR)**, which is what allows any compliant MCP client to connect without prior coordination.

#### Personal Access Token (API key)

For environments where OAuth is impractical (self-hosted agents, headless deployments, scripts), the AI Context Flow MCP Server also accepts personal access tokens.

**To use a PAT:**

1. Generate a token in your Plurality dashboard under \
   &#xNAN;**`Connect via MCP → Manage MCP tokens → Create Token`**.

<figure><img src="../.gitbook/assets/image (6).png" alt="Memory Studio Connect via MCP screen with Manage MCP tokens and the Create Token button"><figcaption></figcaption></figure>

1. When you click on Create Token, you need to give your token a name and set its expiry. Copy the PAT that gets generated (we show it only once)
2. In your MCP client's configuration, add an `Authorization` header:

```
Authorization: Bearer plur_pat_xxx
```

**Why use it:**

* Works in environments without a browser
* Good for headless agents, scripts and CI
* Can be set per-environment (different tokens for dev/staging/prod)

**Treat PATs like passwords:** never commit them to source control, and rotate them when team members leave or you need to disallow a certain agent to access your memory buckets.

### Permissions and security

Four things to know:

1. **Agents reach all your buckets.** Today, a connected agent can reach all of your buckets, plus buckets shared with you. Per-bucket permissions for agents are in development. Name the bucket you want in your prompt.
2. **Connections are separate.** Each connection, OAuth client and Personal Access Token is separate. You can revoke any one of them without affecting the others.
3. **Sharing with people is per bucket.** The roles are owner, contributor and viewer. If someone shared a bucket with you with viewer access, you cannot add any information to that bucket, with or without MCP. See [Share a memory bucket](../how-to/share-a-memory-bucket.md).
4. **Revocation is instant.** Revoke a connection or delete a token in your Plurality dashboard and the agent loses access on its next request.

Tokens (both OAuth and PAT) are cached locally by the client. Plurality never receives, stores, or sees the credentials of the AI tools you connect.

### Next Steps

Check out guides for individual tools and the different MCP setups in the next section.&#x20;

### Frequently asked questions

#### Is the AI Context Flow MCP server free?

The MCP server with OAuth sign-in is included on every plan, including Free. Personal Access Tokens need a paid plan. See [AI Context Flow plans and pricing](https://plurality.network/ai-context-flow/).

#### Which AI tools can connect?

Claude, ChatGPT, Claude Code, Cursor, Windsurf, GitHub Copilot, LM Studio, Lovable, TypingMind, OpenClaw, Grok, n8n, Replit and any other client with streamable HTTP. See [Supported AI clients](../reference/supported-ai-clients.md).

#### Can agents write to my memory, or only read?

Both. Agents can save memories, save conversations and create buckets. They cannot add information to buckets that were shared with you with viewer access.

#### Does Plurality see the credentials of my AI tools?

No. Tokens are cached locally by the client, and Plurality never receives, stores or sees the credentials of the AI tools you connect.

### Related

* [Connect your agents via MCP](connect-your-agents-via-mcp/README.md)
* [MCP tools reference](../reference/mcp-tools.md)
* [Create a Personal Access Token](../how-to/create-a-personal-access-token.md)
* [Troubleshooting](../reference/troubleshooting.md)
