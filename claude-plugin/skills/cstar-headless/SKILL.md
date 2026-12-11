---
name: cstar-headless
description: Build a headless customer support desk, embed a live ticket drawer inside an existing admin panel, or create a custom Support World on top of @cstar.help/js. Use when the user wants support tickets beside orders, billing, or internal app tools instead of forcing agents into a separate help desk tab.
---

# Build a Headless Support Desk or Embedded Ticket Drawer

cStar is a headless help desk. Every ticket, email thread, SLA timer, customer profile, and live update lives in one backend, so you can render tickets right inside your own product admin UI (or invent a custom "Support World" like the 8 live demos at https://www.cstar.help/worlds).

## Golden rule: thin server proxy, rich client UI

Keep your cStar secret key on your server. Expose small authenticated endpoints in your own app (Next.js Route Handlers, SvelteKit `+server.js` / remote functions, Express, etc.) that check your own admin auth first, then call `@cstar.help/js`.

## Pattern 1: Embed a customer's open tickets beside your order or billing page

Server endpoint (`GET /api/admin/support?email=...`):

```typescript
import { CStarClient } from '@cstar.help/js';

const cstar = new CStarClient({
	apiKey: 'YOUR_SERVER_SECRET_KEY', // load from your server secret store
	teamId: 'YOUR_TEAM_ID'
});

export async function getCustomerTickets(customerEmail: string) {
	const { data: tickets } = await cstar.tickets.list({
		search: customerEmail,
		expand: ['customer', 'messages'],
		pageSize: 10
	});
	return tickets;
}
```

## Pattern 2: One-click action + reply + resolve from your own admin UI

When an agent clicks "Refund $29" in your billing panel, execute the refund in your system, then post the reply and resolve the ticket in one server handler:

```typescript
export async function refundAndReply({
	ticketId,
	orderId,
	amountLabel,
	agentName
}: {
	ticketId: string;
	orderId: string;
	amountLabel: string;
	agentName: string;
}) {
	// 1. Run your own business action first (Stripe refund, license reset, etc.)
	// await stripe.refunds.create({ ... });

	// 2. Save an internal audit note (optional)
	await cstar.tickets.messages.create(ticketId, {
		sender: 'agent',
		senderName: agentName,
		isInternal: true,
		content: `Refunded ${amountLabel} on order ${orderId} from Store Admin.`
	});

	// 3. Send the customer-facing reply
	await cstar.tickets.messages.create(ticketId, {
		sender: 'agent',
		senderName: agentName,
		isInternal: false,
		content: `I just refunded ${amountLabel} on order ${orderId}. It should appear back on your card in 3 to 5 business days.`
	});

	// 4. Mark the ticket resolved
	return cstar.tickets.update(ticketId, { status: 'resolved' });
}
```

## Pattern 3: Real-time sync across views

Every change made through `@cstar.help/js` broadcasts to the built-in cStar inbox and every other connected desk immediately:

```typescript
const sub = cstar.tickets.subscribe(cstar.realtime, { status: 'open' });
sub.on('change', (tickets) => {
	// Update your UI state in real time
});
```

## Checklist before shipping

1. Match the host app's existing design system and framework; ask before adding new UI dependencies.
2. Always guard your server endpoints with your app's admin/staff authentication.
3. Never hardcode ticket statuses or priorities without checking `cstar_get_workspace_setup` if the team customized them; default keys are `new`, `open`, `pending`, `waiting_on_customer`, `resolved`, `closed` and `critical`, `high`, `normal`, `low`.
4. Test with an `sk_test_` sandbox key first so live customer tickets are never touched.
