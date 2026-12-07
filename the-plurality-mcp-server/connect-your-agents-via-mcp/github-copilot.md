---
description: 'Connect GitHub Copilot in VS Code to Plurality memory: add the MCP server over HTTP, sign in with OAuth or a Personal Access Token, and use your memory buckets in Copilot chat.'
---

# Add Plurality Memory to GitHub Copilot in VS Code via MCP

### GitHub Copilot (VS Code)

> **TL;DR** Add the AI Context Flow MCP Server through VS Code's native MCP configuration, sign in with OAuth or a Personal Access Token (PAT), then use it from Copilot Chat in Agent mode.

#### Prerequisites

* VS Code **1.99 or later**
* A paid GitHub Copilot subscription
* GitHub Copilot extension installed in VS Code

**Setup**

1. Open VS Code and press `Cmd+Shift+P` (macOS) or `Ctrl+Shift+P` (Windows/Linux).
2. Run **MCP: Add Server**.
3. Select **HTTP (HTTP or Server-Sent Events)**.
4. Enter the server URL: `https://app.plurality.network/mcp`
5. Name the server: `plurality-memory`
6. Choose **User settings** (all projects) or **Workspace settings** (this project only).
7. Sign in. GitHub Copilot supports both OAuth and a PAT.
   * **OAuth:** VS Code opens app.plurality.network in your browser. Sign in with your Plurality account, then return to VS Code.
   * **Personal Access Token:** Personal Access Tokens need a paid AI Context Flow plan. See [AI Context Flow plans and pricing](https://plurality.network/ai-context-flow/). [Create a PAT in Memory Studio](../../how-to/create-a-personal-access-token.md), then open the `mcp.json` file VS Code created and add your token in an `Authorization` header:

```json
{
  "servers": {
    "plurality-memory": {
      "type": "http",
      "url": "https://app.plurality.network/mcp",
      "headers": {
        "Authorization": "Bearer plur_pat_xxx"
      }
    }
  }
}
```

**Verify**

In Copilot Chat (Agent mode), ask: _"Search my Plurality memory for anything about \[topic]."_ If Copilot calls `search_memory` and returns results, you're connected.

**Troubleshoot**

* _`MCP: Add Server` command not found._ Update VS Code to 1.99 or later.
* _Tools missing in Copilot Chat._ Make sure you're in Agent mode, not Ask or Edit mode.
* _401 Unauthorized from the server._ Your PAT is invalid, expired, or missing required scopes. Regenerate it in Plurality, then run **MCP: List Servers**, pick the server, and reset stored inputs to re-enter it.
* _Tools fail to load after entering the PAT._ Reload the VS Code window (`Cmd/Ctrl+Shift+P → Developer: Reload Window`).

#### Example prompts

* _"Search my Plurality memory for our error-handling conventions."_
* _"Save this refactoring decision to my project bucket."_

#### Limitations

* The `MCP: Add Server` command needs VS Code 1.99 or later.

#### Frequently asked questions

**Which memory buckets can GitHub Copilot see?** All of your buckets, plus buckets shared with you. Name the bucket you want in your prompt. Per-bucket permissions for agents are in development. See [Choose what each AI can access](../../how-to/choose-what-each-ai-can-access.md).

**Will context saved here show up in my other AI tools?** Yes. Every connected tool reads and writes the same buckets, so a memory saved from GitHub Copilot is available in ChatGPT, Claude, Cursor and the rest.

#### Related

* [For developers](../../use-cases/for-developers.md)
* [For teams](../../use-cases/for-teams.md)
* [Verify your MCP connection](../../how-to/verify-your-mcp-connection.md)
* [Troubleshooting](../../reference/troubleshooting.md)
