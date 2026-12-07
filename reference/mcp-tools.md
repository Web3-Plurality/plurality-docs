---
description: 'Reference for the 7 AI Context Flow MCP server tools: get_user_memory_buckets, list_items_in_memory_bucket, search_memory, read_context, save_memory and more.'
---

# AI Context Flow MCP Tools Reference

> **TL;DR** The AI Context Flow MCP server at `https://app.plurality.network/mcp` exposes seven tools: four to read your memory (`get_user_memory_buckets`, `list_items_in_memory_bucket`, `search_memory`, `read_context`) and three to write (`save_memory`, `save_conversation`, `create_memory_bucket`). Agents only reach the buckets you permit.

## Which tools does the server expose?

| Tool | Type | What it does | Example prompt that triggers it |
| --- | --- | --- | --- |
| `get_user_memory_buckets` | Read | List all memory buckets for the user | _"What's in my Plurality memory?"_ |
| `list_items_in_memory_bucket` | Read | List stored items in a specific bucket (metadata only) | _"List what's in my Work bucket."_ |
| `search_memory` | Read | Semantic search across buckets with relevance scoring | _"Search my memory for the event store decision."_ |
| `read_context` | Read | Read the full content of a stored item (paginated) | _"Open the CSV export spec and read it fully."_ |
| `save_memory` | Write | Save text content to a specific memory bucket | _"Save this decision to Atlas API."_ |
| `save_conversation` | Write | Save a conversation (chat history) to a memory bucket | _"Save this conversation to my Work bucket."_ |
| `create_memory_bucket` | Write | Create a new memory bucket | _"Create a bucket called Thesis."_ |

## How do agents usually combine them?

1. `get_user_memory_buckets` to find the right bucket.
2. `search_memory` to find relevant items without loading everything into the context window.
3. `read_context` to read the full item.
4. `save_memory` or `save_conversation` to write back what was decided or learned.

## What controls what a tool can reach?

Every call is checked against the agent's permissions. Write tools fail on buckets that were shared with you with viewer access. See [Permissions and privacy](../concepts/permissions-and-privacy.md).

{% hint style="warning" %}
**[verify]** Parameter names, types and response formats for each tool are not documented yet. Take them from the server source at [github.com/Web3-Plurality/plurality-mcp-server](https://github.com/Web3-Plurality/plurality-mcp-server) and add a parameters table per tool.
{% endhint %}

## Server facts

| | |
| --- | --- |
| URL | `https://app.plurality.network/mcp` |
| Transport | Streamable HTTP |
| Auth | OAuth 2.1 with Dynamic Client Registration, or a Personal Access Token in an `Authorization: Bearer` header |
| Source code | [github.com/Web3-Plurality/plurality-mcp-server](https://github.com/Web3-Plurality/plurality-mcp-server) |

## Related

* [The AI Context Flow MCP Server](../the-plurality-mcp-server/README.md)
* [Verify your MCP connection](../how-to/verify-your-mcp-connection.md)
