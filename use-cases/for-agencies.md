---
description: "Run several client or brand memory buckets in AI Context Flow so each client's voice and brief stay separate, and your team can reuse that context in ChatGPT, Claude, and other connected tools."
---

# AI memory for agencies: one bucket per client, no mixed briefs

> **TL;DR** AI Context Flow lets an agency keep a separate memory bucket for each client or brand, share that bucket with the people who work on it, and reuse the same brief and voice in ChatGPT, Claude, and other connected tools without pasting a new brief into every chat.

## Why do client briefs leak into the wrong draft?

Agencies run several clients in parallel, often with more than one teammate and more than one AI tool. If everyone pastes a short summary into a fresh chat, or if a tool's built-in memory is one profile per account, details from client A can show up in client B's deliverable. The consultants page calls this out as the failure mode of built-in ChatGPT or Claude memory.

Separate [memory buckets](../concepts/memory-buckets.md) are the documented way to keep each client's context in its own container. You name the client or brand when you work, and the connected tool reads that bucket rather than a single mixed account memory.

## How do I set this up for several clients?

1. In [Memory Studio](../ai-context-flow/memory-studio.md), [create one memory bucket per client or brand](../how-to/create-a-memory-bucket.md). Add the brief, voice rules, approved claims, stakeholders, and files for that client only.
2. Connect the tools your account team uses, once, to the [Plurality MCP server](../the-plurality-mcp-server/README.md) (`https://app.plurality.network/mcp`) or via the [browser extension](../ai-context-flow/browser-extension.md). One connection can reach all of the buckets you have permission to use. Guides: [ChatGPT](../the-plurality-mcp-server/connect-your-agents-via-mcp/chatgpt.md), [Claude Desktop/Web](../the-plurality-mcp-server/connect-your-agents-via-mcp/claude-desktop-web.md), [Lovable](../the-plurality-mcp-server/connect-your-agents-via-mcp/lovable.md), and the [full client list](../the-plurality-mcp-server/connect-your-agents-via-mcp/README.md).
3. Share each client bucket only with the people on that account. See [Share a memory bucket](../how-to/share-a-memory-bucket.md) and [AI memory for teams](for-teams.md). Revoke access when a freelancer or teammate leaves the account.
4. In every chat, name the client or brand whose bucket should be used. Do not rely on a single built-in assistant memory across clients.

{% hint style="warning" %}

**[verify]** Confirm permission names (viewer, editor, contributor), whether viewers need an account, and export-as-Markdown for client handover. Those claims appear on the product and audience pages and are flagged on the teams and consultants docs pages until confirmed.

{% endhint %}

## What does a week across two client buckets look like?

**Kick off client A in Claude.** Open the client A bucket and draft agendas or a first concept using only that client's brief and voice. The consultants page uses this pattern for discovery; the marketers page uses it for on-brand long-form.

**Produce volume for client A in ChatGPT.** Switch tools, still pointing at the client A bucket, for variants, ads, or a first draft of a deck. See [Share memory between ChatGPT and Claude](share-memory-between-chatgpt-and-claude.md).

**Switch to client B without carrying A along.** Start a new chat and name the client B bucket. Because the briefs live in separate buckets, you are not pasting a new summary and hoping the previous client is forgotten. The consultants FAQ is the source for "your AI reads from the bucket you name rather than from one shared account memory."

**A teammate or freelancer joins one account only.** Share the client B bucket (not client A) with that person. They connect their own ChatGPT or Claude and work from the same current brief. When the engagement ends, revoke the link.

**Handover or archive.**

{% hint style="info" %}
**[verify]** The consultants page says you can download a client's context as Markdown for handover or records, and that you can restore an earlier version from version history. Confirm those steps, then point to [Export or delete your data](../how-to/export-or-delete-your-data.md).
{% endhint %}

If you also run agents (for example scheduled drafts), give each agent access only to the client buckets it should see, and keep a human approval step for anything that goes to a client. The workflows page states that AI Context Flow does not post, send, or pay on its own. See [AI memory for AI workflows](for-ai-workflows.md).

## Frequently asked questions

### Can one client's context leak into another client's work?

The consultants page states that each client gets its own bucket, and that your AI reads from the bucket you name rather than from one shared account memory. That is the intended control. Built-in ChatGPT or Claude memory is still a single profile per account if you leave it on and do not separate work into Plurality buckets; do not treat that built-in store as client-separated. See [Permissions and privacy](../concepts/permissions-and-privacy.md).

### Should I use one bucket per client or per brand?

Use whatever matches how you staff the work. The marketers page recommends one bucket per brand or client for voice, audience, and claims. The consultants page recommends one bucket per client for brief, stakeholders, and decisions. An agency that does both can keep one bucket per client and put voice rules in that same bucket, or split brand and account-strategy buckets if that is clearer for the team.

### How do I add a freelancer without giving them every client?

Share only the bucket for that account, then revoke it when the work ends. Details and open questions about permission labels are on [AI memory for teams](for-teams.md).

### Which AI tools can the account team connect?

Any tool listed in the [MCP client guides](../the-plurality-mcp-server/connect-your-agents-via-mcp/README.md), plus web assistants supported by the [browser extension](../ai-context-flow/browser-extension.md). The marketers and consultants pages list ChatGPT, Claude, and others; confirm any tool not yet in the docs client list against [supported platforms](https://plurality.network/ai-context-flow/platforms/) before adding it here.

### Is client data used to train AI models?

{% hint style="warning" %}
**[verify]** Audience pages state that AI Context Flow does not sell your data or use it to train AI models. Confirm this wording with the team and the privacy policy before publishing it as a docs fact.
{% endhint %}

## Related

- [AI memory for consultants](for-consultants.md)
- [AI memory for marketers](for-marketers.md)
- [AI memory for teams](for-teams.md)
- [Share a memory bucket](../how-to/share-a-memory-bucket.md)
- [Memory Studio](../ai-context-flow/memory-studio.md)
- [Connect your agents via MCP](../the-plurality-mcp-server/connect-your-agents-via-mcp/README.md)
- [Share memory between ChatGPT and Claude](share-memory-between-chatgpt-and-claude.md)
- [Permissions and privacy](../concepts/permissions-and-privacy.md)
