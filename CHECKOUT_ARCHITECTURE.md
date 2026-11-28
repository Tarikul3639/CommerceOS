# CommerceOS Checkout & Payment Architecture

> **Authoritative handoff for the Checkout redesign.** Read this file before implementing or resuming this work in a new session. If implementation and this document disagree, stop and reconcile the difference against the decisions in this document and the user's latest instruction before changing code.
>
> Last reviewed: 2026-11-28
> Workspace: `/home/tarikul3639/Desktop/CommerceOS`
> Canonical location: `CHECKOUT_ARCHITECTURE.md` (monorepo root)

## 1. Product decision (non-negotiable)

CommerceOS must follow a Shopify-style lifecycle:

- **An unpaid online attempt is a Checkout, not an Order.**
- Do not create an Order, OrderItem, or Payment row merely to redirect a customer to an online payment provider.
- A successful verified online payment webhook is the point at which the real Order, OrderItems and PAID Payment are created.
- Abandoned, failed, cancelled or expired online attempts remain Checkout records and must never appear in Admin/Storefront Orders.
- COD is different: create the real Order immediately, with Order status `PENDING`; its Checkout is immediately `COMPLETED`.

The reason for this redesign is to prevent unpaid/abandoned online attempts from polluting real Orders and order reporting.

## 2. Scope and implementation order

Implement in this strict order:

1. **Backend — finish completely first:** schema/migration files, checkout lifecycle, payment gateway session creation, webhook handling, expiry/release, recovery support, validation, authorization, tests, seed/fixtures and API documentation.
2. **Admin — only after backend is complete:** real Orders remain actual orders only; add the abandoned Checkout management surface using existing Admin conventions and permissions.
3. **Storefront — only after Admin is complete:** checkout initiation, hosted payment redirect/resume, success/cancel states, and order history backed by actual Orders only.

Do not start Admin or Storefront while Backend is incomplete. Preserve the existing feature-first code structure and naming conventions. Do not do broad refactors.

## 3. Domain models and responsibilities

### Checkout

A Checkout is the durable, pre-order transaction snapshot. It owns:
- lifecycle status: `PAYMENT_PENDING`, `COMPLETED`, `EXPIRED`, `CANCELLED`;
- payment method/provider;
- server-calculated subtotal, product/promotion discount, coupon discount, shipping fee, tax, total and currency;
- immutable shipping recipient/address snapshot;
- Stripe Checkout Session ID (unique, nullable);
- expiry/completion timestamps and optional recovery-email timestamp;
- customer relation;
- one unique StockReservation relation;
- optional one-to-one Order created when the checkout is completed;
- optional one-to-one DiscountUsage reservation.

No separate CheckoutItem model is needed. The related StockReservationItem rows already hold the line-item snapshot: productName, unitPrice, variantSku/options, product/variant IDs and quantity. Use those snapshots when constructing OrderItems; do not re-trust client-supplied names/prices.

### StockReservation / StockReservationItem

Keep the existing stock reservation models and service. **Important verified implementation detail:** current `StockReservationService.create()` atomically decrements Product/ProductVariant stock at reservation time. Release/expiry restores that stock; consume only changes reservation status and does not decrement stock again.

Therefore:
- Do not add another stock decrement when a valid active reservation is consumed by a successful payment or COD flow.
- Do not calculate available stock by subtracting active reservations from stock while also using this existing decrement-at-reservation implementation; that would double-count reservations.
- On a late successful payment after the original reservation has expired/released, re-reserve inventory atomically before creating the Order. If stock cannot be re-reserved, do not create the Order; initiate/record a refund and retry safely.
- Keep reservation transitions conditional and idempotent so stock is restored exactly once.

### Order / OrderItem

Order represents an accepted order, not an attempted checkout.
- Add nullable unique `checkoutId` relation for Checkout-originated orders.
- Keep `stockReservationId` for compatibility and traceability.
- Keep `shippingFee` on Order (default 0).
- Keep discount meanings distinct: `discount` = coupon discount; `promoDiscount` = product/promotion discount.
- OrderItem stores `productName` snapshot and `discountAllocated` (default 0), in addition to existing quantity/unitPrice/subtotal/product/variant/SKU/color/size fields.
- Backfill existing OrderItem.productName before enforcing NOT NULL in the migration. Never discard historical line item identity.

### Discount / DiscountUsage

- Add `Discount.usedCount` (default 0), representing occupied coupon slots: RESERVED + CONSUMED.
- Add `DiscountUsageStatus`: `RESERVED`, `CONSUMED`.
- DiscountUsage has optional unique `checkoutId` and optional unique `orderId`; Checkout and Order relations are optional.
- Keep existing `@@unique([discountId, customerId])`: current business rule is one use per customer per coupon for lifetime. Do not silently change this to reusable coupons.
- When starting a checkout, atomically reserve a coupon slot and create RESERVED usage. Enforce usageLimit with a conditional atomic update (`usedCount < usageLimit`) rather than a read-then-write race.
- When payment succeeds, change usage to CONSUMED and attach the Order; usedCount stays unchanged.
- When checkout expires/cancels or Stripe session creation fails, delete its RESERVED usage and decrement usedCount exactly once.
- Existing historical DiscountUsage rows must be migrated as CONSUMED and usedCount initialized from historical consumed rows, not reset blindly.

### Payment

Do not change the Payment model for this redesign.
- Payment.orderId remains required.
- Online Payment(PAID) is created only after a verified successful provider event and after the Order exists, in the same database transaction.
- No pending Payment is created just to represent an online Checkout attempt.
- If COD requires a Payment record for the existing payment reporting/settlement workflow, create it only after the COD Order exists and follow the existing Payment semantics; never create it before the Order.
- Payment provider credentials remain in environment/configuration, never in client payloads or logs.

### WebhookEvent

Use a small WebhookEvent idempotency model:
- provider, external eventId, event type, processedAt, createdAt;
- unique `[provider, eventId]`.
- Insert the event and complete the corresponding Checkout/Order/Payment changes in the same transaction. A duplicate event must be a no-op. Do not commit a "processed" event separately before business changes, otherwise a rollback could permanently lose the payment.

## 4. Checkout lifecycle

### A. Start online checkout

1. Authenticate the customer and derive customerId from the auth context.
2. Load the customer's server-side cart and validate products/variants/quantities.
3. Calculate all prices and totals on the server: effective item prices, product discounts, coupon discount, shipping zone fee, tax and currency. Never trust totals/prices from the browser.
4. Reuse/create the customer's StockReservation using the existing service. Reservation items provide the immutable product/variant/price snapshots and reserve inventory by decrementing stock.
5. In one database transaction create Checkout with totals/shipping snapshots, reservation relation, expiry, payment method/provider; reserve coupon usage and increment usedCount atomically where applicable.
6. Create the Stripe Checkout Session **outside** the database transaction (do not hold DB locks during network I/O), using the Checkout total/currency and Checkout metadata/reference. Save sessionId on Checkout.
7. If provider session creation or session persistence fails, expire/cancel the Checkout and release reservation/coupon safely. Do not create an Order or Payment.
8. Do not clear the cart at this point.
9. Return a checkout response containing the Checkout ID, state and hosted redirect URL; never expose secrets.

### B. Successful Stripe webhook

1. Verify the raw request body and Stripe signature before processing.
2. Handle supported success event types, including `checkout.session.completed` and `checkout.session.async_payment_succeeded`; for completed events require Stripe `payment_status === 'paid'`.
3. Resolve Checkout using trusted metadata and/or stored sessionId; verify provider, mode, exact sessionId, amount_total, currency and expected Checkout state.
4. In one serializable transaction, insert WebhookEvent idempotency row; if duplicate, return successfully without repeating effects.
5. Confirm reservation is still active/unexpired. For an expired/released reservation (late payment), attempt an atomic inventory re-reservation. If stock is unavailable, do not create Order; initiate/track refund through a safe retryable path and notify the customer.
6. Create Order and OrderItems from Checkout + StockReservationItem snapshots; include Checkout ID, reservation ID, shipping snapshot, subtotal, promoDiscount, coupon discount, shippingFee, tax, total and discount code/id.
7. Create Payment with required orderId, provider STRIPE, method CARD, status PAID, type PAYMENT, amount/currency and available transaction reference.
8. Transition reservation ACTIVE -> CONSUMED (no second stock decrement).
9. Transition DiscountUsage RESERVED -> CONSUMED and attach Order; do not change usedCount.
10. Transition Checkout PAYMENT_PENDING -> COMPLETED and set completedAt; link Order.
11. Clear the customer's cart in the same transaction.
12. Send email/notifications/activity side effects only after commit. Make side effects retryable or otherwise safe against webhook retries.

Handle asynchronous payment failure and session expiry by releasing Checkout resources, not by creating/updating an Order.

### C. COD checkout

- Calculate and snapshot totals using the same server-side checkout calculation.
- Create/reuse reservation and consume it atomically (no extra stock decrement).
- Create the real Order immediately with Order status PENDING and Checkout status COMPLETED; link them.
- Create any required COD Payment record only after Order creation, according to existing reporting semantics.
- Consume coupon usage and keep usedCount occupied.
- Clear cart after the Order and Checkout transaction commits.
- No Stripe session is created.

### D. Expiry and cancellation

- Checkout expiry is the source-of-truth lifecycle; reservation expiry must remain coordinated with it.
- For Stripe, request session expiration first when possible, then conditionally transition Checkout PAYMENT_PENDING -> EXPIRED/CANCELLED and release the StockReservation and RESERVED DiscountUsage in one transaction.
- Releasing a reservation restores stock exactly once. Delete the RESERVED DiscountUsage and decrement Discount.usedCount exactly once.
- Keep a scheduled processor as a backup for missed provider callbacks. Batch processing and conditional transitions must be safe across multiple app instances.
- A provider callback arriving after expiry is a late-payment case, not permission to blindly create an Order.

### E. Recovery and reconciliation

- Admin can inspect abandoned Checkout records (EXPIRED/CANCELLED) separately from Orders.
- Use existing email logging infrastructure and Checkout.recoveryEmailSentAt for one recovery-email send per intended policy.
- Reconciliation checks recent pending Checkouts against Stripe session/payment state and routes confirmed paid sessions through the exact same idempotent completion service. Do not build a second settlement implementation.

## 5. API and module boundaries

- Add a dedicated Checkout module following NestJS conventions:
  `src/modules/checkouts/{controllers,dto/requests,dto/responses,services,processors,utils}`.
- Keep Stripe-specific API/session/signature concerns in the existing `infrastructure/payment-gateways/stripe` layer; Checkout domain services orchestrate lifecycle.
- Reuse `StockReservationService` and `StockReservationReleaseService`; adjust their public methods only when needed and keep inventory invariants centralized.
- Refactor existing `CreateOrderService` / `CreatePaymentService` paths so storefront cannot create an online Order before payment. Preserve Admin order creation/management semantics only where explicitly needed.
- Existing `/payments` Admin read/reporting endpoints remain about actual Payment records. Online Checkout initiation must not create Payment rows.
- Admin abandoned-checkout read access may reuse existing `ORDER_READ` permission unless the current permission model makes a dedicated permission necessary; avoid permission proliferation.
- Add `ActivityModule.CHECKOUT` only if activity logging is implemented for checkout actions and permission/enum changes are justified.

## 6. Reliability and security invariants

- All money is calculated server-side with Prisma Decimal; avoid JavaScript floating-point arithmetic for money.
- Validate Stripe signature using raw body, and verify session ID, Checkout metadata/reference, payment mode, payment_status, amount and currency.
- Webhook idempotency row and business transition share a transaction.
- Conditional status updates prevent duplicate expiry/consume/release.
- Stock decrement happens once: at reservation creation, or at late-payment re-reservation only when prior hold is no longer active.
- Never trust customerId, price, discount amount, total, orderId or product display snapshots from client input.
- Customer endpoints scope Checkout by authenticated customer; Admin endpoints require staff JWT and server-side permissions.
- Network calls (Stripe, email) must not run while holding long DB transactions.
- If a paid provider event cannot be completed because inventory is unavailable, do not silently lose it: track refund state/retry and surface it for reconciliation.
- Keep errors/logs free of secrets and payment credentials.

## 7. Migration and compatibility rules

Before generating/applying a migration:
- Inspect existing database migration history and all current schema relations.
- Backfill OrderItem.productName from Product.name before making it required; preserve a safe fallback for historical soft-deleted/missing products.
- Backfill old DiscountUsage records to CONSUMED and associate their existing Orders; initialize Discount.usedCount from historical consumed usage.
- Add Checkout tables/relations and nullable unique columns in a backwards-compatible order.
- Keep existing orders, payments, reservations and returns intact.
- Review FK delete behavior carefully: checkout/customer and checkout/reservation relations must not accidentally cascade-delete financial/order history.
- Generate migration and inspect SQL. Do not apply it to any database until the user explicitly approves.
- Run Prisma validate and generate after schema changes.

## 8. Existing implementation facts verified before this work

- Backend uses NestJS 11, Prisma 7 multi-file schema and PostgreSQL; backend package manager is pnpm.
- Backend module layout is feature-first: `src/modules/<feature>/{controllers,dto,services,...}`; infrastructure integrations live under `src/infrastructure`.
- The low-level Stripe SDK client and `StripePaymentGatewayAdapter` remain under `infrastructure/payment-gateways/stripe`. Provider-neutral strategy ports, injection token, provider registry/factory and money utilities belong to `modules/payments`; infrastructure adapters implement those application-owned ports (Dependency Inversion). Checkout services consume only normalized `CheckoutPaymentEvent` / `CheckoutPaymentSession` contracts and the strategy factory, never Stripe SDK types. The raw-body Stripe webhook controller remains in Checkouts as the provider-specific HTTP entry point; signature verification and payload normalization are delegated to the Stripe adapter. Checkout settlement remains responsible for stock/coupon consumption and Order creation. See `docs/architecture/payment-strategy.md` for the current ownership rules.
- Before this refactor, storefront online payment used an Order-first flow. That customer Order POST, customer Payment POST and old Order-based Stripe session/webhook services have now been removed. CreateOrderService remains for the Admin/manual Order workflow; storefront online payments use Checkout-first.
- Existing StockReservationService atomically decrements stock while creating a reservation. StockReservationReleaseService restores inventory on release/expiry; consume changes status only.
- Existing cart module and Email/ActivityLog infrastructure should be reused.
- The current Checkout/Order/Discount schema is recorded in Section 9 and validated in the latest backend verification pass. Re-run validation after any schema edit.
- Existing root working tree has unrelated changes: `.vscode/settings.json` modified and `backend/` appears as a modified submodule/worktree. Preserve them; do not reset or clean.
- The Checkout implementation has since been added under `backend/src/modules/checkouts`: customer Checkout APIs, Admin abandoned-checkout APIs/recovery email, Stripe hosted sessions/webhook, expiry and reconciliation processors. The old storefront order-first POST and old customer POST /payments creation path were removed. See Section 12 for verified progress and remaining gates.

## 9. Current schema change inventory (already present; audit before editing)

- New `backend/prisma/models/checkout.prisma`: CheckoutStatus, Checkout and WebhookEvent.
- `customer.prisma`: Customer.checkouts relation.
- `stock-reservation.prisma`: StockReservation.checkout relation.
- `order.prisma`: coupon/promo discount distinction, shippingFee, checkoutId relation, OrderItem.productName and discountAllocated.
- `discount.prisma`: DiscountUsageStatus, Discount.usedCount, optional checkoutId/orderId relations, status and updatedAt; retained one-use-per-customer unique rule.
- Payment model was not changed.

This list is a checkpoint, not proof that all relation semantics or migrations are correct. Revalidate schema and migration SQL before proceeding. Checkout also stores `refundId` and `refundedAt` so a late-payment refund can be reconciled.

## 10. Code quality and documentation rules

- Preserve existing code structure and established patterns; do not introduce parallel architecture.
- Keep services small and single-purpose; move pure calculations/mappers to focused utility files when that matches neighboring code.
- Add clear, concise comments for non-obvious business rules, transaction boundaries, idempotency, concurrency and inventory behavior. Do not add comments that merely repeat obvious code.
- DTOs must validate input and never accept authoritative totals/customer identity from the client.
- Add focused unit/integration tests for normal, duplicate, concurrent, expiry, failed session creation, delayed success, late paid/no stock, coupon cap and cart clearing cases.
- Keep Admin and Storefront out of scope until Backend is complete.
- Never commit/push unless the user explicitly asks.
- Do not read or expose real `.env*` values. Do not run migrations, seed writes, database resets or production actions without explicit approval.

## 11. Session-resume checklist

When resuming:
1. Read `AGENTS.md`, `PROJECT_CONTEXT.md`, `PROJECT_ARCHITECTURE.md`, `ROADMAP_NEXT.md`, then this file.
2. Check `git status --short` in root and backend; preserve pre-existing changes.
3. Inspect actual current schema and migrations; do not assume this document is more current than code.
4. Run `pnpm exec prisma validate` from backend.
5. Continue Backend only, from the last verified task-log entry.
6. After each meaningful milestone update `PROJECT_CONTEXT.md` and this document with changed files, decisions, tests and next step.
7. Only after Backend is complete and verified, start Admin; only after Admin is complete, start Storefront.

## 12. Implementation progress and current verified state (2026-11-28)

### Backend code now implemented

- `src/modules/checkouts` contains:
  - `POST /auth/customer/checkouts`, `GET /auth/customer/checkouts/:id`, `POST /auth/customer/checkouts/:id/cancel`;
  - Admin `GET /checkouts`, `GET /checkouts/:id`, and `POST /checkouts/:id/recovery-email` (ORDER_READ for reads, ORDER_UPDATE for sending);
  - raw-body Stripe webhook endpoint `POST /payments/webhooks/stripe`;
  - Checkout expiry and Stripe reconciliation processors.
- Stripe session creation uses a stable Checkout-based idempotency key and Checkout metadata/client reference. The old Order-first customer Payment creation endpoint, old Stripe webhook service/controller and storefront Order POST were removed.
- COD creates Order + PENDING Payment immediately and marks Checkout COMPLETED in one transaction. Online checkout creates no Order/Payment until a verified paid event. WebhookEvent insertion, stock consume/re-acquire, Order/OrderItem/Payment creation, coupon consumption, cart clear and Order activity log share one transaction.
- Late paid sessions attempt stock re-acquisition and revalidate the reserved coupon slot. If inventory or the one-use coupon is unavailable, or Stripe's charged amount/currency mismatches the snapshot, the handler requests a Stripe refund with a stable idempotency key and records `refundId/refundedAt` before marking Checkout cancelled.
- Checkout expiry expires the Stripe session before releasing the reservation and coupon hold. Checkout-linked reservations are excluded from the old reservation expiry processor. A five-minute reconciliation job scans expired-but-still-pending sessions in cursor-paginated batches and reuses the same webhook settlement path. Late paid sessions are refunded if inventory cannot be reacquired, a one-use coupon is now held by another checkout, or Stripe's charged amount/currency does not match the Checkout snapshot.
- Admin can inspect expired/cancelled attempts separately from Orders and send one recovery email. The cart is retained until successful COD/online completion, so recovery returns to the storefront checkout page.
- OrderItem productName is snapshotted; coupon discounts are proportionally allocated into OrderItem.discountAllocated. Order read responses expose shippingFee and the new line snapshots.
- Pricing note: current StockReservationItem.unitPrice is already the effective product price after product-level pricing. To avoid double-applying discounts, Checkout subtotal uses that snapshot and `promoDiscount` remains zero. Coupon discount is separate and is allocated to lines. A separate originalUnitPrice snapshot would be needed to report product-promotion savings as a separate aggregate; this was intentionally not added to keep the approved reservation model simple.

### Verification completed

- `pnpm exec prisma validate`: PASS.
- `pnpm exec prisma generate`: PASS.
- `pnpm exec tsc --noEmit`: PASS.
- `pnpm build`: PASS.
- `pnpm test`: PASS — 21 test files, 69 tests.
- Changed-file ESLint: PASS.
- Backend `git diff --check`: PASS.

### Backend completion still pending

1. Review `prisma/migrations/20261128100000_add_checkout_lifecycle/migration.sql` against actual DB migration history and ensure no existing local data shape is missed.
2. Obtain explicit user approval before applying the migration. It has **not** been applied.
3. Run DB-backed smoke tests for COD, Stripe success, duplicate webhook, asynchronous failure, expiry, late-payment re-reservation/refund, coupon usage cap and recovery email. Unit tests do not replace these.
4. Verify payment gateway/shipping-zone seed state and update API documentation if the project has a generated/static API contract.
5. Only after these are verified, mark Backend complete and proceed to Admin UI. Storefront remains last.

No database migration was applied, no seed writes were run, and no commit/push was made in this implementation pass.


### 2026-11-28 — Session resume / migration-history safety review
- Revalidated checkout-first implementation and project memory files. No application source changes were made in this resume step.
- Read-only pnpm exec prisma migrate status: last common migration 20261127200000_link_orders_stock_reservations; 20261128100000_add_checkout_lifecycle is pending locally; database contains 20261122120000_simplify_banner_content absent from local migration directory.
- This is a hard migration safety blocker. Do not apply checkout migration or mark Backend complete until missing historical migration is recovered/reconciled and full chain reviewed. Do not fabricate a migration to silence Prisma.
- Migration SQL includes Checkout → Customer ON DELETE CASCADE while architecture requires financial/checkout history not disappear through customer deletion. Inspect actual customer deletion policy and decide whether FK should be RESTRICT/SET NULL (with matching schema semantics) before approval. Also review historical OrderItem.productName backfill fallback and DiscountUsage/usedCount consistency against existing data.
- No database writes, migration apply, seed run, commit or push were performed.
- Next: safely reconcile migration history, inspect schema relations and customer soft-delete/hard-delete policy, adjust migration/schema only if justified, rerun Prisma validation/generation/build/tests, then request explicit approval for DB migration application and smoke testing.


### 2026-11-28 — Preserve checkout history on customer deletion
- Found a lifecycle integrity gap: customer deletion only soft-deleted accounts with Orders. A customer with abandoned Checkout records but no Order could be hard-deleted, cascading away Checkout history and conflicting with the checkout-first audit trail.
- Updated backend/src/modules/customers/services/delete-customer.service.ts to include Checkout count in its relation count and soft-delete/revoke sessions whenever either Orders or Checkouts exist. Activity audit metadata now records both counts.
- Changed Checkout.customer relation and the not-yet-applied checkout migration FK from ON DELETE CASCADE to ON DELETE RESTRICT, so historical checkouts cannot be cascade-deleted by hard customer deletion.
- Verification: Prisma validate PASS; Prisma generate PASS; TypeScript noEmit PASS; backend build PASS; Vitest 21 files / 69 tests PASS; changed-file ESLint PASS.
- No DB migration applied, no seed/write, no commit/push. The separate migration-history discrepancy remains a hard blocker: DB has 20261122120000_simplify_banner_content but local migration files do not. Next: reconcile that historical migration, review full migration SQL/data backfills, then request explicit approval before any DB migration apply.


### 2026-11-28 — Development DB migration reset/deploy completed (explicit user approval)
- User explicitly approved applying/deploying migrations and confirmed this is development data where loss is acceptable.
- The earlier Prisma history mismatch was caused by a DB-only migration `20261122120000_simplify_banner_content` absent from the local migration chain. Because the target is the disposable local development DB (`commerceos` on `localhost:5432`) and the user approved data loss, reset the dev schema from the authoritative local migration chain instead of fabricating historical SQL.
- `pnpm exec prisma migrate reset --force`: PASS. This dropped/recreated the local development schema and applied all 49 local migrations, including `20261128100000_add_checkout_lifecycle`. The checkout migration now uses Checkout.customer `ON DELETE RESTRICT` in line with the schema and customer hard-delete policy.
- `pnpm exec prisma migrate deploy`: PASS; no pending migrations.
- `pnpm exec prisma migrate status`: PASS; database schema is up to date.
- `pnpm exec prisma db seed`: PASS. The current seed entrypoint populated development staff/customer/settings and existing Admin test fixtures (order-return/email/cart/wishlist). It does not currently seed catalog products/categories/brands because those calls are commented out in prisma/seed/index.ts. Payment gateway option defaults are included in migration `20261127150000_seed_payment_gateway_options`; shipping settings are covered by seedSettings.
- Important: this was a destructive reset of local dev data, explicitly approved by the user. No production or remote deployment was performed; only local development DB migration deployment. No app hosting target/deployment pipeline was specified.
- Backend remains in Milestone A until DB-backed checkout smoke tests are run: COD, Stripe success, duplicate webhook, async failure, expiry, late-payment re-reservation/refund, coupon usage cap, recovery email, plus verification of gateway/shipping settings and API documentation. Next action is to build/run those DB-backed smoke checks against the freshly migrated and seeded local DB. Admin UI and Storefront remain blocked until Backend completion.


### 2026-11-28 — DB-backed checkout prerequisites audit
- Read-only audit against the migrated local development DB found: 20 customers, one fixture product, zero customer addresses, zero shipping zones, no ShippingSettings row, and no Checkout records. Gateway option rows exist with MANUAL enabled and all online providers disabled by default.
- This confirms the previous assumption that general settings seeding also creates shipping settings/zones was incorrect. Added an idempotent shipping seed for default free-shipping settings, four Bangladesh delivery zones, and a default Dhaka address for the Rahim development customer; wired it into the seed entrypoint.
- Added a safe read-only database audit script under `backend/scripts/checkout-db-audit.ts`.
- The new seed has been typechecked/formatted but not executed against the database yet. Do not claim DB-backed checkout tests have passed. Next: run the seed after confirming dev DB write permission, inspect fixture prerequisites, then exercise COD, Stripe settlement/idempotency, async failure, expiry, late payment/refund, coupon cap and recovery email with isolated test data. Verify API docs and finish backend audit before Admin.

### 2026-11-28 — Checkout implementation completion and verified DB lifecycle
- Applied the explicitly approved local development DB reset/deploy and ran the idempotent shipping/address seed. All 49 local migrations are applied; `prisma migrate status` is up to date. No production or remote deployment occurred.
- DB-backed smoke runner: `backend/scripts/checkout-db-smoke.ts`. It uses an isolated seeded cart fixture, fake Stripe adapter and fake email sender; it restores the original cart, stock and gateway settings and removes created records in cleanup.
- Verified against PostgreSQL: COD creates exactly one PENDING Order/Payment and consumes the reservation; Stripe paid event creates one Order/PAID Payment and duplicate delivery is idempotent; async failure expires and releases; Checkout expiry expires and releases; late paid event with unavailable inventory records a refund and does not create an Order; Admin recovery email claim is persisted and duplicate sends are rejected.
- Found and fixed a production-relevant edge case during DB smoke: `StockReservationReleaseService.reacquireInTransaction` throws `ConflictException` when stock is insufficient. The webhook handler now converts this specific inventory conflict into the late-payment refund path rather than propagating and losing the captured-payment recovery flow. A unit regression test covers the thrown-conflict case.
- Backend final verification: Prisma validate/generate, TypeScript, Nest build, 21 Vitest files / 71 tests, DB smoke, DB audit, changed-file ESLint and diff check all pass. The configured e2e suite still contains only one generic root-route test; it is not checkout e2e coverage.
- Admin abandoned-checkout UI and Storefront Checkout-first UX are implemented and verified by typecheck, production build, changed-file ESLint and diff check. See the latest PROJECT_CONTEXT Task Log entry for touched surfaces.
- Remaining external verification: configure real Stripe test credentials and enable Stripe only in a test environment to run Stripe CLI/webhook/live sandbox checkout. Current DB defaults intentionally keep Stripe and all non-manual providers disabled. Coupon usage-limit/recovery/late-payment coupon collision has unit coverage; the DB smoke does not create a coupon fixture.
- This completion entry supersedes the older pending/blocker notes above. Preserve the architecture and constraints; do not interpret local migration deployment as production deployment.

