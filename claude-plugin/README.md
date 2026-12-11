# cStar Help Desk Plugin for Claude

Official skills and hosted OAuth 2.1 MCP connector for cStar, a calm, headless customer support platform for small teams (2 to 25 people, $15/seat/month flat, BYOK AI with $0 markup).

## What is included

### 1. Hosted Remote MCP Server (1-click OAuth 2.1)

Connects directly to cStar's hosted remote MCP server over HTTPS with zero local setup:

- **1-click OAuth 2.1 sign-in** (PKCE S256 with automatic metadata discovery).
- **Scoped access:** Choose your workspace and pick **Read only** or **Read and write** during sign-in, and revoke access anytime from your cStar workspace security page.
- **Prompt-injection boundary:** All customer-authored text is wrapped in `<untrusted_data>` tags.
- **Tools:** Workspace setup (`cstar_get_workspace_setup`), live website preview (`cstar_preview_site`), ticket search/list/get, customer lookup, help center articles, boss status, members, and optional opt-in ticket create/reply/update and draft article creation.

### 2. Four Agent Skills

1. **`cstar-setup`**: Wire up the cStar chat widget, official JavaScript, React, and Svelte SDKs, key boundaries, and HMAC webhook verification.
2. **`cstar-headless`**: Embed live support tickets inside your own admin panel or build a custom Support World.
3. **`cstar-ops`**: Triage, search, reply to, and update tickets and inspect boss battle status through the hosted MCP tools.
4. **`bold-kindness-replies`**: Free standalone skill (no cStar account needed) for drafting calm, clear, kind customer replies in hard moments.
