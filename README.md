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

## Layout

The repo root is the plugin. Every host reads its own manifest from the root, and all of them share `skills/` and the endpoint.

| File | Read by |
|---|---|
| `plugin.json`, `mcp.json` | [Agent Plugins](https://agent-plugins.org) 1.0 standard: ChatGPT/Codex, Cursor, GitHub Copilot (CLI and VS Code), Kiro |
| `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `.mcp.json` | Claude Code and the Claude directory (the repo is its own marketplace, `source: "./"`). Copilot also reads this marketplace file |
| `.codex-plugin/plugin.json`, `.agents/plugins/marketplace.json`, `.mcp.json` | Codex and ChatGPT (the repo is its own marketplace) |
| `.cursor-plugin/plugin.json` | Cursor (also reads `plugin.json`; adds logo, skills and MCP paths) |
| `.antigravity-plugin/plugin.json`, `mcp_config.json` | Google Antigravity. Its manifest lives in `.antigravity-plugin/`, but its MCP config must sit at the root |
| `server.json` | [MCP Registry](https://registry.modelcontextprotocol.io) (`com.tldraw/boards`), which feeds VS Code's gallery |
| `skills/tldraw/SKILL.md` | Every host that supports Agent Skills |
| `assets/logo.svg` | Cursor, Antigravity, directory listings |

## Support and legal

Use these URLs in every host's listing. Set them in the manifest where the host has a field for them (`.codex-plugin/plugin.json` does), and in the host's submission form otherwise.

- Support: https://tldraw.notion.site/support
- Terms of service: https://tldraw.notion.site/terms-of-service
- Privacy policy: https://www.tldraw.com/privacy.html
- License: [MIT](LICENSE)
