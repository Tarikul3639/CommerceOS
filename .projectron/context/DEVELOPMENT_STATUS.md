# Development Status

> Updated 2026-11-29 after the refund-triggered order-cancellation implementation. Verification results below are from this task unless marked historical.

## Current state
The active roadmap sequence is:
1. Finish Checkout Backend.
2. Finish/review Admin abandoned-checkout management.
3. Complete Storefront checkout integration.

## Completed or recorded as implemented
- Payment architecture refactor recorded on 2026-11-28: provider-neutral payment strategy/contracts, Stripe infrastructure adapter, Stripe gateway module/PaymentModule composition, normalized checkout payment session/event, checkout payment-event handler, and shared money conversion utility.
- Checkout summary endpoint `GET /checkouts/summary` and Admin KPI summary for abandoned/expired/cancelled checkouts, recovery emails, and aggregate value are recorded as implemented.
- Admin abandoned-checkout list/detail/recovery email workflows are recorded as present.
- Storefront checkout-first flow is recorded as implemented.
- Refund dialog now requires a cancellation reason and submits it with the refund request.
- Backend persists a refund-cancellation intent; immediate successful refunds and verified asynchronous refund settlement invoke the Orders cancellation use case atomically after all captured payment transactions are fully refunded. Stock restoration and ActivityLog cancellation audit are part of that transaction.
- Created migration `20261129110000_add_refund_cancellation_intent`; neither this migration nor `20261129100000_add_order_cancellation_reason` has been applied.

## Verification run for refund-triggered cancellation
- Prisma format: PASS.
- Prisma Client generation: PASS.
- Prisma schema validation: PASS.
- Backend TypeScript `tsc --noEmit`: PASS.
- Backend Nest build: PASS.
- Backend changed-file ESLint: PASS.
- Admin TypeScript typecheck: PASS.
- Admin changed-file ESLint: PASS.
- Backend full Vitest suite: 76/80 pass; the same 4 Checkout payment-event/refund expectation failures observed in the prior handoff remain. Failures concern missing mocked provider refund IDs in the existing Checkout event tests, not the new order refund-cancellation flow.
- Backend/Admin `git diff --check`: PASS.

## In progress / immediate priority
- Obtain explicit approval before applying either pending order-cancellation migration to a database.
- Run database-backed smoke tests for COD, Stripe success, duplicate/failure/expiry webhook paths, late-payment refund/re-reservation, coupon usage cap, and recovery email.
- Verify the refund dialog and automatic cancellation end-to-end against a migrated development database and Stripe test webhook.
- Verify seed/bootstrap behavior and API documentation.
- After backend gate, verify Admin abandoned-checkout workflows and role-by-role Settings E2E using an appropriately migrated test DB and staff session.
- Then verify Storefront checkout integration against the finalized backend contract.

## Working-tree notes
- Preserve all existing uncommitted work across backend, Admin, Storefront, root documentation, and `.projectron/`.
- No commit or push was made for this task.
- No database migration was applied.

## Risks and blockers
- Do not apply database migrations without explicit user approval.
- Do not assume the historical verification results still pass after subsequent changes.
- Preserve existing uncommitted changes and submodule divergence.
- Re-check the current roadmap in `ROADMAP_NEXT.md` before changing task order.

## 2026-11-29 — Payment gateway balance reporting
- Implemented backend provider-neutral balance contract, synchronization/read services, authenticated endpoints, Stripe Balance API adapter, and 15-minute snapshot processor.
- Implemented Admin Payments → Balance overview at `/dashboard/payments/balances` and gateway details at `/dashboard/payments/balances/[gatewayId]`. Existing customer Payments page remains unchanged.
- Added `PaymentGatewayBalanceSnapshot` Prisma model and migration `20261129140000_add_payment_gateway_balance_snapshots`.
- Stripe is the only operational balance adapter; other configured non-manual gateways report unsupported until their real adapter is implemented.
- Balance overview/detail GET endpoints are read-only and load stored snapshots. `POST /payments/gateways/:gatewayId/balance/refresh` performs the provider fetch and records a snapshot; Admin's Refresh button uses this endpoint. The 15-minute Cron decorator is commented out; scheduled sync is disabled. Balance history uses the shared Admin DataTable with local search and pagination.
- Backend Nest build and Admin typecheck/changed-file ESLint passed for the manual-refresh and table update. Gateway balance adapter/sync unit tests passed in the broader test run; the broader run still has 4 pre-existing Checkout refund expectation failures (provider refund ID mocks undefined). `git diff --check` passed. Migration `20261129140000_add_payment_gateway_balance_snapshots` was applied to the local `commerceos` PostgreSQL database. No live Stripe API smoke test was run.
