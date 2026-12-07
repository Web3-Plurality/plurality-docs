---
description: 'What a connected AI agent can reach in Plurality today, how to keep agent connections separate, revoke any one instantly, and share buckets with people per bucket.'
---

# How to Choose What Each AI Can Access

> **TL;DR** Today, a connected AI agent can reach all of your memory buckets, plus buckets shared with you. Per-bucket permissions for agents are in development. What you can do now: use a separate connection or Personal Access Token per agent or environment, revoke any one of them instantly, name the bucket you want in your prompts, and share buckets per bucket with people.

## How do permissions work?

* **Agents reach all your buckets.** A connected agent can reach all of your buckets, plus buckets shared with you. Per-bucket permissions for agents are in development.
* **Separate connections.** Each connection, OAuth client and [Personal Access Token](create-a-personal-access-token.md) is separate, so you can revoke one agent without affecting the others.
* **Instant revocation.** Revoke a connection or delete its token and the agent loses access on its next request.
* **Sharing with people is per bucket.** You share a bucket with viewer or contributor access, and can revoke it at any time. See [Share a memory bucket](share-a-memory-bucket.md).

See [Permissions and privacy](../concepts/permissions-and-privacy.md) for the full model.

## How do I limit an agent to specific buckets?

Not yet. Per-bucket permissions for agents are in development. Until then, a connected agent can reach all of your buckets, plus buckets shared with you, so use separate buckets and name the one you want in your prompt, for example _"Using my Work bucket, ..."_.

For headless agents and environments, create a separate [Personal Access Token](create-a-personal-access-token.md) per agent or environment (for example dev, staging and prod), so you can revoke one without affecting the others.

## How do I revoke an agent?

Revoke its connection or delete its token in the dashboard. Revocation is instant. If you used a Personal Access Token, also remove it from the agent's configuration.

## Frequently asked questions

### Does a shared bucket follow the same rules?

Yes, and sharing adds roles. If someone shared a bucket with you with viewer access, you cannot add information to it, with or without MCP.

## Related

* [Share a memory bucket](share-a-memory-bucket.md)
* [MCP server permissions and security](../the-plurality-mcp-server/README.md#permissions-and-security)
