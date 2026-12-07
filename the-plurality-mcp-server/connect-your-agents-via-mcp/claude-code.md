---
description: 'Add the AI Context Flow MCP server to Claude Code with one claude mcp add command so project context and decisions persist across sessions and tools.'
---

# Give Claude Code Persistent Memory with the AI Context Flow MCP Server

> **TL;DR** One CLI command, one OAuth flow.

#### Prerequisites

* Claude Code installed and logged in

#### Setup

In your terminal:

```
claude mcp add --transport http plurality-memory https://app.plurality.network/mcp
```

Then authenticate inside Claude Code:

```
> /mcp
```

This opens an OAuth browser window. Sign in with your Plurality account. Tokens are cached locally.

#### Verify

In a Claude Code session, ask: _"List my memory buckets."_

If Claude calls `get_user_memory_buckets` and returns results, you're connected.

#### Troubleshoot

**`claude: command not found`.** Make sure Claude Code is installed and on your `$PATH`.

**`/mcp` shows the server but no tools.** OAuth may not have completed. Run `/mcp` again and follow the browser prompt.

**Need to disconnect.** Run `claude mcp remove plurality-memory`.

#### Example prompts

* _"Search my project bucket for our conventions before you start."_
* _"Save what we learned about the flaky test to my project bucket."_

#### Limitations

* Keep repo-specific rules in `CLAUDE.md`; use the bucket for knowledge that spans tools, repos and people.

#### Frequently asked questions

**Which memory buckets can Claude Code see?** All of your buckets, plus buckets shared with you. Name the bucket you want in your prompt. Per-bucket permissions for agents are in development. See [Choose what each AI can access](../../how-to/choose-what-each-ai-can-access.md).

**Will context saved here show up in my other AI tools?** Yes. Every connected tool reads and writes the same buckets, so a memory saved from Claude Code is available in ChatGPT, Claude, Cursor and the rest.

**Does project memory survive compaction?** Yes. Context lives in your bucket, not in the session, so a new session can search it again.

#### Related

* [For developers](../../use-cases/for-developers.md)
* [For AI workflows](../../use-cases/for-ai-workflows.md)
* [Verify your MCP connection](../../how-to/verify-your-mcp-connection.md)
* [Troubleshooting](../../reference/troubleshooting.md)
