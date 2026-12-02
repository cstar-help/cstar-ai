---
name: cstar-setup
description: Install and configure cStar customer support in an app using @cstar.help/js, @cstar.help/react, @cstar.help/svelte, or the embeddable chat widget. Use when adding customer support, a help center, live chat, or webhooks to a web app with cStar, or verifying cStar API keys and rate limits.
---

# cStar SDK, Widget, and Webhook Setup

Use this skill to wire cStar into a JavaScript, TypeScript, React, Next.js, or SvelteKit app safely in under five minutes.

Full live reference (always check if unsure about a field): `https://www.cstar.help/developers/cstar-ai-context.md`

## Step 1: Pick the right integration surface

- **Fastest drop-in chat widget (zero backend code):** Embed the prebuilt script tag in your site HTML. Your team answers from the built-in cStar inbox ($15/seat flat).
- **Public Help Center or Community inside your app:** Use `@cstar.help/js`, `@cstar.help/react`, or `@cstar.help/svelte` with a **publishable key (`pk_test_` or `pk_live_`)**. Publishable keys are safe in browser bundles and only read public articles and community posts.
- **Tickets, customers, replies, or custom admin desks:** Use `@cstar.help/js` on your **server only** with a **secret key (`sk_test_` or `sk_live_`)**.

## Step 2: Enforce the key boundary

- **NEVER** expose `sk_live_` or `sk_test_` in browser code, `PUBLIC_*`, `NEXT_PUBLIC_*`, or `VITE_*` env vars.
- Start with `sk_test_` and `pk_test_`. Test keys read and write isolated test records and never touch live customers.
- Verify credentials with one call:

```bash
curl https://www.cstar.help/api/v1/auth/whoami \
  -H "Authorization: Bearer $CSTAR_SECRET_KEY"
```

If the team has no test tickets yet, tell the developer to run:

```bash
npx @cstar.help/cli login --api-key sk_test_your_key_here
npx @cstar.help/cli seed
```

## Step 3: Install and initialize the SDK

```bash
npm install @cstar.help/js
# Optional framework bindings:
# npm install @cstar.help/react
# npm install @cstar.help/svelte
```

Server-side client (`sk_` key, never imported by browser code):

```typescript
import { CStarClient } from '@cstar.help/js';

export const cstar = new CStarClient({
	apiKey: process.env.CSTAR_SECRET_KEY!,
	teamId: process.env.CSTAR_TEAM_ID!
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

Test locally without ngrok using the CLI tunnel:

```bash
npx @cstar.help/cli listen --forward-to http://localhost:3000/api/webhooks/cstar
npx @cstar.help/cli trigger ticket.created
```

## Rate limits and error handling

- Secret keys: 1,000 requests/hour. Publishable keys: 100 requests/hour.
- Inspect `X-RateLimit-Remaining` and `X-RateLimit-Reset` headers.
- `@cstar.help/js` retries transient `429` and `5xx` responses automatically and accepts an `idempotencyKey` option on writes (`tickets.create`, `tickets.messages.create`).
