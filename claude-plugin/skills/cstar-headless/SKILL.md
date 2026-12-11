---
name: cstar-headless
description: Build a headless customer support desk, embed a live ticket drawer inside an existing admin panel, or create a custom Support World on top of the cStar JavaScript SDK. Use when the user wants support tickets beside orders, billing, or internal app tools instead of forcing agents into a separate help desk tab.
---

# Build a Headless Support Desk or Embedded Ticket Drawer

cStar is a headless help desk. Every ticket, email thread, SLA timer, customer profile, and live update lives in one backend, so teams can render tickets directly inside their own product admin UI or build a custom Support World.

## Golden rule: thin server proxy, rich client UI

Keep the cStar secret key on the server. Expose small authenticated endpoints in the host app (Next.js Route Handlers, SvelteKit server routes, Express, or similar) that check the app's own admin auth first, then call the official cStar JavaScript SDK.

## Pattern 1: Embed a customer's open tickets beside an order or billing page

Server handler returning a customer's recent tickets with messages:

```typescript
const cstar = new CStarClient({
	apiKey: serverConfig.cstarSecretKey,
	teamId: serverConfig.cstarTeamId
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

## Pattern 2: One-click action, reply, and resolve from an admin UI

When an agent triggers a billing action (like a refund) inside their admin panel, execute the business action first, then post the reply and resolve the ticket in one server handler:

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
	// 1. Run the host app business action first (refund, license reset, etc.)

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

Every change made through the cStar SDK broadcasts to the built-in cStar inbox and every other connected desk immediately:

```typescript
const sub = cstar.tickets.subscribe(cstar.realtime, { status: 'open' });
sub.on('change', (tickets) => {
	// Update UI state in real time
});
```

## Checklist before shipping

1. Match the host app's existing design system and framework; ask before adding new UI dependencies.
2. Always guard server endpoints with the app's own admin authentication.
3. Check `cstar_get_workspace_setup` instead of hardcoding custom ticket statuses or priorities; default keys are `new`, `open`, `pending`, `waiting_on_customer`, `resolved`, `closed` and `critical`, `high`, `normal`, `low`.
4. Test with an `sk_test_` sandbox key first so live customer tickets are never touched.
