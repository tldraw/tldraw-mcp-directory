# tldraw MCP directory

Connect your AI agent to your tldraw.com boards. In chats that can show interactive views, your agent opens a board in the thread and draws on it live. In a terminal or CLI, it reads and edits the board you have open in your browser.

To add the tldraw MCP server to your AI tool, find it below and follow its steps.

**MCP endpoint:** `https://mcp.tldraw.com/mcp` (streamable HTTP, OAuth 2.1 through tldraw.com sign-in)

## Install

### Claude Code

```sh
claude plugin marketplace add tldraw/tldraw-mcp-directory
claude plugin install tldraw@tldraw
```

### Claude (desktop and web)

Settings → Connectors → Add custom connector → `https://mcp.tldraw.com/mcp`

### Codex (CLI and app)

```sh
codex plugin marketplace add tldraw/tldraw-mcp-directory
```

Then install the tldraw plugin from the marketplace.

### ChatGPT

Install the [tldraw plugin for ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6ab242dbeb5c8191ba5277534ef0c570?open_in_app).

To add the MCP server directly instead: Plugins → + → Add custom MCP server → `https://mcp.tldraw.com/mcp`

### Antigravity CLI

```sh
agy plugin install https://github.com/tldraw/tldraw-mcp-directory
```

### Antigravity desktop

Add this to `~/.gemini/config/mcp_config.json`:

```json
{ "mcpServers": { "tldraw": { "serverUrl": "https://mcp.tldraw.com/mcp" } } }
```

Then open Customizations, go to Installed, and authenticate tldraw.

### VS Code

Run "Chat: Install Plugin from Source" from the command palette and enter `tldraw/tldraw-mcp-directory`.

To add the MCP server directly instead:

```sh
code --add-mcp '{"name":"tldraw","type":"http","url":"https://mcp.tldraw.com/mcp"}'
```

VS Code asks you to sign in the first time it starts the server.

### GitHub Copilot CLI

```sh
copilot plugin install tldraw/tldraw-mcp-directory
```

Plugins installed by the CLI also show up in VS Code.

### Any other MCP client

```json
{ "mcpServers": { "tldraw": { "type": "http", "url": "https://mcp.tldraw.com/mcp" } } }
```

## Support and legal

[MIT](LICENSE) · [Support](https://tldraw.notion.site/support) · [Terms of service](https://tldraw.notion.site/terms-of-service) · [Privacy policy](https://www.tldraw.com/privacy.html)
