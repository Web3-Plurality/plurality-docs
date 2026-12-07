---
description: 'How Plurality controls access to your AI memory: separate agent connections, per-bucket sharing with people, viewer and contributor roles, instant revocation and data ownership.'
---

# Permissions and Privacy: Who Can See Your AI Memory

> **TL;DR** You own your memory buckets. Each connected AI agent can reach all of your buckets, plus buckets shared with you, and you can revoke any connection at any time. People you share with get access only to the buckets you share, per bucket. Plurality does not sell your data or use it to train AI models.

## How do permissions work?

The [AI Context Flow MCP Server](../the-plurality-mcp-server/README.md) enforces these rules:

1. **Agents reach all your buckets.** Today, a connected agent can reach all of your buckets, plus buckets shared with you. Per-bucket permissions for agents are in development. Name the bucket you want in your prompt.
2. **Separate connections.** Each connection, OAuth client and Personal Access Token is separate. Revoking one does not affect the others.
3. **Per-bucket sharing with people.** When you share with another person, you share one bucket at a time with viewer or contributor access.
4. **Revocation is instant.** Revoke a connection or delete a token in your Plurality dashboard and the agent loses access on its next request.

When an agent makes a request, the server verifies authentication and then fetches or writes context.

## What happens when I share a bucket with someone?

You can give another person **viewer** or **contributor** access to a bucket. A viewer can read but cannot add information to that bucket, with or without MCP. You can revoke access at any time. See [Share a memory bucket](../how-to/share-a-memory-bucket.md).

## Who owns my data?

You do. The same ownership model that Plurality built for [Smart Profiles](../smart-profiles/README.md) applies to memory buckets: no platform owns, controls or can manipulate your data. Plurality does not sell your data or use it to train AI models, and you can export individual memories as Markdown, delete individual memories, or delete your account. See [Export or delete your data](../how-to/export-or-delete-your-data.md).

## What does an AI tool's credential have to do with Plurality?

Nothing. OAuth and Personal Access Tokens are cached locally by the client. Plurality never receives, stores or sees the credentials of the AI tools you connect.

## How should I handle Personal Access Tokens?

Treat them like passwords. Never commit them to source control, and rotate them when team members leave or when you want to cut off a specific agent. See [Create a Personal Access Token](../how-to/create-a-personal-access-token.md).

## Frequently asked questions

### Can an AI agent see all of my buckets?

Yes. Today, a connected agent can reach all of your buckets, plus buckets shared with you. Per-bucket permissions for agents are in development. To keep an agent's work focused, name the bucket you want in your prompt, for example _"Using my Work bucket, ..."_.

### Does the browser extension send context automatically?

No. The extension inserts context when you ask for it. Over MCP, the AI decides when to read or save memory.

### What happens to my data if I delete my account?

Deleting your account permanently erases your memories, files and account data, except records Plurality is legally required to keep, such as invoices. To delete it, open your profile icon in [app.plurality.network](https://app.plurality.network) and go to **Help & Support → Account → Delete Account**. See [Export or delete your data](../how-to/export-or-delete-your-data.md).

## Related

* [Choose what each AI can access](../how-to/choose-what-each-ai-can-access.md)
* [Memory buckets](memory-buckets.md)
* [MCP server authentication](../the-plurality-mcp-server/README.md#authentication)
