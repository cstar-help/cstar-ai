# cStar Help Desk Plugin for Claude

Official skills and hosted OAuth 2.1 MCP connector for **[cStar](https://www.cstar.help)**, a calm, headless customer support platform for small teams (2 to 25 people, `$15/seat/month` flat, BYOK AI with `$0` markup).

## What is included

### 1. Hosted Remote MCP Server (1-click OAuth 2.1)

Connects directly to `https://www.cstar.help/api/mcp` with zero local CLI install:

- **1-click OAuth 2.1 sign-in** (PKCE `S256`, RFC 9728 / 8414 / 7591 + CIMD).
- **Scoped access:** Choose your workspace and pick **Read only** (`mcp:read`) or **Read and write** (`mcp:read mcp:write`) during sign-in, and revoke access anytime in **Settings > Security** or **Settings > API Keys**.
- **Prompt-injection boundary:** All customer-authored text is wrapped in `<untrusted_data>` tags.
- **Tools:** Workspace setup (`cstar_get_workspace_setup`), live website preview (`cstar_preview_site`), ticket search/list/get, customer lookup, help center articles, boss status, members, and optional opt-in ticket create/reply/update and draft article creation.

### 2. Four Agent Skills (`skills/`)

1. **`cstar-setup`**: Install `@cstar.help/js`, `@cstar.help/react`, `@cstar.help/svelte`, or the chat widget, enforce `sk_` vs `pk_` key boundaries, and verify HMAC webhooks.
2. **`cstar-headless`**: Embed live support tickets inside your own admin panel or build a custom Support World.
3. **`cstar-ops`**: Triage, search, reply to, and update tickets, check boss/XP status, and manage `cstar.yaml` Support-as-Code.
4. **`bold-kindness-replies`**: Free standalone skill (no cStar account needed) for drafting calm, clear, kind customer replies in hard moments.

## Links

- Try cStar on your own URL (no signup): https://www.cstar.help/try
- Live headless demos (8 Support Worlds): https://www.cstar.help/worlds
- Developer docs and API reference: https://www.cstar.help/developers
- Support: https://www.cstar.help/support (hello@cstar.help)
- Privacy Policy: https://www.cstar.help/privacy
- Terms of Service: https://www.cstar.help/terms
