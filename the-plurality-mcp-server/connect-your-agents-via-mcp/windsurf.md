---
description: 'Add the AI Context Flow MCP server to Windsurf in mcp_config.json with OAuth or a Personal Access Token so Windsurf can read and save your memory buckets.'
---

# Connect Windsurf to Plurality Memory via MCP (OAuth or Token Setup)

> **TL;DR** Edit one JSON file, restart Windsurf, then sign in with OAuth on first use or connect with a Personal Access Token.

#### Prerequisites

* Windsurf installed
* A Plurality account, or a Personal Access Token from Memory Studio if you use token setup

#### Setup

Windsurf supports both OAuth and a Personal Access Token (PAT). Use OAuth if you can open a browser to sign in. Use a PAT if you prefer a token or the sign-in window does not open. [Create a PAT in Memory Studio](../../how-to/create-a-personal-access-token.md) first.

1. Edit (or create) the raw MCP config file.
   * macOS: `~/.codeium/windsurf/mcp_config.json`
   * Windows: `%USERPROFILE%\.codeium\windsurf\mcp_config.json`
2. Add the server.

**Option A: OAuth.** Add the server URL without a token:

```json
{
  "mcpServers": {
    "plurality-memory": {
      "disabled": false,
      "serverUrl": "https://app.plurality.network/mcp"
    }
  }
}
```

**Option B: Personal Access Token.** Personal Access Tokens need a paid AI Context Flow plan. See [AI Context Flow plans and pricing](https://plurality.network/ai-context-flow/). Add your token in an `Authorization` header:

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

3. Restart Windsurf.
4. Open the Cascade panel (agent sidebar). With OAuth, Windsurf opens your browser on first use so you can sign in with your Plurality account. The AI Context Flow tools then become available to the agent.

#### Verify

In Cascade, ask: _"List my Plurality memory buckets."_

If the agent calls `get_user_memory_buckets` and returns results, you're connected.

#### Troubleshoot

**Tools missing in Cascade.** Confirm the JSON key is `serverUrl` (not `url`). Windsurf is picky about this.

**OAuth completes but no response.** Restart Windsurf fully and try again.

**Personal Access Token is rejected.** Make sure the header name is exactly _Authorization_ and the value is _Bearer \<your access token starting with plur\_pat\_>_

#### Example prompts

* _"Search my project bucket for the deployment checklist."_
* _"Save today's debugging notes to my project bucket."_

#### Limitations

* Restart Windsurf fully after editing `mcp_config.json`.

#### Frequently asked questions

**Which memory buckets can Windsurf see?** All of your buckets, plus buckets shared with you. Name the bucket you want in your prompt. Per-bucket permissions for agents are in development. See [Choose what each AI can access](../../how-to/choose-what-each-ai-can-access.md).

**Will context saved here show up in my other AI tools?** Yes. Every connected tool reads and writes the same buckets, so a memory saved from Windsurf is available in ChatGPT, Claude, Cursor and the rest.

#### Related

* [For developers](../../use-cases/for-developers.md)
* [Verify your MCP connection](../../how-to/verify-your-mcp-connection.md)
* [Troubleshooting](../../reference/troubleshooting.md)
