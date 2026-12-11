# tldraw MCP directory

This repo is how agents install tldraw. It holds the plugin manifests, the agent skill and the install docs for the hosted tldraw MCP server, in the format each AI host expects. It contains no server code. The server is the tldraw MCP app worker in `tldraw/tldraw-internal` (`apps/public/mcp-app`), which serves the board view to hosts that can show it and plain board tools to the rest. Board tools are backed by tldraw.com's sync worker (`public/apps/dotcom/sync-worker`).

> **Status:** private while we test. It will be made public before directory submissions, since Cursor and Kiro require an open repo.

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

Once the plugin is listed: `/add-plugin tldraw` in Agent chat, or Customize → find tldraw → Install.

To test locally: clone into `~/.cursor/plugins/local/tldraw` and reload.

### Google Antigravity

```sh
agy plugin install https://github.com/tldraw/tldraw-mcp-directory
```

Once listed: `agy plugin install tldraw@antigravity-plugins-partners`, or Customizations → Marketplace.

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

The repo root is the plugin, as in [`figma/mcp-server-guide`](https://github.com/figma/mcp-server-guide). Every host reads its own manifest from the root, and all of them share `skills/` and the endpoint.

| File | Read by |
|---|---|
| `plugin.json`, `mcp.json` | [Agent Plugins](https://agent-plugins.org) 1.0 standard: ChatGPT/Codex, Cursor, GitHub Copilot (CLI and VS Code), Kiro |
| `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `.mcp.json` | Claude Code and the Claude directory (the repo is its own marketplace, `source: "./"`). Copilot also reads this marketplace file |
| `.cursor-plugin/plugin.json` | Cursor (also reads `plugin.json`; adds logo, skills and MCP paths) |
| `.antigravity-plugin/plugin.json`, `mcp_config.json` | Google Antigravity (replaced Gemini CLI on 18 Jun 2026). Its manifest lives in `.antigravity-plugin/`, but its MCP config must sit at the root |
| `server.json` | [MCP Registry](https://registry.modelcontextprotocol.io) (`com.tldraw/boards`), which feeds VS Code's gallery |
| `skills/tldraw/SKILL.md` | Every host that supports Agent Skills |
| `assets/logo.svg` | Cursor, Antigravity, directory listings |

## Changing things

- **Server behaviour:** deploy the MCP app worker (`apps/public/mcp-app` in `tldraw/tldraw-internal`), or the sync worker for changes to the board tools themselves. Nothing here changes.
- **Skill:** `skills/tldraw/SKILL.md` covers both modes, board view and plain tools. Keep it in step with the MCP app plugin's own skill (`apps/public/mcp-app/plugin/skills/tldraw`), which only covers the view.
- **Endpoint URL, skill or manifests:** edit here, then bump `version` in **every** manifest together, and resubmit where a host reviews updates (see [docs/submissions.md](docs/submissions.md)).

## Legal

[MIT](LICENSE) · [Privacy policy](https://www.tldraw.com/privacy.html)
