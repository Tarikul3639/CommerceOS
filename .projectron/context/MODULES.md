# Modules

> This is a high-level inventory only. Inspect the repository for exact module names, public APIs, and current file paths before changing implementation.

## Applications
- Backend — NestJS modular API; owns commerce application and domain capabilities.
- Admin — Next.js dashboard for operational management.
- Storefront — Next.js customer-facing shopping and checkout experience.

## Backend capability areas observed in project documentation
- Checkouts — checkout lifecycle, payment-event settlement, order conversion, abandoned-checkout recovery, expiry and reconciliation.
- Payments — provider-neutral payment contracts/strategies, payment/refund operations, and provider-neutral gateway balance reporting with infrastructure adapters and persisted balance snapshots.
- Payment gateway infrastructure — provider-specific adapters, currently documented Stripe adapter.
- Orders — order creation and order lifecycle integration with checkout.
- Inventory/stock — reservation and release behavior during checkout/payment.
- Discounts/coupons — validation, reservation/allocation, usage caps, and release.
- Notifications and email — transactional/recovery communication.
- Other commerce modules exist in the backend; inspect source tree and module registration before extending this inventory.

## Admin capability areas observed
- Orders, Payments, Returns, Notifications, Emails, Employees, Carts, Discounts, Settings.
- Checkout operations include abandoned-checkout list/detail/recovery workflows and a checkout summary/KPI endpoint/UI.

## Storefront capability areas observed
- Product browsing/details and purchase interactions.
- Cart and checkout-first customer flow.
- Authentication/account routes and customer-facing commerce UI.

## Module documentation rule
For each module being changed, document its responsibility, inbound interfaces, outbound dependencies, important files, and tests. Do not infer exact directory structures from this summary; inspect the live repository.
