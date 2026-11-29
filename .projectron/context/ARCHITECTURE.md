# Architecture

> Record only verified architecture. Re-check the implementation before changing these statements.

## System overview
The CommerceOS workspace is split into three primary applications:
- `backend/`: NestJS API and application/domain capabilities.
- `admin/`: Next.js administrative application.
- `storefront/`: Next.js customer-facing storefront.
Root-level documentation records cross-application architecture and workflow decisions.

## Architectural direction
- Backend follows a Clean Architecture / modular architecture direction.
- Keep business use cases and domain rules in modules rather than coupling them to HTTP controllers, webhooks, or provider SDKs.
- Treat controllers and webhook handlers as inbound delivery/adapter concerns.
- Treat payment-provider integrations as outbound infrastructure adapters behind provider-neutral application contracts.
- Keep application composition and dependency wiring at module boundaries.

## Payments and checkout
- Provider-neutral payment contracts and strategy/factory abstractions are under `backend/src/modules/payments/strategies/`.
- Provider-neutral gateway balance contract is under `backend/src/modules/payments/contracts/gateway-balance-provider.interface.ts`; balance synchronization and read use cases are under `backend/src/modules/payments/services/`.
- Payments module composition is in `backend/src/modules/payments/payments.module.ts`.
- Payment API controllers are under `backend/src/modules/payments/controllers/`.
- Stripe-specific gateway adapter is under `backend/src/infrastructure/payment-gateways/stripe/stripe-payment-gateway.adapter.ts`.
- Stripe balance adapter is under `backend/src/infrastructure/payment-gateways/stripe/stripe-balance.adapter.ts`.
- Stripe gateway module and PaymentModule provide infrastructure/application composition.
- Checkout-specific payment event handling and settlement remain in the Checkouts module because settlement can trigger checkout-specific validation and order creation.
- The checkout webhook is therefore an inbound checkout delivery concern, not a generic payment-provider business use case; its controller is `backend/src/modules/checkouts/controllers/checkout-webhook.controller.ts`.
- Customer checkout HTTP endpoints are in `backend/src/modules/checkouts/controllers/checkout.controller.ts`; admin checkout endpoints remain in their own controller.
- Checkout application services, including expiry, reconciliation, and payment-event handling, remain under `backend/src/modules/checkouts/services/`.
- Normalized checkout payment session/event models are used between provider integration and checkout settlement.
- Generic money-to-minor-unit conversion utility is under `backend/src/modules/payments/utils/`.
- Admin-initiated refunds are created from Order Details through the Payments application service; Stripe SDK calls remain behind `PaymentStrategy.refundCapturedPayment`.
- Refund records are reserved as pending before the provider call, retain provider refund IDs, and settle from verified Stripe `refund.updated` webhook events.
- A refund initiated from Order Details requires a cancellation reason and persists the order's `cancelAfterRefund` intent before contacting Stripe.
- Immediate successful refunds and verified asynchronous refund settlement both use the Orders cancellation use case inside the same database transaction. The order is cancelled and stock restored only after every captured payment is fully refunded and settled; pending or failed refunds do not cancel the order.
- `PaymentModule` imports `OrderModule` to reuse the cancellation use case; provider SDK details remain in infrastructure.
- Unimplemented bKash/SSLCommerz placeholders were removed; do not represent them as operational integrations.
- Keep distinct payment read/query/status/refund use cases as cohesive services; do not collapse unrelated use cases merely to force a two-file service layout.
- Gateway balance reporting is separate from customer payment transactions. Stripe balance data is fetched through the Stripe infrastructure adapter; other providers remain unsupported until a real balance adapter is implemented.
- Balance snapshots are stored in `PaymentGatewayBalanceSnapshot`. Balance GET endpoints read stored snapshots only; the Admin Refresh action calls `POST /payments/gateways/:gatewayId/balance/refresh` to fetch provider data and append history. The 15-minute Cron decorator is commented out, so there is no scheduled synchronization. Migration `20261129140000_add_payment_gateway_balance_snapshots` has been applied to the local `commerceos` PostgreSQL database.

## Orders and cancellation
- `Order.cancellationReason` is the canonical current cancellation reason and is nullable until a cancellation is requested or completed. It is populated when an Admin starts a refund-and-cancel flow, then remains the customer-facing reason after cancellation.
- `Order.cancelAfterRefund` is the durable intent flag for the refund-and-cancel workflow. It is set in the same transaction as the pending refund reservation and cleared when automatic cancellation completes.
- The cancellation use case requires a non-empty reason, writes it to the Order record in the same transaction as the status change, restores inventory exactly once, and records the action in ActivityLog.
- Refund-triggered cancellation is completed atomically with refund settlement only after all captured payment transactions have fully settled refunds.
- The migration adding order cancellation reason is `20261129100000_add_order_cancellation_reason`; the refund intent migration is `20261129110000_add_refund_cancellation_intent`. Both have been created but must not be applied until explicitly approved.

## Checkout lifecycle capabilities
The documented checkout design includes checkout lifecycle management, hosted payment sessions, webhook signature verification and idempotency, inventory/coupon reservation and release, expiry/reconciliation, late-payment handling, abandoned-checkout recovery, and conversion to an order with snapshots. Verify current code and migrations before assuming every edge case is complete.

## Important paths
- `backend/src/modules/payments/strategies/`
- `backend/src/modules/payments/contracts/`
- `backend/src/modules/payments/payments.module.ts`
- `backend/src/infrastructure/payment-gateways/stripe/`
- `backend/src/modules/checkouts/controllers/checkout.controller.ts`
- `backend/src/modules/checkouts/controllers/checkout-webhook.controller.ts`
- `backend/src/modules/checkouts/services/`
- `backend/src/modules/orders/services/cancel-order.service.ts`
- `backend/prisma/models/order.prisma`
- `backend/prisma/migrations/20261129100000_add_order_cancellation_reason/`
- `backend/prisma/migrations/20261129110000_add_refund_cancellation_intent/`
- `backend/prisma/migrations/20261129140000_add_payment_gateway_balance_snapshots/`
- `admin/` (Next.js dashboard)
- `storefront/` (Next.js customer-facing application)
- `docs/architecture/payment-strategy.md`
- `docs/architecture/payment-gateway-balances.md`
- `CHECKOUT_ARCHITECTURE.md`
- `PROJECT_ARCHITECTURE.md`

## Data flow principle
Inbound HTTP/webhook adapters call application use cases. Application contracts coordinate domain behavior and depend on abstractions. External payment SDKs and gateway-specific details stay in infrastructure adapters. Checkout-specific payment settlement stays within checkout application responsibilities.
