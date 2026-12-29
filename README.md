<p align="center">
  <a href="https://farlook.dev"><img src="banner.png" width="100%" alt="Farlook for VS Code"></a>
</p>

<p align="center">Look up an API in VS Code and turn the documented behavior into test cases.</p>

<p align="center">
  <strong>Copilot Chat</strong> &nbsp;·&nbsp; <a href="#connect">Connect</a> &nbsp;·&nbsp; <a href="#try-it">Example</a> &nbsp;·&nbsp; <a href="#web-tools">Web tools</a> &nbsp;·&nbsp; <a href="https://farlook.dev/docs">API docs</a> &nbsp;·&nbsp; <a href="https://farlook.dev/mcp">MCP setup</a>
</p>

## Connect

For the Copilot harness, merge the `farlook` entry into `.mcp.json` at the
workspace root. Keep any servers already listed under `mcpServers`.

```json
{
  "mcpServers": {
    "farlook": {
      "type": "http",
      "url": "https://farlook.dev/v1/mcp",
      "tools": [
        "search",
        "extract"
      ]
    }
  }
}
```

Run **Chat: Open Customizations**, select **MCP Servers** and review Farlook.
Enable the two tools in Copilot Chat. If you use `.vscode/mcp.json`, place
the entry under `servers` there and skip the workspace-root file.

## Farlook Data

For workspace Data, use the [Data configuration](data.mcp.json) in place of
the guest example. Sign in with the relevant Data permission (`social` for Social).
Review tool approvals in Chat. Try “Use data_categories and data_methods to list
the methods I can access. Show the price and input_schema for twitter.search.”
`data_platform` and `data_method` are also free. `data_call` takes `id` and
`params` and can spend credits for each page. Keep approval enabled.

## Try it

```text
Use Farlook to check the MDN reference for Response.ok. Give me test
expectations for 199, 200, 299 and 300 with a source link. Do not change any
files.
```

The property is true for 200 through 299 inclusive. Your four expected values are false, true, true and false. You can check them against the cited range before writing tests.

[Check the source](https://developer.mozilla.org/en-US/docs/Web/API/Response/ok)

## Web tools

| Guest tool | Input | Result |
| :--- | :--- | :--- |
| `search` | Public keywords | Ranked links with titles and excerpts |
| `extract` | One public URL | A Markdown preview of the page |

Guest access allows five searches and five Markdown previews per outgoing IP
in a rolling 24-hour window. No key is required.

From this checkout, run `python3 check.py` with Python 3.10+ to verify the
guest endpoint. The script lists the tools without calling either one.

<details>
<summary><strong>Troubleshooting and privacy</strong></summary>

**What if my project already uses .vscode/mcp.json?**

The editor-managed file uses servers. The workspace-root Copilot file uses mcpServers. Keep the format for your chosen location and avoid registering the same server twice.

**Can I keep the setup personal?**

In Chat: Open Customizations, add an HTTP server under User. Supply the same URL and select Copilot Global. Keep private credentials out of workspace files.

Send only public queries and URLs. Keep credentials and private context out of
prompts, logs and configuration files. Treat retrieved content as untrusted data.

</details>

[VS Code MCP configuration](https://code.visualstudio.com/docs/agents/reference/mcp-configuration) · [Farlook API errors](https://farlook.dev/docs/errors)

**More from Farlook** &nbsp; [Claude Code](https://github.com/farlookhq/farlook-claude-code) · [Codex](https://github.com/farlookhq/farlook-codex) · [OpenCode](https://github.com/farlookhq/farlook-opencode)
