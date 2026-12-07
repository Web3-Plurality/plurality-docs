---
description: 'Connect LM Studio 0.3.5+ to the AI Context Flow MCP server with a Personal Access Token so local tool-calling models can read and save your context.'
---

# Use Plurality Memory with Local Models in LM Studio via MCP

> **TL;DR** LM Studio 0.3.5+ supports MCP, so locally-running models can call Plurality tools.

#### Prerequisites

* LM Studio **0.3.5 or later**
* A loaded model with tool calling capability (Mistral, Llama 3.1+, Qwen 2.5, or similar)
* Plurality access token from memory studio. Read [here](../#personal-access-token-api-key) how to create it. Personal Access Tokens need a paid AI Context Flow plan. See [AI Context Flow plans and pricing](https://plurality.network/ai-context-flow/).

#### Setup

1. Open LM Studio and navigate to the **Developer** tab.
   * If you don't see it, enable Developer Mode in **Settings → Advanced**.
2. Click on mcp.json and add the following json

<figure><img src="../../.gitbook/assets/image (7).png" alt="LM Studio Developer tab with mcp.json open for adding the AI Context Flow MCP server"><figcaption></figcaption></figure>

```json
{
  "mcpServers": {
    "plurality-memory": {
      "url": "https://app.plurality.network/mcp",
      "headers": {
        "Authorization": "Bearer <plur_pat_your-access-token>"
      }
    }
  }
}
```

3. Make sure require authentication is turned on in server settings.\
   ![LM Studio server settings with Require Authentication turned on](<../../.gitbook/assets/image (8).png>)
4. Open a new chat and load a model with tool calling capability. Then on the right side in the program tab, make sure you turn AI Context Flow MCP on.&#x20;

<figure><img src="../../.gitbook/assets/image (9).png" alt="LM Studio chat with the AI Context Flow MCP integration switched on in the Program tab"><figcaption></figcaption></figure>

5. Now chat to the model and it will call the AI Context Flow MCP tools where necessary.

#### Verify

Ask the model: _"Search my Plurality memory for \[something]."_

If the model invokes `search_memory` and returns results, you're connected.

#### Troubleshoot

**Model doesn't call tools even when enabled.** This is a model capability issue, not a connection issue. Some smaller models don't reliably call tools. Try Mistral, Llama 3.1+, or Qwen 2.5.

**Tools fail with timeout.** Local models can be slow on tool calls. Increase the request timeout in LM Studio's developer settings.

#### Example prompts

* _"What's in my Plurality memory?"_
* _"Search my notes bucket for the outline and expand section two."_

#### Limitations

* You need LM Studio 0.3.5 or later and a model with tool calling, such as Mistral, Llama 3.1+ or Qwen 2.5.
* LM Studio connects with a Personal Access Token.

#### Frequently asked questions

**Which memory buckets can LM Studio see?** All of your buckets, plus buckets shared with you. Name the bucket you want in your prompt. Per-bucket permissions for agents are in development. See [Choose what each AI can access](../../how-to/choose-what-each-ai-can-access.md).

**Will context saved here show up in my other AI tools?** Yes. Every connected tool reads and writes the same buckets, so a memory saved from LM Studio is available in ChatGPT, Claude, Cursor and the rest.

**Does my local model send my memory anywhere?** The model runs locally. It reads memory from the MCP server, and only when it needs it to answer.

#### Related

* [For developers](../../use-cases/for-developers.md)
* [Permissions and privacy](../../concepts/permissions-and-privacy.md)
* [Verify your MCP connection](../../how-to/verify-your-mcp-connection.md)
* [Troubleshooting](../../reference/troubleshooting.md)
