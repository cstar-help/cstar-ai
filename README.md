# cStar AI Plugin, Skills, and MCP Bundle

Official skills, guardrails, and MCP configuration for **[cStar](https://www.cstar.help)**. Built once on open **`SKILL.md`** and **MCP** standards so one bundle works across Google Antigravity, Claude Code, Cursor, Gemini CLI, OpenAI Codex, and `skills.sh`.

## What is cStar?

**[cStar](https://www.cstar.help)** is a calm, headless customer support platform for small teams (2 to 25 people) and new software businesses.

- **Two sides, one desk:** Your customers get a fast, calm Help Center, live chat widget, and clean `support@yourdomain.com` email replies. Your team gets a fun, game-inspired workspace (XP, 42 co-op bosses, Focus FM, and one-click Boring Mode when you want a plain desk).
- **Simple, locked pricing:** `$15/seat/month` flat, monthly only, one plan with every feature, zero add-ons, and a written price promise ("the price you join at is the price you keep").
- **Bring Your Own AI Key (BYOK, `$0` markup):** Connect OpenAI, Anthropic, Google Gemini, or OpenRouter directly with zero per-resolution AI fees, or run completely AI-free.
- **Headless and programmable:** Use the built-in desk out of the box, or embed live support into your own app with `@cstar.help/js`, `@cstar.help/react`, `@cstar.help/svelte`, `cstar.yaml` Support-as-Code, and this MCP server.

Try it right now with zero signup:

- **Paste your own website URL** for an instant Help Center + live chat preview: https://www.cstar.help/try
- **Play 8 live headless Support Worlds** (Tavern, Terminal TUI, Store Admin, Kanban, Split-Screen): https://www.cstar.help/worlds
- **Compare 12-month help desk bills** (including live BYOK AI costs): https://www.cstar.help/tools/cost-calculator

## What is inside this repo

### 4 Focused Skills (`skills/`)

1. **`cstar-setup`**: Install `@cstar.help/js`, `@cstar.help/react`, `@cstar.help/svelte`, or the chat widget, enforce `sk_` vs `pk_` key boundaries, and verify HMAC webhooks.
2. **`cstar-headless`**: Embed live support tickets inside your own admin panel (beside Stripe orders or billing) or build a custom Support World.
3. **`cstar-ops`**: Triage, search, reply to, and update tickets, check boss/XP status, test webhooks, and manage `cstar.yaml` Support-as-Code through `@cstar.help/cli` and MCP.
4. **`bold-kindness-replies`**: Free standalone skill (no cStar account needed) for drafting calm, clear, kind customer replies in hard moments.

### Built-in MCP Server (Hosted Remote OAuth 2.1 + Local `@cstar.help/cli`)

- **Protocol:** Dual-era **MCP 2.0 (`2026-07-28` stateless core)** and **MCP 1.x (`2025-11-25` through `2024-11-05`)** across both Hosted Streamable HTTP and local `stdio`.
- **Hosted Remote Streamable HTTP (1-click OAuth 2.1, zero local install):** Point Claude.ai Connectors, ChatGPT Apps, Claude Code, Cursor, VS Code, or Antigravity at `https://www.cstar.help/api/mcp`. cStar auto-discovers OAuth 2.1 (`PKCE S256`, RFC 9728 / 8414 / 7591 / 7009 + CIMD), lets you pick your workspace and **Read only** (`mcp:read`) vs. **Read and write** (`mcp:read mcp:write`) on sign-in, and lets you revoke access anytime in **Settings > Security** or **Settings > API Keys**.
- **Hosted Remote with API key (for CI and headless scripts):** You can still pass `Authorization: Bearer sk_test_...` (or `sk_live_...`) to `https://www.cstar.help/api/mcp`. API key connections start read-only by default; pass `?allow_writes=1` or `X-cStar-Allow-Writes: true` to unlock `cstar_create_ticket`, `cstar_reply_ticket`, `cstar_update_ticket`, and `cstar_create_article`.
- **Local stdio via CLI:** `npx -y @cstar.help/cli mcp-server --stdio` (24 tools + 10 markdown doc resources). `cstar_preview_site` works immediately with zero account or API key! Pass `--allow-writes` to enable `cstar_create_ticket`, `cstar_reply_ticket`, `cstar_update_ticket`, `cstar_create_article`, `cstar_create_community_post`, and `cstar_trigger_webhook`.
- Wraps all customer-authored text in `<untrusted_data>` blocks to guard against prompt injection.

## Quick Install

### 1-Click Remote MCP (Claude.ai, ChatGPT Apps, Claude Code, Cursor, VS Code, Antigravity)

Add `https://www.cstar.help/api/mcp` as a remote MCP server and sign in with cStar (no API key needed):

```bash
# Claude Code (triggers browser OAuth 2.1 automatically)
claude mcp add --transport http cstar https://www.cstar.help/api/mcp
```

For headless scripts or CI where you prefer a secret API key:

```bash
claude mcp add --transport http cstar https://www.cstar.help/api/mcp \
  --header "Authorization: Bearer $CSTAR_API_KEY"
```

### Any agent (`skills.sh` / Vercel Labs CLI)

```bash
npx skills add msjoshlopez/cstar-ai
```

### Claude Code Plugin

```bash
claude plugin marketplace add https://github.com/msjoshlopez/cstar-ai
claude plugin install cstar@cstar-marketplace
```

### Gemini CLI

```bash
gemini extensions install https://github.com/msjoshlopez/cstar-ai
```

### Google Antigravity

Search for **cStar Help Desk** in the Antigravity Marketplace, or install directly from this plugin directory (`plugin.json` + `skills/` + `mcp_config.json`).

### Local CLI stdio (Cursor / Claude Desktop / Any MCP Client)

Authenticate the CLI once locally (`~/.cstar/config.json`, `0600` permissions):

```bash
npx @cstar.help/cli login --api-key sk_test_your_key_here
```

Then add cStar to your MCP config (`claude_desktop_config.json` or `.cursor/mcp.json`):

```json
{
	"mcpServers": {
		"cstar": {
			"command": "npx",
			"args": ["-y", "@cstar.help/cli@0.12.2", "mcp-server", "--stdio"]
		}
	}
}
```

In clients that support env-var interpolation (such as Cursor), you can alternatively pass `"env": { "CSTAR_API_KEY": "${env:CSTAR_API_KEY}" }` instead of running `cstar login`.

## Links

- Instant URL live preview: https://www.cstar.help/try
- Live headless demos (8 Support Worlds + Split-Screen): https://www.cstar.help/worlds
- Developer docs and API reference: https://www.cstar.help/developers
- Full AI context file: https://www.cstar.help/developers/cstar-ai-context.md
