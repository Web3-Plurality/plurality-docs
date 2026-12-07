---
description: 'Give Claude Code, Cursor, Copilot and ChatGPT one shared project memory over MCP, so architecture, conventions and decisions follow you across tools.'
---

# AI Memory for Developers: One Project Memory for Every Coding Agent

> **TL;DR** Keep one memory bucket per project and connect it to Claude Code, Cursor, GitHub Copilot, Windsurf, ChatGPT or any MCP client. Your architecture, decisions, conventions and the reasons behind them follow you across sessions, tools and teammates.

## Why do coding agents keep forgetting my project?

Every coding agent starts like a new contractor on day one:

* **Every session starts from zero.** You re-explain the stack, the structure and last week's decisions before the agent writes a line, and long sessions lose them again after compaction.
* **Rule files do not travel.** `CLAUDE.md` is invisible to Cursor, `.cursor/rules` is invisible to Claude Code, and every new tool adds another file to keep in sync.
* **The "why" never reaches the repo.** Why you chose an architecture, what you tried and dropped, what the PM decided in a chat: the code cannot tell your agent any of that.

## How does a project bucket fix this?

1. **Create a bucket for each project.** In [Memory Studio](../ai-context-flow/memory-studio.md), add architecture decisions, conventions, API notes, gotchas and specs. Upload ADRs and docs, or let your agents write to it as they work.
2. **Add one MCP server to your tools.** Connect [Claude Code](../the-plurality-mcp-server/connect-your-agents-via-mcp/claude-code.md), [Cursor](../the-plurality-mcp-server/connect-your-agents-via-mcp/cursor.md), [Windsurf](../the-plurality-mcp-server/connect-your-agents-via-mcp/windsurf.md), [GitHub Copilot](../the-plurality-mcp-server/connect-your-agents-via-mcp/github-copilot.md), [Claude](../the-plurality-mcp-server/connect-your-agents-via-mcp/claude-desktop-web.md) or [ChatGPT](../the-plurality-mcp-server/connect-your-agents-via-mcp/chatgpt.md) with the same server URL and sign in. Headless agents and CI use [Personal Access Tokens](../how-to/create-a-personal-access-token.md).
3. **Agents read and write as they go.** Agents search the bucket for what is relevant to the task (`search_memory`), so you do not flood the context window, and save decisions, fixes and learnings back (`save_memory`), with version history.

## What does a week with a project bucket look like?

* **Make the architecture call in Claude.** Talk through the options, then save the decision and the trade-offs to the project bucket. Rejected options stay rejected.
* **Implement in Claude Code.** It pulls the decision and your conventions from the bucket before it touches a file, so conventions apply from the first prompt and survive new sessions.
* **Pick up in Cursor.** A teammate on Cursor, or you in a different tool, reads the same bucket: the design, the open TODOs and yesterday's gotchas are already there.
* **Specs go straight to the agents.** A product manager writes the spec in ChatGPT or Claude and saves it to the bucket. Your coding agent reads it directly, acceptance criteria included.

## Example prompts

* _"Save our decision to use a Postgres outbox for the event store, with the trade-offs, to my Atlas API bucket."_
* _"Search Atlas API for the event store decision and our conventions, then implement it."_
* _"Read the CSV export spec from Atlas API and write the tests first."_

## Does this replace CLAUDE.md or AGENTS.md?

No. Keep repo-specific rules in the repo. Put the knowledge that spans tools, repos and people in the bucket.

| | Rule files in the repo | Project bucket over MCP |
| --- | --- | --- |
| Works in | The tools that support that file | Claude Code, Cursor, Copilot and any MCP client |
| Decisions made outside the repo | No | Yes, from any chat or spec |
| Shared across several repos | No | Yes |

## How do I stay in control?

* Every MCP connection is scoped per agent, and you can revoke an agent's access at any time.
* Version history shows what an agent or teammate changed, so you can restore an earlier version.
* OAuth sign-in for desktop tools, Personal Access Tokens for headless agents and pipelines.
* Your data is never sold or used for training, and you can export everything as Markdown.

## Frequently asked questions

### Which coding tools are supported?

Claude Code, Cursor, Windsurf, GitHub Copilot (VS Code), LM Studio, Lovable, Replit and any other MCP client. See [Supported AI clients](../reference/supported-ai-clients.md).

### Is the MCP server free?

The MCP server is included on every plan, including Free. See [plans](https://plurality.network/ai-context-flow/).

{% hint style="warning" %}
**[verify]** The pricing table lists Personal Access Tokens under the Plus plan, while the platforms FAQ says PATs are on every plan. Confirm which plans include PATs.
{% endhint %}

## Related

* [Claude Code guide](../the-plurality-mcp-server/connect-your-agents-via-mcp/claude-code.md)
* [MCP tools reference](../reference/mcp-tools.md)
* [For teams](for-teams.md)
