---
description: "Keep one memory bucket for your notes, course materials, and how you like to learn, then reuse it in ChatGPT, Claude, and other AI tools through AI Context Flow."
---

# AI memory for students: notes and course materials in every chat

> **TL;DR** AI Context Flow lets you store notes, course materials, and how you like to learn in a memory bucket, then reuse that context in ChatGPT, Claude, and other connected AI tools so each new chat can start from what you already know.

## Why does every study chat start from zero?

Course context lives in lecture notes, PDFs, and past chats. A new conversation in ChatGPT or Claude does not automatically have that material, so you re-paste the syllabus, the reading, or how you prefer explanations.

AI Context Flow is built to capture context, organize it into [memory buckets](../overview/architecture-at-a-glance.md), and connect those buckets to the AI tools you already use. You can keep separate buckets (for example one per course or subject) so context stays organized instead of mixed together.

## How do I set this up?

1. Create an account and open [Memory Studio](../ai-context-flow/memory-studio.md) (the dashboard at [app.plurality.network](https://app.plurality.network)).
2. [Create a memory bucket](../how-to/create-a-memory-bucket.md) for a course or subject. Add notes, and upload files or paste text into that bucket.
3. Connect the AI tools you study with:
   - Use the [browser extension](../ai-context-flow/browser-extension.md) inside web assistants. The [supported platforms](https://plurality.network/ai-context-flow/platforms/) page lists ChatGPT, Claude, Gemini, Perplexity, and Grok, and states that the extension works in Chrome, Edge, and Brave (not Firefox or Safari). On Firefox or Safari you can still use Memory Studio in the browser, or connect tools through the MCP server.
   - Or connect the [Plurality MCP server](../the-plurality-mcp-server/README.md) at `https://app.plurality.network/mcp` and sign in. See the [ChatGPT](../the-plurality-mcp-server/connect-your-agents-via-mcp/chatgpt.md) and [Claude Desktop/Web](../the-plurality-mcp-server/connect-your-agents-via-mcp/claude-desktop-web.md) guides, or the [client list](../the-plurality-mcp-server/connect-your-agents-via-mcp/README.md).
4. [Verify the connection](../how-to/verify-your-mcp-connection.md) if you used MCP, then start a new chat and ask with the course bucket in mind.

If you are new to the product, the [Quickstart](../overview/quickstart.md) walks through creating a bucket and connecting a tool.

## What does a week of studying with one course bucket look like?

This walkthrough uses only capture, organize, and reuse. It does not assume a school or LMS integration (none is documented).

**Add the source material.** In Memory Studio, put this week's readings, lecture notes, and a short note about how you like things explained (for example: "use simple examples first, then the formal definition") into the course bucket. The product describes uploading files, pasting notes, and capturing context from the browser.

**Study a webpage or PDF in the browser.** With the [extension](../ai-context-flow/browser-extension.md) installed, open the reading in Chrome, Edge, or Brave. The product page describes a sidebar that can ask about the page you are on and save what matters back to your memory.

{% hint style="warning" %}
**[verify]** The product page also says you can switch between "30+ models" in that sidebar. Confirm the current model list and whether this is available on every plan before stating a number in the published docs.
{% endhint %}

**Quiz yourself in a new chat.** In ChatGPT or Claude, ask: "Using my [course name] bucket, quiz me on this week's readings. Start with a simple example, then the formal definition." If you are on MCP, the agent can search or read the bucket. If you are on the extension, insert or attach the saved context as the extension UI allows, then [optimize the prompt](../user-guides.md) before you send it.

**Save what you learned.** At the end of the session, save a short summary of what clicked and what is still unclear back to the same bucket (in Memory Studio, or by asking a connected MCP client to save it). The next chat can start from that summary instead of from a blank page.

**Keep courses apart.** Use a different bucket for each course so a literature essay draft and a statistics formula sheet are not in the same context. See [memory buckets](../concepts/memory-buckets.md) and [permissions](../concepts/permissions-and-privacy.md).

## Frequently asked questions

### Can I use this with ChatGPT and Claude?

Yes. Connect them through the [browser extension](../ai-context-flow/browser-extension.md) (on supported browsers) or through the [MCP server](../the-plurality-mcp-server/README.md). Context saved in one connected tool is available to the others once both are connected to the same buckets. See [Share memory between ChatGPT and Claude](share-memory-between-chatgpt-and-claude.md).

### Does the extension work in Firefox or Safari?

The [supported platforms](https://plurality.network/ai-context-flow/platforms/) page says the extension works in Google Chrome, Microsoft Edge, and Brave, and that Firefox and Safari are not supported. On those browsers you can use Memory Studio or connect tools through the MCP server.

### Can I share a course bucket with a study group?

{% hint style="warning" %}
**[verify]** The product FAQ and audience pages describe sharing a bucket with viewer or editor (sometimes "contributor") access through a single link, with revoke at any time, and the product FAQ says viewers do not need an account. Confirm the current permission names and whether this is appropriate for a study group before publishing this as a student workflow. Task steps will live on [Share a memory bucket](../how-to/share-a-memory-bucket.md). The broader team pattern is on [AI memory for teams](for-teams.md).
{% endhint %}

### Is there a student discount or a free plan?

{% hint style="warning" %}
**[verify]** Do not publish pricing or a student discount here until the team confirms it. The product page describes a free plan and a trial; treat those figures as marketing copy until they are checked against the shipped product and restated in the docs FAQ.
{% endhint %}

### Will my notes be used to train AI models?

{% hint style="warning" %}
**[verify]** Audience pages state that AI Context Flow does not sell your data or use it to train AI models. Confirm this wording with the team (and against the privacy policy) before repeating it as a docs fact.
{% endhint %}

## Related

- [Quickstart](../overview/quickstart.md)
- [AI Context Flow](../user-guides.md)
- [Browser extension](../ai-context-flow/browser-extension.md)
- [Memory Studio](../ai-context-flow/memory-studio.md)
- [Connect your agents via MCP](../the-plurality-mcp-server/connect-your-agents-via-mcp/README.md)
- [Share memory between ChatGPT and Claude](share-memory-between-chatgpt-and-claude.md)
- [AI memory for teams](for-teams.md)
