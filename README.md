# tldraw MCP directory

Connect your AI agent to your tldraw.com boards. In chats that can show interactive views, your agent opens a board in the thread and draws on it live. In a terminal or CLI, it reads and edits the board you have open in your browser.

This repo holds the plugin manifests, the agent skill and install instructions for the hosted tldraw MCP server, in the format each AI host expects.

**MCP endpoint:** `https://mcp.tldraw.com/mcp` (streamable HTTP, OAuth 2.1 through tldraw.com sign-in)

## Install

### Claude Code

```sh
claude plugin marketplace add tldraw/tldraw-mcp-directory
claude plugin install tldraw@tldraw
```

### Claude (desktop and web)

Settings → Connectors → Add custom connector → `https://mcp.tldraw.com/mcp`

### ChatGPT / Codex

```sh
codex plugin marketplace add tldraw/tldraw-mcp-directory
```

In ChatGPT: Plugins → + → Add custom MCP server → `https://mcp.tldraw.com/mcp`

### Cursor

Clone this repo into `~/.cursor/plugins/local/tldraw` and reload Cursor.

### Google Antigravity

```sh
agy plugin install https://github.com/tldraw/tldraw-mcp-directory
```

### GitHub Copilot (CLI and VS Code)

```sh
copilot plugin install tldraw/tldraw-mcp-directory
```

In VS Code: run "Chat: Install Plugin from Source" and enter `tldraw/tldraw-mcp-directory`. Plugins installed by the CLI also show up in VS Code.

### Kiro

Powers panel → Add Custom Power → Import from GitHub → `https://github.com/tldraw/tldraw-mcp-directory`

### Any other MCP client

```json
{ "mcpServers": { "tldraw": { "type": "http", "url": "https://mcp.tldraw.com/mcp" } } }
```

## Legal

[MIT](LICENSE) · [Privacy policy](https://www.tldraw.com/privacy.html)
