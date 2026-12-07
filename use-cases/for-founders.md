---
description: "Give your company one AI Context Flow memory bucket for product decisions, positioning, and build context, then reuse it in ChatGPT, Claude, Cursor, and other connected tools."
---

# AI memory for founders: one company context across every tool

> **TL;DR** AI Context Flow lets you keep company context (product decisions, positioning, and build notes) in memory buckets you control, then reuse that context in ChatGPT, Claude, Cursor, and other connected tools so you are not re-explaining the company in every new chat.

## Why do I keep re-briefing my own AI tools?

Founders typically move between a chat assistant, a coding agent, and drafting tools in the same week. Each tool starts without the others' context: a product decision made in Claude is not in Cursor, and positioning you dialed in for a customer email is not in the next ChatGPT chat.

The docs describe memory buckets as user-owned containers you can split by part of life or work (for example work versus personal, or one bucket per project). The [MCP server](../the-plurality-mcp-server/README.md) and the [browser extension](../ai-context-flow/browser-extension.md) both read from and write to those same buckets.

## How do I set this up for the company?

1. In [Memory Studio](../ai-context-flow/memory-studio.md), [create a memory bucket](../how-to/create-a-memory-bucket.md) for the company or for the current product. Add decisions, constraints, positioning, and any docs you already have. Keep a separate personal bucket if you do not want personal context mixed into company work; see [Memory buckets](../concepts/memory-buckets.md).
2. Connect the tools you already use to the [Plurality MCP server](../the-plurality-mcp-server/README.md) (`https://app.plurality.network/mcp`) and sign in, or install the [browser extension](../ai-context-flow/browser-extension.md) for web assistants. Typical founder setup guides:
   - [Claude Desktop/Web](../the-plurality-mcp-server/connect-your-agents-via-mcp/claude-desktop-web.md)
   - [ChatGPT](../the-plurality-mcp-server/connect-your-agents-via-mcp/chatgpt.md)
   - [Cursor](../the-plurality-mcp-server/connect-your-agents-via-mcp/cursor.md)
   - [Claude Code](../the-plurality-mcp-server/connect-your-agents-via-mcp/claude-code.md)
   - [Lovable](../the-plurality-mcp-server/connect-your-agents-via-mcp/lovable.md), if you use it to build
3. [Verify the MCP connection](../how-to/verify-your-mcp-connection.md), then work in whichever tool fits the task and name the company bucket.
4. If you have a cofounder or first hire, share that bucket rather than forwarding a doc. See [AI memory for teams](for-teams.md) and [Share a memory bucket](../how-to/share-a-memory-bucket.md).

The [Quickstart](../overview/quickstart.md) covers the shortest path to a first connected tool.

## What does a week with one company bucket look like?

**Make the product call in Claude.** Talk through an option, then ask Claude to save the decision and the reasons to the company bucket (MCP `save_memory`, or edit the item in Memory Studio). The developers audience page uses this pattern for architecture decisions.

**Build from the same decision in Cursor or Claude Code.** In a new coding session, ask the agent to search the company bucket before it edits files, so it follows the decision you just saved. See [AI memory for developers](for-developers.md).

**Draft an update or launch note in ChatGPT.** Switch to ChatGPT, still connected to the same bucket, and ask it to draft from the current positioning and the decision you saved. You should not need to paste that context again if the connection is working. See [Share memory between ChatGPT and Claude](share-memory-between-chatgpt-and-claude.md). If you maintain brand or voice rules, the marketers pattern (one bucket for voice and approved claims) is on [AI memory for marketers](for-marketers.md).

**Optional: a cofounder picks up the same bucket.** Share the bucket and let them connect their own tools.

{% hint style="warning" %}
**[verify]** Sharing permission names, whether a viewer needs an account, and plan limits are listed on the teams page and still need confirmation before you treat them as docs facts.
{% endhint %}

{% hint style="info" %}

This page does not describe fundraising CRMs, investor databases, cap-table tools, or Slack/email integrations. Those are not documented as AI Context Flow features.

{% endhint %}

## Frequently asked questions

### Is this different from the developers or marketers pages?

The product is the same. If most of your pain is coding agents forgetting the project, start with [AI memory for developers](for-developers.md). If most of it is keeping a voice or claims consistent, start with [AI memory for marketers](for-marketers.md). This page is for people who do both, and who switch tools in the same week.

### Can I keep company context out of a personal ChatGPT memory?

Use separate buckets and only name or attach the company bucket when you want the tool to see it. Built-in ChatGPT or Claude memory is a different store; this page is about Plurality buckets. See [Permissions and privacy](../concepts/permissions-and-privacy.md).

### Can a small agent team use the same company bucket?

Yes, any MCP-compatible agent you connect can read and write buckets you permission it for. For multi-agent and automation patterns (including the limit that AI Context Flow does not post, send, or pay on its own), see [AI memory for AI workflows](for-ai-workflows.md).

### Which plan do I need?

{% hint style="warning" %}
**[verify]** Do not copy pricing here. The product page describes a free plan, a trial, and paid plans. Some marketing copy treats Personal Access Tokens as a Plus or Pro feature, while current MCP docs describe tokens as available for headless use. Confirm plan limits in the docs FAQ before publishing.
{% endhint %}

## Related

- [Quickstart](../overview/quickstart.md)
- [AI memory for developers](for-developers.md)
- [AI memory for marketers](for-marketers.md)
- [AI memory for teams](for-teams.md)
- [Share memory between ChatGPT and Claude](share-memory-between-chatgpt-and-claude.md)
- [Cursor](../the-plurality-mcp-server/connect-your-agents-via-mcp/cursor.md)
- [Claude Code](../the-plurality-mcp-server/connect-your-agents-via-mcp/claude-code.md)
- [ChatGPT](../the-plurality-mcp-server/connect-your-agents-via-mcp/chatgpt.md)
- [Claude Desktop/Web](../the-plurality-mcp-server/connect-your-agents-via-mcp/claude-desktop-web.md)
- [Lovable](../the-plurality-mcp-server/connect-your-agents-via-mcp/lovable.md)
