# Architecture and Product Decisions

Record decisions with date, context, decision, alternatives, and consequences. Entries below reflect decisions captured in project discussions and architecture documentation; verify against current code before implementation.

## Decision log

### 2026-11-29 — Persist and expose order cancellation reason
- Context: Admin cancellation reasons must be mandatory, reusable for customer communication, and visible consistently in Admin and Storefront.
- Decision: Add nullable `Order.cancellationReason` as the canonical current value. The cancellation use case requires a non-empty reason and writes it atomically with the CANCELLED status. Continue recording the reason in ActivityLog as the historical audit record.
- Decision: Expose the field through Admin order response mapping and customer-owned order responses. Display it in Admin Order Details and Storefront order list/details. Provide selectable common reason suggestions in the Admin cancellation dialog while retaining a required free-text field.
- Consequence: New cancellations always have a persisted reason; historical values are backfilled from cancellation ActivityLog entries by migration `20261129100000_add_order_cancellation_reason`. Migration creation is complete; applying it requires explicit approval.

### 2026-11-29 — Refund initiation automatically requests order cancellation
- Context: A successful refund from Order Details should also cancel the order, and the cancellation reason must be captured at refund initiation rather than requested in a separate later dialog.
- Decision: The refund dialog requires a cancellation reason (500-character maximum). The backend persists `Order.cancelAfterRefund` and `Order.cancellationReason` together with the refund reservation before calling Stripe.
- Decision: Both immediate Stripe success and verified asynchronous `refund.updated` settlement invoke the Orders cancellation use case within the settlement transaction. The order is cancelled and inventory is restored only when every captured payment has a fully settled refund. Pending or failed refunds do not cancel the order.
- Consequence: A durable boolean flag is added by migration `20261129110000_add_refund_cancellation_intent`; applying it requires explicit approval. The Payments module imports OrderModule to reuse cancellation and inventory-restoration rules.

### 2026-11-29 — Refund and paid-order cancellation workflow
- Context: Paid orders must not be cancelled without returning captured funds, and refund operations need provider settlement evidence.
- Decision: Keep refund initiation in the Order Details payment-transactions section; do not add a standalone Refund page. Refunds are provider-backed, recorded as separate Payment rows, and reconciled from verified Stripe refund webhooks.
- Consequence: Partial refunds leave the order active; pending/failed refunds do not permit cancellation. Stripe is the only automatic refund provider currently supported; manual/COD refunds remain blocked from this automatic workflow.

### 2026-11-28 — Provider-neutral payment architecture
- Context: Payment integrations need a clean boundary between checkout/payment application behavior and gateway-specific SDK behavior.
- Decision: Keep provider-neutral strategy/contracts in `backend/src/modules/payments/strategies/`; implement Stripe as an infrastructure adapter under `backend/src/infrastructure/payment-gateways/stripe/`.
- Decision: Keep checkout payment-event settlement in the Checkouts module because it owns checkout validation and order creation.
- Consequence: The webhook is an inbound checkout adapter; Stripe SDK details remain in infrastructure. Generic payment abstractions must not absorb checkout-specific settlement rules.

### 2026-11-28 — Remove non-operational provider placeholders
- Context: Empty or unimplemented bKash/SSLCommerz structures could imply integrations exist when they do not.
- Decision: Remove empty/unimplemented placeholders rather than retain misleading provider folders.
- Consequence: Add a provider only when its real adapter and required behavior are implemented.

### 2026-11-28 — Delivery sequence
- Context: Cross-application work needs a stable dependency order.
- Decision: Complete backend first, then Admin, then Storefront. Current immediate priority is Checkout Backend, followed by Admin abandoned-checkout management and then Storefront checkout integration.
- Consequence: Avoid advancing dependent UI work ahead of the backend contract unless explicitly requested.

### Product/UI preference — Add to Cart feedback
- Context: Storefront Add to Cart success behavior.
- Decision: Do not show a success toast for Add to Cart unless the user explicitly changes this preference.
- Consequence: Preserve the requested no-toast behavior during related UI changes.

### 2026-11-29 — Provider-neutral payment gateway balance reporting
- Context: Admin needs to inspect merchant account balances across multiple payment gateways without duplicating the existing customer payment transaction page or coupling Admin to provider SDKs.
- Decision: Keep the existing `/dashboard/payments` transaction page unchanged. Add a Balance overview at `/dashboard/payments/balances` and gateway detail pages at `/dashboard/payments/balances/[gatewayId]`.
- Decision: Define a provider-neutral balance port under `modules/payments/contracts`; implement provider SDK calls under `infrastructure/payment-gateways/<provider>`. Balance reporting is separate from the checkout/payment-processing strategy.
- Decision: Fetch live balances on demand and store currency-separated snapshots on refresh and every 15 minutes. Use `SETTING_READ` for the Admin page and endpoints.
- Consequence: Stripe is the first balance adapter. Other providers show unsupported until a real balance adapter is implemented. Migration `20261129140000_add_payment_gateway_balance_snapshots` was applied to the local `commerceos` PostgreSQL database on 2026-11-29.
