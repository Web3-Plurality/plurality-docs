---
description: 'Check that ChatGPT, Claude, Cursor or any MCP client is connected to Plurality: ask for your memory buckets and confirm get_user_memory_buckets runs.'
---

# How to Verify Your AI Context Flow MCP Connection

> **TL;DR** In a new chat, ask _"What's in my Plurality memory?"_. If the assistant calls the `get_user_memory_buckets` tool and lists your buckets, you are connected.

## How do I check the connection?

1. Start a **new** chat or session in your AI tool, after a full restart if you just edited a config file.
2. Ask: _"What's in my Plurality memory?"_
3. Confirm the assistant calls `get_user_memory_buckets` and returns your bucket names.
4. Optional: test a write with _"Save a note to my Work bucket: test from <tool name>."_ and check it appears in [Memory Studio](https://app.plurality.network).

## What should I check if it fails?

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Tools do not appear | Client not restarted | Fully quit and reopen the app |
| Connection fails before sign-in | Wrong URL | Use `https://app.plurality.network/mcp` exactly, no trailing slash |
| Tools list is empty after connecting | Authentication did not complete | Check client logs for OAuth errors, or use a [PAT](create-a-personal-access-token.md) |
| Client does not support OAuth DCR | Client limitation | Use a Personal Access Token |
| Agent ignores memory | The AI decides when to call tools | Ask explicitly, for example _"Search my Plurality memory for..."_ |

To test without a client, use [`mcp-cli`](https://www.npmjs.com/package/mcp-cli) or any MCP debugger against the endpoint.

## Related

* [Troubleshooting](../reference/troubleshooting.md)
* [MCP tools reference](../reference/mcp-tools.md)
* [Connect your agents via MCP](../the-plurality-mcp-server/connect-your-agents-via-mcp/README.md)
