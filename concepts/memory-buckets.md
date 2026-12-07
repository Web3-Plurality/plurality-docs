---
description: 'A memory bucket is an encrypted, user-owned container of context. Learn what goes in one, how many to create, and how AI agents read and write them.'
---

# What Is a Memory Bucket? Plurality's Unit of AI Memory

> **TL;DR** A memory bucket is an encrypted, user-owned container of context. You create one per part of your life or work (for example _Work_, _Client A_, _Thesis_), fill it with notes, files and saved chats, and decide which AI tools and people can use it.

## What is a memory bucket?

A memory bucket is the underlying primitive of the Open Context Layer. Each bucket holds whatever context belongs to one slice of you: your role, current projects, preferences, documents, decisions or conversation history. Buckets are independent units, so an agent that has access to one bucket does not automatically get access to the others.

You manage buckets in [Memory Studio](../ai-context-flow/memory-studio.md), fill them from the [browser extension](../ai-context-flow/browser-extension.md) or from your AI tools, and expose them to agents through the [AI Context Flow MCP Server](../the-plurality-mcp-server/README.md).

## What can I store in a bucket?

* Notes and text you write or paste in Memory Studio
* Uploaded files such as PDFs, docs and notes
* Context saved from webpages and AI chats with the browser extension
* Memories and whole conversations saved by AI agents through MCP (`save_memory`, `save_conversation`)

## How many buckets should I create?

Create one bucket per context that should stay separate. Common patterns:

| Pattern | Example buckets | Why |
| --- | --- | --- |
| Per project | _Atlas API_, _Mobile app_ | Each coding or product project keeps its own decisions and conventions. |
| Per client | _Client A_, _Client B_ | Client details never end up in another client's work. |
| Per brand | _Brand X voice_ | Every draft starts from the same voice rules. |
| Per agent or job | _LEARN_, _SOCIAL_, _DESIGN_ | Each automated agent knows where to read and write. |
| Per area of life | _Work_, _Personal_, _Health_ | Personal context stays out of work chats. |

## How do AI agents use a bucket?

Over MCP, agents call tools such as `get_user_memory_buckets` to list buckets, `search_memory` for a semantic search, `read_context` to read an item and `save_memory` to write. A connected agent can reach all of your buckets, plus buckets shared with you, and reads the bucket you name in your prompt. See [MCP tools reference](../reference/mcp-tools.md).

In the browser extension, you pick the bucket yourself before you insert context or optimize a prompt.

## Can I share a bucket?

Yes. You can share a bucket with other people, with viewer or contributor access. A viewer cannot add information to the bucket, with or without MCP. See [Share a memory bucket](../how-to/share-a-memory-bucket.md).

## Frequently asked questions

### Are memory buckets encrypted?

Yes. Memory buckets are encrypted, user-owned containers. See [Permissions and privacy](permissions-and-privacy.md) for what that means for access.

### Is a memory bucket the same as a Smart Profile?

No. Smart Profiles were Plurality's earlier product. Memory buckets grew out of the Smart Profile model and are what AI Context Flow uses today. See [Smart Profiles and memory buckets](../smart-profiles/smart-profiles-and-memory-buckets.md).

### How do I create one?

Open Memory Studio and click **Create Memory**, or ask a connected agent to call `create_memory_bucket`. Step by step: [Create a memory bucket](../how-to/create-a-memory-bucket.md).

## Related

* [Create a memory bucket](../how-to/create-a-memory-bucket.md)
* [Choose what each AI can access](../how-to/choose-what-each-ai-can-access.md)
* [Glossary](../reference/glossary.md)
