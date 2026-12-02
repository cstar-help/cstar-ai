# cStar AI Plugin, Skills, and MCP Bundle

Official skills, guardrails, and MCP configuration for **[cStar](https://www.cstar.help)**, the headless customer support platform ($15/seat flat, zero AI markup).

Built once on open **`SKILL.md`** and **MCP** standards so one bundle works across Google Antigravity, Claude Code, Cursor, Gemini CLI, OpenAI Codex, and `skills.sh`.

## What is inside

### 4 Focused Skills (`skills/`)

1. **`cstar-setup`**: Install `@cstar.help/js`, `@cstar.help/react`, `@cstar.help/svelte`, or the chat widget, enforce `sk_` vs `pk_` key boundaries, and verify HMAC webhooks.
2. **`cstar-headless`**: Embed live support tickets inside your own admin panel (beside Stripe orders or billing) or build a custom Support World.
3. **`cstar-ops`**: Triage, search, reply to, and update tickets, check boss/XP status, test webhooks, and manage `cstar.yaml` Support-as-Code through `@cstar.help/cli` and MCP.
4. **`bold-kindness-replies`**: Free standalone skill (no cStar account needed) for drafting calm, clear, kind customer replies in hard moments.

### Built-in MCP Server (Hosted Remote HTTP + Local `@cstar.help/cli`)

- **Hosted Remote Streamable HTTP (zero local install):** `https://www.cstar.help/api/mcp` with `Authorization: Bearer sk_test_...` (or `sk_live_...`). Read-only by default; pass `?allow_writes=1` or `X-cStar-Allow-Writes: true` to unlock ticket writes.
- **Local stdio via CLI:** `npx -y @cstar.help/cli mcp-server --stdio` (21 tools + 10 markdown doc resources). Pass `--allow-writes` to enable `cstar_create_ticket`, `cstar_reply_ticket`, `cstar_update_ticket`, `cstar_create_community_post`, and `cstar_trigger_webhook`.
- Wraps all customer-authored text in `<untrusted_data>` blocks to guard against prompt injection.

## Quick Install

### Any agent (`skills.sh` / Vercel Labs CLI)

```bash
npx skills add msjoshlopez/cstar-ai
```

### Claude Code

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

### Cursor / Claude Desktop / Any MCP Client

Add to your MCP config (`mcp.json` or `claude_desktop_config.json`):

```json
{
	"mcpServers": {
		"cstar": {
			"command": "npx",
			"args": ["-y", "@cstar.help/cli", "mcp-server", "--stdio"]
		}
	}
}
```

Authenticate the CLI once with a test or live key:

```bash
npx @cstar.help/cli login --api-key sk_test_your_key_here
```

## Links

- Live headless demos (8 Support Worlds + Split-Screen): https://www.cstar.help/worlds
- Developer docs and API reference: https://www.cstar.help/developers
- Full AI context file: https://www.cstar.help/developers/cstar-ai-context.md
