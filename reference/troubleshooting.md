---
description: 'Fix AI Context Flow MCP connection problems in ChatGPT, Claude, Claude Code, Cursor, Windsurf, Copilot, LM Studio, OpenClaw and other clients.'
---

# AI Context Flow MCP Troubleshooting

> **TL;DR** Most problems come from three things: the client was not fully restarted, the server URL is not exactly `https://app.plurality.network/mcp` (no trailing slash), or authentication did not finish. If OAuth does not work in your client, use a [Personal Access Token](../how-to/create-a-personal-access-token.md).

## What should I check first?

1. **Restart fully.** Quit the app and reopen it, not just close the window.
2. **Check the URL.** `https://app.plurality.network/mcp`, with no trailing slash or extra characters.
3. **Check authentication.** Look in the client's logs for OAuth errors, or switch to a PAT.
4. **Run the check.** Ask _"What's in my Plurality memory?"_ and see [Verify your MCP connection](../how-to/verify-your-mcp-connection.md).

## Why doesn't my AI use my memory?

Over MCP, the AI decides when to read or save memory. Ask explicitly, for example _"Search my Plurality memory for..."_. In the browser extension, select the right bucket and press **Optimize**.

## ChatGPT

Full guide: [ChatGPT](../the-plurality-mcp-server/connect-your-agents-via-mcp/chatgpt.md)

**"Add app" doesn't appear in settings.** You're probably on a Free plan, or Developer Mode hasn't been enabled by your workspace admin (Team/Enterprise).

**OAuth login window won't open.** Disable any browser pop-up blockers and try again.

**Connector shows "Disconnected" after authentication.** Sign out of the connector and re-add it. Confirm the URL is exactly `https://app.plurality.network/mcp` with no trailing slash.

## Claude Desktop/Web

Full guide: [Claude Desktop/Web](../the-plurality-mcp-server/connect-your-agents-via-mcp/claude-desktop-web.md)

**Tools don't appear after adding the connector.** Fully quit Claude (don't just close the window) and reopen.

**Free plan: `mcp-remote` errors with "Connection closed."** On Windows, use the `cmd /c` wrapper shown above.

**Free plan: `npx` not found.** Install [Node.js](https://nodejs.org). The `mcp-remote` bridge requires it.

**OAuth completes but tools still missing.** Check the URL in your config: no trailing slash, no extra characters should be there.

## Claude Code

Full guide: [Claude Code](../the-plurality-mcp-server/connect-your-agents-via-mcp/claude-code.md)

**`claude: command not found`.** Make sure Claude Code is installed and on your `$PATH`.

**`/mcp` shows the server but no tools.** OAuth may not have completed. Run `/mcp` again and follow the browser prompt.

**Need to disconnect.** Run `claude mcp remove plurality-memory`.

## Cursor

Full guide: [Cursor](../the-plurality-mcp-server/connect-your-agents-via-mcp/cursor.md)

**Server shows red / inactive in Settings → MCP.** Check the JSON. Most issues are typos or missing commas. Confirm the URL is exactly `https://app.plurality.network/mcp`.

**OAuth never opens.** Try sending a chat message. Cursor triggers OAuth lazily on first tool call.

**Tools work in one project but not another.** You added project-level config in one and not the other. Move the config to `~/.cursor/mcp.json` for global access.

## Windsurf

Full guide: [Windsurf](../the-plurality-mcp-server/connect-your-agents-via-mcp/windsurf.md)

**Tools missing in Cascade.** Confirm the JSON key is `serverUrl` (not `url`). Windsurf is picky about this.

**OAuth completes but no response.** Restart Windsurf fully and try again.

**Personal Access Token was correct.** Make sure the header name is exactly _Authorization_ and the value is _Bearer \<your access token starting with plur\_pat\_>_

## LM Studio

Full guide: [LM Studio](../the-plurality-mcp-server/connect-your-agents-via-mcp/lm-studio.md)

**Model doesn't call tools even when enabled.** This is a model capability issue, not a connection issue. Some smaller models don't reliably call tools. Try Mistral, Llama 3.1+, or Qwen 2.5.

**Tools fail with timeout.** Local models can be slow on tool calls. Increase the request timeout in LM Studio's developer settings.

## Lovable

Full guide: [Lovable](../the-plurality-mcp-server/connect-your-agents-via-mcp/lovable.md)

**MCP option missing in Connectors.** You're on a Free plan. MCP requires a paid plan.

**OAuth completes but Lovable doesn't see the tools.** Refresh the project page after authentication.

## TypingMind

Full guide: [TypingMind](../the-plurality-mcp-server/connect-your-agents-via-mcp/typingmind.md)

**Error in authentication.** Make sure you are using the correct access token

**Can't see the headers while making connection.** Make sure you click on advanced settings so the dropdown gets expanded, and then you turn on the Custom HTTP headers option.

## OpenClaw

Full guide: [OpenClaw](../the-plurality-mcp-server/connect-your-agents-via-mcp/openclaw.md)

**OpenClaw doesn't see the Plurality tools after restart.** Confirm the JSON is valid (a missing comma will silently disable the entry). Check the URL is exactly `https://app.plurality.network/mcp` with no trailing slash.

**`401 Unauthorized` on every call.** Either the PAT expired or the PAT is invalid.Regenerate the token in your memory studio and update the environment variable.

**Tools call slowly or time out.** Semantic search on large buckets can exceed default timeouts. Increase the timeout settings in `openclaw.json`.

## Other MCP clients

Full guide: [Other MCP clients](../the-plurality-mcp-server/connect-your-agents-via-mcp/other-mcp-clients.md)

**Client doesn't support OAuth DCR.** Use a Personal Access Token instead.

**Connection fails before authentication.** Confirm the URL is `https://app.plurality.network/mcp` exactly: no trailing slash, no extra characters.

**Tools list is empty after connection.** Authentication likely didn't complete. Check the client's logs for OAuth errors, or fall back to PAT auth.

**Need to test the connection without a client?** Use [`mcp-cli`](https://www.npmjs.com/package/mcp-cli) or any MCP debugger to hit the endpoint directly.

## Still stuck?

Ask on [Discord](https://discord.com/invite/Mb6ZDgGjcP).

## Related

* [Supported AI clients](supported-ai-clients.md)
* [MCP tools reference](mcp-tools.md)
