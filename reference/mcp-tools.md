---
description: 'Reference for all 20 AI Context Flow MCP server tools: search, read, save, edit, move, copy, delete, restore, version history, bucket sharing and activity.'
---

# AI Context Flow MCP Tools Reference

> **TL;DR** The AI Context Flow MCP server at `https://app.plurality.network/mcp` exposes 20 tools. Agents can find and read your memory, save new context, edit and organize items and buckets, delete and restore items, and roll back to earlier versions. Connected agents can reach all of your buckets, plus buckets shared with you.

## Which tools does the server expose?

### Find and read

| Tool | What it does | Key parameters | Example prompt |
| --- | --- | --- | --- |
| `get_user_memory_buckets` | List your memory buckets with the items inside each one. Can also list only trashed items. | `include_trashed` | _"What's in my memory?"_ |
| `list_items_in_memory_bucket` | List the items in one bucket with their metadata (title, description, type, size), but not their content. Can also list only trashed items. | `profile_id`, `include_trashed` | _"List what's in my Work bucket."_ |
| `search_memory` | Semantic search across all your buckets, including buckets shared with you, or only the buckets you name. Returns previews and relevance scores. Works best with English queries. | `query`, `profile_ids`, `k` | _"Search my memory for the event store decision."_ |
| `read_context` | Read the full content of an item, with pagination for large documents. | `context_id`, `start_chunk`, `limit` | _"Open the CSV export spec and read it fully."_ |
| `get_bucket_activity` | Show recent activity in a bucket: items created, edited, renamed, moved, deleted and restored, with who did it and when. | `bucket_id`, `limit` (default 20, max 50) | _"What changed in the Atlas bucket this week?"_ |
| `get_bucket_access` | List who has access to a bucket and their role (contributor or viewer). Owner only. | `bucket_id` | _"Who is my Brand bucket shared with?"_ |

### Save and create

| Tool | What it does | Key parameters | Example prompt |
| --- | --- | --- | --- |
| `save_memory` | Save text to a bucket. A title is generated if you don't give one. | `profile_id`, `content`, `title` | _"Save this decision to Atlas API."_ |
| `save_conversation` | Save a conversation (chat history) to a bucket. | `profile_id`, `chat_history`, `title` | _"Save this conversation to my Work bucket."_ |
| `create_memory_bucket` | Create a new bucket. | `bucket_name` | _"Create a bucket called Thesis."_ |

### Edit and organize

| Tool | What it does | Key parameters | Example prompt |
| --- | --- | --- | --- |
| `update_context_metadata` | Change an item's title or description without touching its content. | `context_id`, `title`, `description` | _"Rename that note to Q3 launch plan."_ |
| `replace_context_content` | Replace an item's full content. The previous content is kept in version history. | `context_id`, `content` | _"Update the pricing doc with the new tiers."_ |
| `move_context` | Move an item to another bucket. | `context_id`, `target_bucket_id` | _"Move the onboarding notes to the Team bucket."_ |
| `copy_context` | Copy an item into another bucket. The original stays where it is. | `context_id`, `target_bucket_id` | _"Copy the brand voice guide into the Client A bucket."_ |
| `rename_bucket` | Rename a bucket. Owner only, and the name must be unique among your buckets. | `bucket_id`, `new_name` | _"Rename my Work bucket to Atlas."_ |
| `duplicate_bucket` | Create a full copy of a bucket. Uses storage and credits in proportion to the bucket's size. | `source_bucket_id`, `new_name` | _"Duplicate my template bucket for a new client."_ |

### Delete and restore

| Tool | What it does | Key parameters | Example prompt |
| --- | --- | --- | --- |
| `delete_context` | Move an item to the trash. It disappears from search and lists right away. | `context_id` | _"Delete the old roadmap note."_ |
| `restore_context` | Restore a trashed item to its bucket. How far back you can restore depends on your plan: Plus keeps 30 days and Pro keeps 90 days. | `context_id` | _"Bring back the roadmap note I deleted."_ |

### Version history

| Tool | What it does | Key parameters | Example prompt |
| --- | --- | --- | --- |
| `get_context_versions` | List an item's versions, with when each was edited, who edited it and whether it can be restored on your plan. | `context_id` | _"Who changed this doc, and when?"_ |
| `read_context_version` | Read the content of one earlier version. | `context_id`, `version_id` | _"Show me what this looked like last Monday."_ |
| `restore_context_to_version` | Roll an item back to an earlier version. The current content is archived. | `context_id`, `version_id` | _"Roll this doc back to yesterday's version."_ |

## How do agents usually combine them?

1. `get_user_memory_buckets` to find the right bucket.
2. `search_memory` to find relevant items without loading everything into the context window.
3. `read_context` to read the full item.
4. `save_memory` or `save_conversation` to write back what was decided or learned.

To change an existing item, the agent first calls `read_context` to get its latest state. Edits, deletes, copies and rollbacks fail if the item changed in the meantime, so an agent never overwrites someone else's newer edit. Agents are told to confirm with you before moving, copying, renaming, duplicating or rolling back.

## What controls what a tool can reach?

A connected agent can reach all of your buckets, plus buckets shared with you. Per-bucket permissions for agents are in development. Write tools fail on buckets that were shared with you with viewer access. Changing who a bucket is shared with is done in [Memory Studio](../ai-context-flow/memory-studio.md), not through MCP. See [Permissions and privacy](../concepts/permissions-and-privacy.md).

## Server facts

| | |
| --- | --- |
| URL | `https://app.plurality.network/mcp` |
| Transport | Streamable HTTP |
| Auth | OAuth 2.1 with Dynamic Client Registration, or a Personal Access Token in an `Authorization: Bearer` header |
| Tools | 20 |
| Source code | [github.com/Web3-Plurality/plurality-mcp-server](https://github.com/Web3-Plurality/plurality-mcp-server) |

## Related

* [The AI Context Flow MCP Server](../the-plurality-mcp-server/README.md)
* [Verify your MCP connection](../how-to/verify-your-mcp-connection.md)
