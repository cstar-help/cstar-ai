---
name: cstar-setup
description: Configure cStar customer support in a web app using the cStar chat widget, JavaScript, React, or Svelte SDKs, and webhook signature verification. Use when adding customer support, a help center, live chat, or webhooks to a web app with cStar.
---

# cStar SDK, Widget, and Webhook Setup

Use this skill to wire cStar into a JavaScript, TypeScript, React, Next.js, or SvelteKit app safely in under five minutes.

## Step 0: Check whether the user already has a cStar team

- **No account yet?** Call `cstar_preview_site` with the user's public website address to preview how cStar's Help Center and chat widget look on their site right now.
- **Already connected via MCP?** Call `cstar_get_workspace_setup` first. It returns the exact `teamId`, `teamSlug`, ready-to-paste chat widget script tag, inbound support forwarding address, Help Center link, valid status and priority keys, and setup checklist.

## Step 1: Pick the right integration surface

- **Fastest drop-in chat widget (zero backend code):** Embed the exact `chatWidget.scriptTag` returned by `cstar_get_workspace_setup` right before the closing body tag.
- **Inbound email:** Forward the team's customer support address to the `supportEmail` returned by `cstar_get_workspace_setup` so customer emails become tickets automatically.
- **Starter Help Center articles:** If `cstar_get_workspace_setup` shows `hasArticles: false` and write access is enabled, draft starter Help Center articles with `cstar_create_article` (defaults safely to `draft` until the user approves publishing).
- **Public Help Center or Community inside an app:** Use the official cStar JavaScript, React, or Svelte SDK with a **publishable key (`pk_test_` or `pk_live_`)**. Publishable keys are safe in browser bundles and only read public articles and community posts.
- **Tickets, customers, replies, or custom admin desks:** Use the official cStar JavaScript SDK on the **server only** with a **secret key (`sk_test_` or `sk_live_`)**.

## Step 2: Enforce the key boundary

- **Never** expose `sk_live_` or `sk_test_` in browser code or client-exposed environment variables.
- Start with `sk_test_` and `pk_test_`. Test keys read and write isolated test records and never touch live customers.
- Read `teamId` automatically via `cstar_get_workspace_setup` or `cstar_get_status`.

## Step 3: Initialize the server client

Use the official cStar JavaScript SDK (package name listed in the plugin README) and pass the secret key and team ID from the app's server secret store:

```typescript
export const cstar = new CStarClient({
	apiKey: serverConfig.cstarSecretKey,
	teamId: serverConfig.cstarTeamId
});

const { data: tickets } = await cstar.tickets.list({ status: 'open', pageSize: 20 });
```

## Step 4: Verify webhook signatures

Every webhook POST includes `X-cStar-Signature` (HMAC-SHA256 hex digest of the raw body using the webhook signing secret). Always verify against the raw request body with `crypto.timingSafeEqual`:

```typescript
import { createHmac, timingSafeEqual } from 'node:crypto';

export function verifyCStarWebhook(rawBody: string, headerSig: string, secret: string): boolean {
	const expected = createHmac('sha256', secret).update(rawBody, 'utf8').digest('hex');
	const a = Buffer.from(headerSig.replace(/^sha256=/, ''), 'hex');
	const b = Buffer.from(expected, 'hex');
	return a.length === b.length && timingSafeEqual(a, b);
}
```

## Rate limits and error handling

- Secret keys: 1,000 requests per hour. Publishable keys: 100 requests per hour.
- Inspect `X-RateLimit-Remaining` and `X-RateLimit-Reset` response headers.
- The JavaScript SDK retries transient `429` and `5xx` responses automatically and accepts an `idempotencyKey` option on writes (`tickets.create`, `tickets.messages.create`).
