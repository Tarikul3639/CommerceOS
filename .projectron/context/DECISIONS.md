# Architecture and Product Decisions

Record decisions with date, context, decision, alternatives, and consequences. Entries below reflect decisions captured in project discussions and architecture documentation; verify against current code before implementation.

## Decision log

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
