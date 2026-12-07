---
description: 'How Plurality controls access to your AI memory: per-agent and per-bucket permissions, viewer and editor sharing, instant revocation and data ownership.'
---

# Permissions and Privacy: Who Can See Your AI Memory

> **TL;DR** You own your memory buckets. Each connected AI agent and each person you share with gets access only to the buckets you allow, and you can revoke that access at any time. Plurality does not sell your data or use it to train AI models.

## How do permissions work?

The [Plurality MCP Server](../the-plurality-mcp-server/README.md) enforces three rules:

1. **Per-agent permissions.** Each connected agent has its own access scope. Granting Claude Desktop access to your _Work_ bucket does not grant any other tool access to it.
2. **Per-bucket permissions.** Buckets are independent units. An agent permitted on one is not automatically permitted on others.
3. **Revocation is instant.** Remove a permission in your Plurality dashboard and the agent loses access on its next request.

When an agent makes a request, the server verifies authentication, checks permissions, and only then fetches or writes context.

## What happens when I share a bucket with someone?

You can give another person **viewer** or **editor** access to a bucket. A viewer can read but cannot add information to that bucket, with or without MCP. You can revoke access at any time. See [Share a memory bucket](../how-to/share-a-memory-bucket.md).

## Who owns my data?

You do. The same ownership model that Plurality built for [Smart Profiles](../smart-profiles/README.md) applies to memory buckets: no platform owns, controls or can manipulate your data. According to [plurality.network](https://plurality.network/ai-context-flow/), Plurality does not sell your data or use it to train AI models, and you can export a bucket as Markdown, delete individual memories, or delete your account. See [Export or delete your data](../how-to/export-or-delete-your-data.md).

{% hint style="warning" %}
**[verify]** The marketing site says the product is "built on Trusted Execution Environments (TEEs)". The docs only say buckets are encrypted. Confirm the exact encryption and TEE model before you publish a stronger claim here.
{% endhint %}

## What does an AI tool's credential have to do with Plurality?

Nothing. OAuth and Personal Access Tokens are cached locally by the client. Plurality never receives, stores or sees the credentials of the AI tools you connect.

## How should I handle Personal Access Tokens?

Treat them like passwords. Never commit them to source control, and rotate them when team members leave or when you want to cut off a specific agent. See [Create a Personal Access Token](../how-to/create-a-personal-access-token.md).

## Frequently asked questions

### Can an AI agent see all of my buckets?

No. It sees only the buckets you have permitted for that agent.

### Does the browser extension send context automatically?

No. The extension inserts context when you ask for it. Over MCP, the AI decides when to read or save memory, within the permissions you set.

### What happens to my data if I delete my account?

According to the product FAQ, deleting your account permanently erases your memories, files and account data, except records Plurality is legally required to keep, such as invoices.

## Related

* [Choose what each AI can access](../how-to/choose-what-each-ai-can-access.md)
* [Memory buckets](memory-buckets.md)
* [MCP server authentication](../the-plurality-mcp-server/README.md#authentication)
