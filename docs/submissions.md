# Directory submissions

Where tldraw is listed, how to submit, and what each directory needs. Checked against the providers' docs on **3 Dec 2026**. Re-check before submitting, because these change often.

| Host | Where to submit | Status |
|---|---|---|
| Claude (connector + plugin, incl. `claude-plugins-official`) | https://claude.ai/directory/manage | ☐ not submitted |
| ChatGPT / Codex | https://platform.openai.com/plugins | ☐ not submitted |
| Cursor | https://cursor.com/marketplace/publish | ☐ not submitted |
| Google Antigravity | unknown: no official docs found | ☐ |
| GitHub Copilot | unknown: Figma is listed via awesome-copilot | ☐ |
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
- No official plugin docs were found. `.antigravity-plugin/` copies the shape Figma ships (`serverUrl` in `mcp_config.json`). **Verify before submitting.**

## GitHub Copilot

- `.github/plugin/plugin.json` copies the shape Figma ships. No GitHub docs were reached. **Verify before submitting.**

## Kiro

- Kiro reads the root `plugin.json` + `mcp.json` + `skills/` (Agent Plugins). `POWER.md` is the legacy format.
- The repo must be public. The form asks for type (Power), name, email, a 3–4 word use case and the GitHub URL.

## MCP Registry

- `server.json` → `mcp-publisher validate && mcp-publisher publish`.
- The `com.tldraw/*` namespace needs domain proof. Either an `MCPv1` TXT record at the `tldraw.com` apex (`mcp-publisher login dns --domain tldraw.com --private-key …`), or `/.well-known/mcp-registry-auth` served with no redirects.
- The description is capped at 100 characters. The name matches the live server card (`com.tldraw/boards`).
- Docs: https://modelcontextprotocol.io/registry/quickstart , https://modelcontextprotocol.io/registry/authentication

## Open questions

- Canonical URL: `https://mcp.tldraw.com/mcp` or `https://www.tldraw.com/api/app/mcp`? Both are live. This repo uses the first.
- Existing listings (the MCP App in Cursor, Claude and the MCP Registry; the Codex plugin in ChatGPT): update them in place, or replace them? See the migration plan on the MCP Ouroboros board.
- License for this repo before it goes public. The Claude directory refuses a plugin without a LICENSE file or a `license` field.
- Privacy policy URL for `privacyPolicyUrl` (the Claude directory warns without one). The only link found in the dotcom client is a Notion page.
