---
description: 'Connect Replit to your Plurality memory buckets through MCP so app builds start from your saved project context, conventions and decisions.'
---

# Connect Replit to Plurality Memory via MCP

> **TL;DR** Replit speaks MCP. Add the AI Context Flow MCP server (`https://app.plurality.network/mcp`) as a remote MCP server and sign in, or use a Personal Access Token.

#### Prerequisites

* A Plurality account → [sign up](https://app.plurality.network)
* A Replit account with MCP support

#### Setup

1. In Replit, open the settings where you add MCP servers or integrations.
2. Add a remote MCP server with the URL `https://app.plurality.network/mcp`.
3. Sign in with OAuth when prompted. If OAuth is not offered, add the header `Authorization: Bearer plur_pat_xxx` with a [Personal Access Token](../../how-to/create-a-personal-access-token.md).

{% hint style="warning" %}
**[verify]** The docs list Replit as an MCP-compatible tool but there is no tested Replit guide yet. Confirm where Replit adds remote MCP servers, whether it supports OAuth with Dynamic Client Registration, and add screenshots.
{% endhint %}

#### Verify

Ask the Replit agent: _"What's in my Plurality memory?"_ If it calls `get_user_memory_buckets`, you are connected.

#### Related

* [For developers](../../use-cases/for-developers.md)
* [Lovable](lovable.md)
* [Other MCP clients](other-mcp-clients.md)
