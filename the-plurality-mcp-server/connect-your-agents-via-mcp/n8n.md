---
description: 'Give n8n workflows persistent memory: call the AI Context Flow MCP server over HTTP with a Personal Access Token so every run reads what the last one saved.'
---

# Add Persistent Memory to n8n Workflows with AI Context Flow MCP

> **TL;DR** n8n flows cannot complete an OAuth sign-in, so connect them to `https://app.plurality.network/mcp` over HTTP with a Personal Access Token. Each run can read what the last run saved, and the results show up in your Claude or ChatGPT chats too.

#### Prerequisites

* A Plurality account → [sign up](https://app.plurality.network)
* A [Personal Access Token](../../how-to/create-a-personal-access-token.md)
* An n8n instance with an MCP client node

#### Setup

1. Create a Personal Access Token in Memory Studio under **Connect via MCP → Manage MCP Tokens → Create Token**. Copy it; it is shown only once.
2. In your n8n workflow, add an MCP client node and point it at `https://app.plurality.network/mcp` with streamable HTTP transport.
3. Add the header `Authorization: Bearer plur_pat_xxx` with your token.
4. Choose which Plurality tools the node may call, for example `search_memory` and `save_memory`.

{% hint style="warning" %}
**[verify]** Steps 2 to 4 are based on the supported platforms page ("Call the server over HTTP with a Personal Access Token"), not on a tested n8n setup. Confirm the n8n node name (for example _MCP Client Tool_), its transport options and its header auth fields, and add screenshots.
{% endhint %}

#### Verify

Run the node with the `get_user_memory_buckets` tool. If it returns your buckets, the connection works.

#### Example uses

* A scheduled flow that writes last week's post stats to a _METRICS_ bucket.
* A flow that searches a bucket before it drafts a reply, and saves the result after.

#### Related

* [For AI workflows](../../use-cases/for-ai-workflows.md)
* [MCP server authentication](../README.md#personal-access-token-api-key)
* [Other MCP clients](other-mcp-clients.md)
