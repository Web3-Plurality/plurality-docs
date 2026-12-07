---
description: "Share one AI Context Flow memory bucket with your teammates so everyone works from the same brief, in ChatGPT, Claude, Cursor, or any connected MCP tool."
---

# AI memory for teams: one shared context, every teammate's tools

> **TL;DR** AI Context Flow lets a team keep one memory bucket as the shared brief, give teammates access to that bucket, and use the same context in ChatGPT, Claude, Cursor, and other connected tools instead of forwarding documents and re-pasting prompts.

To create a share link step by step, see [Share a memory bucket](../how-to/share-a-memory-bucket.md).

## Why do teammates get different answers from the same AI?

Each person prompts differently and keeps their own copy of the brief. Built-in memory in a single assistant also stays inside that assistant, so a decision captured in Claude is not in a teammate's ChatGPT or Cursor session.

The product FAQ says teams "share one source of context instead of copying prompts around," and that the same memory can work for teammates and for connected agents. Audience pages describe a single link that grants access to a bucket, with the ability to revoke it later, plus version history so you can see what changed and restore an earlier version.

## How do I share a bucket with my team?

1. Create the shared bucket in [Memory Studio](../ai-context-flow/memory-studio.md) and add the brief, decisions, and files the team should work from. See [Create a memory bucket](../how-to/create-a-memory-bucket.md).
2. Share that bucket with the people who need it. Follow [Share a memory bucket](../how-to/share-a-memory-bucket.md).
3. Each teammate signs in (when required) and connects the AI tools they actually use, through the [browser extension](../ai-context-flow/browser-extension.md) or the [MCP server](../the-plurality-mcp-server/README.md). Setup guides: [ChatGPT](../the-plurality-mcp-server/connect-your-agents-via-mcp/chatgpt.md), [Claude Desktop/Web](../the-plurality-mcp-server/connect-your-agents-via-mcp/claude-desktop-web.md), [Cursor](../the-plurality-mcp-server/connect-your-agents-via-mcp/cursor.md), [Claude Code](../the-plurality-mcp-server/connect-your-agents-via-mcp/claude-code.md), and the [full client list](../the-plurality-mcp-server/connect-your-agents-via-mcp/README.md).
4. Agree which bucket is the source of truth for the project, and [choose what each AI or person can access](../how-to/choose-what-each-ai-can-access.md).
5. When someone leaves the project, revoke their access to that bucket.

{% hint style="warning" %}

**[verify] before you publish the sharing details.** The product FAQ says you can give teammates "viewer or editor" access, and that viewers do not need an account. The marketers and consultants pages also use the word "contributor." Confirm the exact permission names, what each permission can do, and whether viewers need an account. Confirm whether team sharing is included on the free plan (the product FAQ says it is).

{% endhint %}

## What does a week on a shared project bucket look like?

**Monday — write the brief once.** A lead adds the goals, constraints, and last week's decisions to the project bucket in Memory Studio, then shares the bucket with the working group.

**Tuesday — a teammate drafts in Claude.** They open a new Claude chat (extension or MCP) and ask: "Using the [project] bucket, draft an outline that follows the constraints we already agreed." They do not paste the brief again.

**Wednesday — someone else picks up in Cursor or ChatGPT.** A developer or writer in a different tool reads the same bucket. If Monday's outline or a decision was saved back to the bucket, it is available here too. See [Share memory between ChatGPT and Claude](share-memory-between-chatgpt-and-claude.md) and, for coding work, [AI memory for developers](for-developers.md).

**Friday — update the bucket, not a side doc.** Ask a connected tool to save the week's decisions back to the shared bucket, or edit them in Memory Studio. Audience pages describe version history and rollback if a write should be undone.

**When the project ends.** Revoke access for people who no longer need the bucket.

{% hint style="info" %}
**[verify]** The consultants page mentions export as Markdown for handover or records. Confirm export steps on [Export or delete your data](../how-to/export-or-delete-your-data.md) before linking this as a standard offboarding step.
{% endhint %}

## Frequently asked questions

### Can each person use a different AI tool?

Yes, if each tool is connected to the same Plurality memory (extension or MCP). The MCP server exposes the same buckets to any connected client, bounded by the permissions you set. See [The Plurality MCP Server](../the-plurality-mcp-server/README.md) and [permissions and privacy](../concepts/permissions-and-privacy.md).

### What is the difference between this page and "share a memory bucket"?

This page is the team use case: when to use a shared bucket, how a week of work looks, and what to watch out for. [Share a memory bucket](../how-to/share-a-memory-bucket.md) is the step-by-step task for creating and revoking a share link.

### Can we keep some buckets private to one person?

You can have many buckets and decide what is shared.

{% hint style="warning" %}
**[verify]** Confirm how default visibility works (private until shared, or similar) in the current Memory Studio UI before stating the default in docs.
{% endhint %}

See [Memory buckets](../concepts/memory-buckets.md).

### Can our agents use the same shared bucket?

The product FAQ says the same memory can work for teammates, automations, and multi-agent setups. For that pattern, see [AI memory for AI workflows](for-ai-workflows.md). The workflows page states that AI Context Flow stores and serves context and does not post, send, or pay on its own; approvals for those actions belong in your agent or task tools.

### Is client or brand work any different?

The sharing model is the same. For one bucket per client, see [AI memory for consultants](for-consultants.md) and [AI memory for agencies](for-agencies.md). For one bucket per brand, see [AI memory for marketers](for-marketers.md).

## Related

- [Share a memory bucket](../how-to/share-a-memory-bucket.md)
- [Choose what each AI can access](../how-to/choose-what-each-ai-can-access.md)
- [Permissions and privacy](../concepts/permissions-and-privacy.md)
- [Memory Studio](../ai-context-flow/memory-studio.md)
- [Connect your agents via MCP](../the-plurality-mcp-server/connect-your-agents-via-mcp/README.md)
- [Share memory between ChatGPT and Claude](share-memory-between-chatgpt-and-claude.md)
- [AI memory for agencies](for-agencies.md)
- [AI memory for AI workflows](for-ai-workflows.md)
