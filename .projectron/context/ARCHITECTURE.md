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
- Stripe-specific gateway adapter is under `backend/src/infrastructure/payment-gateways/stripe/stripe-payment-gateway.adapter.ts`.
- Stripe gateway module and PaymentModule provide infrastructure/application composition.
- Checkout-specific payment event handling and settlement remain in the Checkouts module because settlement can trigger checkout-specific validation and order creation.
- The checkout webhook is therefore an inbound checkout delivery concern, not a generic payment-provider business use case.
- Normalized checkout payment session/event models are used between provider integration and checkout settlement.
- Generic money-to-minor-unit conversion utility is under `backend/src/modules/payments/utils/`.
- Unimplemented bKash/SSLCommerz placeholders were removed; do not represent them as operational integrations.

## Checkout lifecycle capabilities
The documented checkout design includes checkout lifecycle management, hosted payment sessions, webhook signature verification and idempotency, inventory/coupon reservation and release, expiry/reconciliation, late-payment handling, abandoned-checkout recovery, and conversion to an order with snapshots. Verify current code and migrations before assuming every edge case is complete.

## Important paths
- `backend/src/modules/payments/strategies/`
- `backend/src/infrastructure/payment-gateways/stripe/`
- `backend/src/modules/payments/utils/`
- `backend/src/modules/checkouts/` (inspect exact substructure before adding files)
- `admin/` (Next.js admin application)
- `storefront/` (Next.js storefront application)
- `docs/architecture/payment-strategy.md`
- `CHECKOUT_ARCHITECTURE.md`
- `PROJECT_ARCHITECTURE.md`

## Data flow principle
Inbound HTTP/webhook adapters call application use cases. Application contracts coordinate domain behavior and depend on abstractions. External payment SDKs and gateway-specific details stay in infrastructure adapters. Checkout-specific payment settlement stays within checkout application responsibilities.
