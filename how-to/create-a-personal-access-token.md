---
description: 'Create a Plurality Personal Access Token for headless agents, scripts and CI: generate it in Memory Studio, set an expiry and pass it as a Bearer header.'
---

# How to Create a Personal Access Token (PAT)

> **TL;DR** In Memory Studio go to **Connect via MCP → Manage MCP tokens → Create Token**, name the token and set its expiry, copy it (it is shown only once), and send it as `Authorization: Bearer plur_pat_xxx` from your MCP client.

## What do I need?

* A paid AI Context Flow plan.

## When should I use a PAT instead of OAuth?

Use OAuth for desktop apps and IDEs where a browser window can open. Use a PAT where OAuth is impractical: self-hosted agents, headless deployments, scripts, n8n flows and CI pipelines, or clients that do not support OAuth with Dynamic Client Registration.

## How do I create one?

1. Open your Plurality dashboard and go to **Connect via MCP → Manage MCP tokens → Create Token**.
2. Give the token a name and set its expiry.
3. Copy the token that is generated. It is shown only once.
4. Add it to your MCP client's configuration as a header:

```
Authorization: Bearer plur_pat_xxx
```

<figure><img src="../.gitbook/assets/image (6).png" alt="Memory Studio Connect via MCP screen with Manage MCP tokens and the Create Token button"><figcaption></figcaption></figure>

## Example configuration

```json
{
  "mcpServers": {
    "plurality-memory": {
      "url": "https://app.plurality.network/mcp",
      "headers": {
        "Authorization": "Bearer plur_pat_your-access-token"
      }
    }
  }
}
```

The exact format differs per client. See [Windsurf](../the-plurality-mcp-server/connect-your-agents-via-mcp/windsurf.md), [LM Studio](../the-plurality-mcp-server/connect-your-agents-via-mcp/lm-studio.md), [TypingMind](../the-plurality-mcp-server/connect-your-agents-via-mcp/typingmind.md), [OpenClaw](../the-plurality-mcp-server/connect-your-agents-via-mcp/openclaw.md) and [n8n](../the-plurality-mcp-server/connect-your-agents-via-mcp/n8n.md).

## How do I keep tokens safe?

* Treat PATs like passwords. Never commit them to source control.
* Use one token per agent or environment (dev, staging, prod).
* Rotate tokens when team members leave, or delete one to cut off a specific agent.

## Frequently asked questions

### Which plans include Personal Access Tokens?

A paid plan. The MCP server with OAuth sign-in is included on every plan, including Free. Personal Access Tokens need a paid plan. See [AI Context Flow plans and pricing](https://plurality.network/ai-context-flow/).

### I lost my token. Can I see it again?

No. It is shown only once. Create a new token and delete the old one.

## Related

* [MCP server authentication](../the-plurality-mcp-server/README.md#personal-access-token-api-key)
* [Choose what each AI can access](choose-what-each-ai-can-access.md)
