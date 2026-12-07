---
description: 'Create a Plurality memory bucket in Memory Studio or from any MCP-connected AI agent, then add notes, files and saved chats as starter context.'
---

# How to Create a Memory Bucket

> **TL;DR** Open [Memory Studio](https://app.plurality.network), click **Create Memory**, name the bucket (for example _Work_) and add a few pieces of starter context. Or ask a connected AI agent to create one for you.

## How do I create a bucket in Memory Studio?

1. Open [Memory Studio](https://app.plurality.network/) and sign in.
2. Click **Create Memory**.
3. Give it a name, for example _Work_, _Atlas API_ or _Client A_.
4. Add starter context: your role, current projects, preferences, anything you would want a smart assistant to know. You can also upload files.

## How do I create a bucket from an AI agent?

If your agent is connected through the [MCP server](../the-plurality-mcp-server/README.md), ask it:

> _"Create a new Plurality memory bucket called Thesis."_

The agent calls the `create_memory_bucket` tool. Then ask it to save context: _"Save my research question and outline to Thesis."_ (`save_memory`).

## What should I put in a new bucket?

| Bucket type | Good starter context |
| --- | --- |
| Project | Stack, architecture decisions, conventions, open TODOs |
| Client | Brief, scope, stakeholders, tone, deliverables |
| Brand | Voice rules, banned words, audience, approved claims |
| Course | Syllabus, notes, how you like explanations |

## Frequently asked questions

### How many buckets can I have?

As many as you need for separate contexts. Storage limits depend on your plan; see [pricing](https://plurality.network/ai-context-flow/).

### Can I rename or delete a bucket later?

Yes. You can rename or delete a bucket in [Memory Studio](https://app.plurality.network). Connected agents can also rename a bucket with the `rename_bucket` MCP tool (owner only); the new name must be unique among your buckets. See [MCP tools](../reference/mcp-tools.md).

## Related

* [Memory buckets](../concepts/memory-buckets.md)
* [Choose what each AI can access](choose-what-each-ai-can-access.md)
* [Quickstart](../overview/quickstart.md)
