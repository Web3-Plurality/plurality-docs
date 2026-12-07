---
description: 'AI Context Flow is one product with three parts: Memory Studio, the browser extension and the AI Context Flow MCP server. Capture context, organize it into memory buckets and share it with your AI tools and agents.'
icon: plug-circle-check
metaLinks:
  alternates:
    - https://app.gitbook.com/s/5fQAYcOwyn4lTcBwpkV4/user-guides
---

# AI Context Flow: Capture, Organize & Share Context with AI

> **TL;DR** AI Context Flow is the product that makes your context useful. It has three parts: Memory Studio, the browser extension and the AI Context Flow MCP server. Together they capture what you know and care about, organize it into memory buckets, let you control what gets shared, and give your AI tools and agents access to it.

### What it is

AI Context Flow is the application layer of the Open Context Layer. If memory buckets are the underlying primitive (encrypted, user-owned containers of context), then AI Context Flow is how you actually create, fill, and use them in everyday work.

### Three parts of AI Context Flow

* **Memory Studio:** The [dashboard](https://app.plurality.network/) where you can see your memory buckets, edit it, share them with friends, and more. Memory studio is your command center.
* **Browser Extension:**  The [chrome extension](https://chromewebstore.google.com/detail/ai-context-flow-use-your/cfegfckldnmbdnimjgfamhjnmjpcmgnf) that lets you capture information from any webpage, helps you optimize your prompts with the correct context, and gives you a sidebar that you can open on any website and cross reference the page's content with what you have stored in your memory.&#x20;

* **MCP Server:** The [AI Context Flow MCP server](the-plurality-mcp-server/README.md) that gives Claude, ChatGPT, Cursor and any MCP-compatible tool or agent live access to your memory buckets, so they can read and save context on their own.

Read more: [Memory Studio](ai-context-flow/memory-studio.md) · [Browser extension](ai-context-flow/browser-extension.md) · [MCP server](the-plurality-mcp-server/README.md)

Together, these three parts are what we call "AI Context Flow". Everything routes through Memory Studio, and the extension and the MCP server are two ways to connect it to your tools.\
\
See the video below to see what AI Context Flow offers.

{% embed url="https://www.youtube.com/watch?v=VO7Ro1uFiVQ" %}

### What it does

AI Context Flow handles four jobs.

#### 1. Capture

Pull context in from the places it already lives: past or new AI chats, documents, notes, webpage highlights, etc. You don't have to manually type out who you are or what you're working on; AI Context Flow ingests, deduplicates, and structures it.

#### 2. Organize

Sort what you've captured into the right memory bucket. You might have one bucket for work, one for a side project, one for personal life. AI Context Flow lets you put things where they belong, and you decide what stays, what moves, and what gets deleted.

#### 3. Permission

Share buckets with other people per bucket, with viewer or contributor access. Each connected AI agent can reach all of your buckets, plus buckets shared with you; per-bucket permissions for agents are in development.

#### 4. Connect

Connect your buckets to AI agents through the **AI Context Flow MCP server**. Once an agent is connected, it can read your context the moment it needs to. No more pasting your background into every new conversation or session.

### Why this matters

Today, you re-explain yourself to every AI tool. _I work in product design. I'm building a B2B app. My team uses Linear. I prefer concise answers._ Every chat. Every tool. Every time.

AI Context Flow ends that. You set up your context once. Your agents know it. And because the data lives in _your_ memory buckets (not in OpenAI's, not in Anthropic's, not in Gemini's), you can take it with you when you switch tools.

### Which browsers and AI websites does it support?

The browser extension works in **Chrome, Edge and Brave** (not Firefox or Safari) and enhances prompts on **ChatGPT, Claude, Gemini, Perplexity and Grok**. You can capture context from any website. Memory Studio runs in any modern browser, and the MCP server works in desktop apps, IDEs and terminals with no extension. See [Supported AI clients](reference/supported-ai-clients.md).

### Should I use the extension or the MCP server?

Use **MCP** wherever your AI tool supports it, so the AI pulls in the right context automatically when it needs it. Use the **extension** to save snippets from the web, export web chats, optimize a prompt in one click, or when you do not want context added automatically. Both use the same memory buckets.

### Frequently asked questions

#### Is the MCP server part of AI Context Flow?

Yes. The AI Context Flow MCP server is one of the three parts of AI Context Flow, together with Memory Studio and the browser extension. All three use the same memory buckets.

#### How is it different from ChatGPT's memory?

Built-in memory works in one product. AI Context Flow keeps one memory that every tool shares. See [Plurality vs built-in AI memory](concepts/plurality-vs-built-in-ai-memory.md).

#### Who is it for?

See [Use cases](use-cases/README.md) for developers, marketers, consultants, agencies, teams, founders, students and AI workflows.

### What's next

* [Connect your first AI agent](overview/quickstart.md): five-minute setup
* [The AI Context Flow MCP server](the-plurality-mcp-server/): connect your memory to any MCP-compatible tool
* [Use cases](use-cases/README.md): how different roles use AI Context Flow
* [FAQ](faq.md)
