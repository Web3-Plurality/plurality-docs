---
description: 'Control which memory buckets each connected AI agent can read or write in Plurality, and revoke an agent instantly from your dashboard.'
---

# How to Choose What Each AI Can Access

> **TL;DR** Every AI agent you connect gets its own access scope, and permissions are set per bucket. Give an agent only the buckets it needs, and revoke access in your Plurality dashboard at any time; the agent loses access on its next request.

## How do permissions work?

* **Per agent.** Granting Claude Desktop access to your _Work_ bucket does not grant any other tool access to it.
* **Per bucket.** An agent permitted on one bucket is not automatically permitted on others.
* **Instant revocation.** Pull a permission and the agent loses access on its next request.

See [Permissions and privacy](../concepts/permissions-and-privacy.md) for the full model.

## How do I limit an agent to specific buckets?

1. Open your Plurality dashboard ([Memory Studio](https://app.plurality.network)).
2. Go to the connected agent or MCP connection.
3. Choose the buckets this agent may use.
4. Save.

For headless agents, create a separate [Personal Access Token](create-a-personal-access-token.md) per agent or environment (for example dev, staging and prod), so you can revoke one without affecting the others.

{% hint style="warning" %}
**[verify]** Steps 2 to 4 are a placeholder. The docs say per-agent and per-bucket permissions exist and are managed in the dashboard, but do not describe the UI. Replace with the exact menu names and a screenshot.
{% endhint %}

## How do I revoke an agent?

Remove its permission or delete its token in the dashboard. Revocation is instant. If you used a Personal Access Token, also remove it from the agent's configuration.

## Frequently asked questions

### Does a shared bucket follow the same rules?

Yes, and sharing adds roles. If someone shared a bucket with you with viewer access, you cannot add information to it, with or without MCP.

## Related

* [Share a memory bucket](share-a-memory-bucket.md)
* [MCP server permissions and security](../the-plurality-mcp-server/README.md#permissions-and-security)
