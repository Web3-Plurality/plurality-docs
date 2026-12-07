---
description: 'How Plurality Smart Profiles relate to memory buckets: what carried over, what changed, and which one to use for new AI Context Flow work.'
---

# Smart Profiles vs Memory Buckets: What Changed

> **TL;DR** Smart Profiles were Plurality's original user-owned, decentralized context containers for apps and AI agents. Memory buckets are their architectural offspring and the primitive that AI Context Flow uses today. For new work with AI tools, use memory buckets; Smart Profiles developer guides remain for existing integrations.

## What is the difference?

| | Smart Profiles (previous iteration) | Memory buckets (today) |
| --- | --- | --- |
| Purpose | Decentralized login and profile for apps, carrying preferences and interests | Context containers that AI tools read and write |
| Identity | Controlled through DIDs created from wallets; sign in with email, Google, a Web3 wallet or others | Plurality account; agents connect with OAuth or a Personal Access Token |
| How apps use it | Embedded wallet widget and SDKs | MCP server and the AI Context Flow extension |
| Multiple contexts | Plural identities: several profiles (work, play, creator) tied to one root identity | Many buckets: one per project, client, brand or area of life |
| Ownership | Users retain 100% ownership | Same ownership model |

## What carried over?

* **User ownership.** No platform owns, controls or can manipulate your data, not even Plurality Network.
* **Plural contexts.** Separate profiles became separate buckets.
* **Programmable privacy.** You decide what is shared, with whom, and under what conditions.

## Which should I use?

* Building with ChatGPT, Claude, Cursor or your own agents: use [memory buckets](../concepts/memory-buckets.md) through the [MCP server](../the-plurality-mcp-server/README.md).
* Maintaining an existing Smart Profiles login integration: see the [Developer Guides](developer-guides/README.md).

{% hint style="warning" %}
**[verify]** Confirm whether Smart Profiles and their SDKs are still maintained, and whether Smart Profiles data can be moved into memory buckets. Neither is stated in the current docs.
{% endhint %}

## Related

* [Smart Profiles](README.md)
* [Concepts](../concepts/README.md)
