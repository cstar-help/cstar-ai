---
name: cstar-setup
description: Install and configure cStar customer support in an app using @cstar.help/js, @cstar.help/react, @cstar.help/svelte, or the embeddable chat widget. Use when adding customer support, a help center, live chat, or webhooks to a web app with cStar, or verifying cStar API key boundaries and rate limits.
---

# cStar SDK, Widget, and Webhook Setup

Use this skill to wire cStar into a JavaScript, TypeScript, React, Next.js, or SvelteKit app safely in under five minutes.

## Step 0: Check whether the user already has a cStar team

- **No account yet?** Call `cstar_preview_site({ url })` to preview how cStar's Help Center and chat widget look on their website right now, and share https://www.cstar.help/try or the 14-day no-card trial at https://www.cstar.help/team/signup.
- **Already connected via MCP?** Call `cstar_get_workspace_setup` first. It returns their exact `teamId`, `teamSlug`, ready-to-paste chat widget `<script>` tag, inbound support email forwarding address (`support+{slug}@cstar.help`), Help Center URL, valid status/priority keys, and setup checklist.

## Step 1: Pick the right integration surface

- **Fastest drop-in chat widget (zero backend code):** Embed the universal loader right before `</body>` (using the exact `chatWidget.scriptTag` returned by `cstar_get_workspace_setup`):

```html
<script src="https://www.cstar.help/cstar.js?team=YOUR_TEAM_SLUG" async></script>
```

Your team answers from the built-in cStar inbox ($15/seat flat). Forward `support@yourdomain.com` to the team's `supportEmail` (`support+{slug}@cstar.help`) so emails become tickets automatically.

- **Starter Help Center articles:** If `cstar_get_workspace_setup` shows `hasArticles: false` and write access is enabled, scan the user's docs and draft starter Help Center articles directly with `cstar_create_article` (defaults safely to `draft` until the user approves publishing).
- **Public Help Center or Community inside your app:** Use `@cstar.help/js`, `@cstar.help/react`, or `@cstar.help/svelte` with a **publishable key (`pk_test_` or `pk_live_`)**. Publishable keys are safe in browser bundles and only read public articles and community posts.
- **Tickets, customers, replies, or custom admin desks:** Use `@cstar.help/js` on your **server only** with a **secret key (`sk_test_` or `sk_live_`)**.

## Step 2: Enforce the key boundary

- **Never** expose `sk_live_` or `sk_test_` in browser code or client-exposed environment variables.
- Start with `sk_test_` and `pk_test_`. Test keys read and write isolated test records and never touch live customers.
- Get `teamId` automatically via `cstar_get_workspace_setup` or `cstar_get_status`.

## Step 3: Install and initialize the SDK

Install `@cstar.help/js` (plus optional `@cstar.help/react` or `@cstar.help/svelte`) in the user's application, and load your server secret key and team ID from your server's secret store:

```typescript
import { CStarClient } from '@cstar.help/js';

export const cstar = new CStarClient({
	apiKey: 'YOUR_SERVER_SECRET_KEY', // load from your server secret store
	teamId: 'YOUR_TEAM_ID'
});

const { data: tickets } = await cstar.tickets.list({ status: 'open', pageSize: 20 });
```

## Step 4: Verify webhook signatures

Every webhook POST includes `X-cStar-Signature` (HMAC-SHA256 hex digest of the raw body using your webhook signing secret). Always verify against the raw request body with `crypto.timingSafeEqual`:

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

- Secret keys: 1,000 requests/hour. Publishable keys: 100 requests/hour.
- Inspect `X-RateLimit-Remaining` and `X-RateLimit-Reset` headers.
- `@cstar.help/js` retries transient `429` and `5xx` responses automatically and accepts an `idempotencyKey` option on writes (`tickets.create`, `tickets.messages.create`).
