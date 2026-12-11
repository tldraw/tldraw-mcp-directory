# Directory submissions

Where tldraw is listed, how to submit, and what each directory needs. Checked against the providers' docs on **3 Dec 2026**. Re-check before submitting, because these change often.

| Host | Where to submit | Status |
|---|---|---|
| Claude (connector + plugin, incl. `claude-plugins-official`) | https://claude.ai/directory/manage | ☐ not submitted |
| ChatGPT / Codex | https://platform.openai.com/plugins | ☐ not submitted |
| Cursor | https://cursor.com/marketplace/publish | ☐ not submitted |
| Google Antigravity | [Partner intake form](https://forms.gle/2EX5RFYPoJe1UgxR9) | ☐ not submitted |
| GitHub Copilot | [awesome-copilot](https://github.com/github/awesome-copilot) "external plugin" issue form | ☐ not submitted |
| Kiro | https://kiro.dev/registry/submit/ | ☐ not submitted |
| MCP Registry (VS Code gallery) | `mcp-publisher publish` | ☐ not published |

## Claude

- One portal covers the remote MCP **connector** and the **plugin**. It is also the only way into `claude-plugins-official`: PRs to that repo aren't monitored.
- Needs a paid claude.ai plan. On Team/Enterprise, an Owner must submit.
- Plugin names starting `claude-`, `anthropic-` or `cc-plugin-` are rejected.
- Before submitting: `claude plugin validate --strict .`
- Docs: https://code.claude.com/docs/en/plugins/publish , https://github.com/anthropics/claude-plugins-official

## ChatGPT / Codex

- Upload a plugin ZIP at platform.openai.com/plugins. The uploader needs org owner or Apps Management Write, and the org must be verified.
- Needs exactly one public HTTPS remote MCP server, submitted "With MCP".
- Domain proof at `/.well-known/openai-apps-challenge` on the MCP domain.
- 5 positive and 3 negative review test cases, plus a demo video URL.
- **Not allowed in public submissions today:** `apps` / `.app.json` (a registered app ID mapping) and lifecycle hooks. Keep those out of this repo.
- Flow: automated checks → review → publish.
- Docs: https://developers.openai.com/plugins/deploy/submission , https://learn.chatgpt.com/docs/plugins

## Cursor

- Cursor's docs now redirect to `docs.grok.com/build/agents-window/…` ("Grok Build"). The marketplace and publish pages are still on cursor.com.
- Requirements: valid manifest, unique kebab-case name, description, README, a committed logo referenced by relative path, local testing done, and an **open-source repo**. Every plugin is reviewed by hand.
- OAuth: no `auth` block means dynamic client registration with PKCE. For a static client, register `https://www.cursor.com/agents/mcp/oauth/callback` and `http://localhost:8787/callback`.
- `mcp.json` path variables: Cursor expands `${CURSOR_PLUGIN_ROOT}`, not the spec's `${PLUGIN_ROOT}`. We don't use any.
- Docs: https://docs.grok.com/build/agents-window/plugins , https://docs.grok.com/build/agents-window/reference/plugins

## Google Antigravity

- Antigravity CLI replaced Gemini CLI for unpaid-tier and Google One users on 18 Jun 2026, so this repo ships no `gemini-extension.json`.
- The manifest is `.antigravity-plugin/plugin.json` (schema `https://antigravity.google/schemas/v1/plugin.json`). It's closed: there are **no** `mcpServers` or `category` fields, despite what Figma's copy has.
- MCP servers go only in `mcp_config.json` at the **plugin root**. Antigravity ignores `.mcp.json` and `mcp.json`. Server keys run as `tldraw_tldraw`.
- Listing requirements: `agy plugin validate --strict` passes with no unresolved warnings on Antigravity's own files. Warnings about other hosts' files are expected and don't block packaging. The manifest needs `name`, `displayName`, `description`, `version`, `logo`, `suggestedPrompts` and `author`, plus a README and a bundled logo.
- Submit through the partner intake form. Listings appear in `antigravity-plugins-partners` (Marketplace launched 29 Oct 2026).
- **OAuth:** Clerk advertises CIMD (`client_id_metadata_document_supported: true`) and has no DCR endpoint.
  - Local app, CLI and IDE (2.6.0 or later) use CIMD. Antigravity's CIMD client may need allowing in Clerk if pre-registered clients are enforced.
  - **Remote Agents** don't use CIMD. They need either DCR or a pre-registered public client: put `oauth.clientId` in `mcp_config.json` and register `https://antigravity.google/oauth-callback` and `https://antigravity.google.com/oauth/callback`.
- Docs: https://antigravity.google/docs/build-plugins , https://antigravity.google/docs/mcp

## GitHub Copilot

- The Copilot CLI and VS Code read the root Agent Plugins `plugin.json` + `mcp.json` + `skills/`, and that takes precedence over `.github/plugin/plugin.json`. So this repo ships no Copilot-specific manifest.
- awesome-copilot is the default marketplace and can't be removed. To get listed from our own repo, file its "external plugin" issue form. It needs a **public** repo and a tag `ref` or full `sha`, so cut a git tag per release. Maintainers update `plugins/external.json`; don't PR it yourself.
- Docs: https://docs.github.com/en/copilot/reference/plugin-and-marketplace-reference , https://code.visualstudio.com/docs/agents/reference/agent-plugin-reference

## Kiro

- Kiro reads the root `plugin.json` + `mcp.json` + `skills/` (Agent Plugins). `POWER.md` is the legacy format.
- The repo must be public. The form asks for type (Power), name, email, a 3–4 word use case and the GitHub URL.

## MCP Registry

- `server.json` → `mcp-publisher validate && mcp-publisher publish`.
- The `com.tldraw/*` namespace needs domain proof. Either an `MCPv1` TXT record at the `tldraw.com` apex (`mcp-publisher login dns --domain tldraw.com --private-key …`), or `/.well-known/mcp-registry-auth` served with no redirects.
- The description is capped at 100 characters. The name matches the live server card (`com.tldraw/boards`).
- Docs: https://modelcontextprotocol.io/registry/quickstart , https://modelcontextprotocol.io/registry/authentication

## Decided

- Canonical URL: `https://mcp.tldraw.com/mcp`.
- License: MIT (`LICENSE`, plus `license` in every manifest).
- Privacy policy: https://www.tldraw.com/privacy.html (`privacyPolicyUrl` in `.claude-plugin/plugin.json`).

- Existing listings: once the MCP app serves `mcp.tldraw.com/mcp`, the ChatGPT app is registered again against that URL (a new app id in the MCP app plugin's `.app.json`). The old `/app` and `/codex-plugin` mounts and `codex-app*.tldraw.xyz` stay routed until their traffic reaches zero.
- Timing: keep this repo private and submit nowhere until `mcp.tldraw.com/mcp` is served by the MCP app. Until then it serves plain board tools only, with no board view.

## Open questions

- `codex plugin marketplace add tldraw/tldraw-mcp-directory`: this repo has no `.agents/plugins/marketplace.json` or `.codex-plugin/plugin.json`, which the MCP app plugin ships for Codex. Test the install before relying on the root `plugin.json`.
