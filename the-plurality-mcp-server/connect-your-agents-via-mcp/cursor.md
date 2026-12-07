---
description: 'Connect Cursor to Plurality memory buckets by adding the MCP server to mcp.json, globally or per project, then sign in with OAuth on first use.'
---

# Add Persistent Memory to Cursor with the AI Context Flow MCP Server

> **TL;DR** Edit one JSON file, restart Cursor, OAuth on first use.

#### Prerequisites

* Cursor installed

#### Setup

Cursor supports global config (all projects) or project-level config.

**Global setup.** Edit `~/.cursor/mcp.json` (create the file if it doesn't exist):

```json
{
  "mcpServers": {
    "plurality-memory": {
      "url": "https://app.plurality.network/mcp"
    }
  }
}
```

**Project-level setup.** Create `.cursor/mcp.json` in your project root with the same content.

After saving the config, **fully restart Cursor** (quit and reopen, not just close the window).

#### Verify

Navigate to **Settings → MCP**. The `plurality-memory` server should show a green active status.

On first use, Cursor opens your browser to complete OAuth. After authentication, the tools are available in your chat input.

#### Troubleshoot

**Server shows red / inactive in Settings → MCP.** Check the JSON. Most issues are typos or missing commas. Confirm the URL is exactly `https://app.plurality.network/mcp`.

**OAuth never opens.** Try sending a chat message. Cursor triggers OAuth lazily on first tool call.

**Tools work in one project but not another.** You added project-level config in one and not the other. Move the config to `~/.cursor/mcp.json` for global access.

#### Example prompts

* _"Search my project bucket for the API conventions, then implement the endpoint."_
* _"Save this architecture decision to my project bucket."_

#### Limitations

* Project-level config only applies to that project. Use the global `~/.cursor/mcp.json` to connect every project.

#### Frequently asked questions

**Which memory buckets can Cursor see?** All of your buckets, plus buckets shared with you. Name the bucket you want in your prompt. Per-bucket permissions for agents are in development. See [Choose what each AI can access](../../how-to/choose-what-each-ai-can-access.md).

**Will context saved here show up in my other AI tools?** Yes. Every connected tool reads and writes the same buckets, so a memory saved from Cursor is available in ChatGPT, Claude, Cursor and the rest.

**Global or project-level config?** Global connects every project; project-level lets you limit Plurality to specific repos.

#### Related

* [For developers](../../use-cases/for-developers.md)
* [For teams](../../use-cases/for-teams.md)
* [Verify your MCP connection](../../how-to/verify-your-mcp-connection.md)
* [Troubleshooting](../../reference/troubleshooting.md)
