---
description: 'Add the AI Context Flow MCP server to Windsurf with a Personal Access Token in mcp_config.json so Windsurf can read and save your memory buckets.'
---

# Connect Windsurf to Plurality Memory via MCP (Token Setup)

> **TL;DR** Edit one JSON file, restart Windsurf, OAuth on first use.

#### Prerequisites

* Windsurf installed
* Personal Access Token created on the Memory Studio

#### Setup

For remote http mcp connections, windsurf only allows with Personal Access Tokens (PATs).&#x20;

Read more [here](../#personal-access-token-api-key) on how to create one from Memory Studio.



1. Edit (or create) the raw mcp config file<br>
   * macOS: `~/.codeium/windsurf/mcp_config.json`
   * Windows: `%USERPROFILE%\.codeium\windsurf\mcp_config.json`

```json
{
  "mcpServers": {
    "plurality-memory": {
      "disabled": false,
      "headers": {
        "Authorization": "Bearer plur_pat_xxx"
      },
      "serverUrl": "https://app.plurality.network/mcp"
    }
  }
}
```

2. Restart Windsurf.
3. Open the Cascade panel (agent sidebar). The Plurality tools become available to the AI agent.
4. On first use, Windsurf opens your browser for OAuth login.

#### Verify

In Cascade, ask: _"List my Plurality memory buckets."_

If the agent calls `get_user_memory_buckets` and returns results, you're connected.

#### Troubleshoot

**Tools missing in Cascade.** Confirm the JSON key is `serverUrl` (not `url`). Windsurf is picky about this.

**OAuth completes but no response.** Restart Windsurf fully and try again.

**Personal Access Token was correct.** Make sure the header name is exactly _Authorization_ and the value is _Bearer \<your access token starting with plur\_pat\_>_

#### Example prompts

* _"Search my project bucket for the deployment checklist."_
* _"Save today's debugging notes to my project bucket."_

#### Limitations

* Restart Windsurf fully after editing `mcp_config.json`.

{% hint style="warning" %}
**[verify]** This page's TL;DR says "OAuth on first use" but the connect hub table and the supported platforms page list Windsurf as PAT. Confirm which applies.
{% endhint %}

#### Frequently asked questions

**Which memory buckets can Windsurf see?** Only the buckets you permit for this connection. See [Choose what each AI can access](../../how-to/choose-what-each-ai-can-access.md).

**Will context saved here show up in my other AI tools?** Yes. Every connected tool reads and writes the same buckets, so a memory saved from Windsurf is available in ChatGPT, Claude, Cursor and the rest.

#### Related

* [For developers](../../use-cases/for-developers.md)
* [Verify your MCP connection](../../how-to/verify-your-mcp-connection.md)
* [Troubleshooting](../../reference/troubleshooting.md)
