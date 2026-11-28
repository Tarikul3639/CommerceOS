# Development Status

> Status below is based on the latest project handoff/roadmap information available on 2026-11-28, not on fresh builds or tests executed during this context update.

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
- Latest recorded backend verification after payment refactor: TypeScript typecheck PASS, Nest build PASS, Vitest 24 files / 79 tests PASS, changed-file ESLint PASS, and git diff check PASS. These are historical handoff results, not freshly rerun here.

## In progress / immediate priority
- Complete Checkout Backend verification and close remaining integration gaps.
- Review SQL migration against migration history.
- Obtain explicit approval before applying any migration to a development database.
- Run database-backed smoke tests for COD, Stripe success, duplicate/failure/expiry webhook paths, late-payment refund/re-reservation, coupon usage cap, and recovery email.
- Verify seed/bootstrap behavior and API documentation.
- After backend gate, verify Admin abandoned-checkout workflows and role-by-role Settings E2E using an appropriately migrated test DB and staff session.
- Then verify Storefront checkout integration against the finalized backend contract.

## Known working-tree state from the latest inspection
- Backend: branch `main` was recorded as 22 commits ahead of `origin/main`, with payment-refactor modifications/deletions/new files and an untracked `.projectron/` directory.
- Admin: branch `main` was recorded as 16 commits ahead of `origin/main`, clean at inspection.
- Storefront: branch `main` was recorded as 17 commits ahead of `origin/main`, with three modified product-related files:
  - `features/product/components/product-details/product-description.tsx`
  - `features/product/hooks/use-product-purchase.ts`
  - `features/product/hooks/use-product-variant-dialog.ts`
- Root workspace also had documentation/gitlink changes and pre-existing pnpm store database-file deletions recorded. Re-check Git before any operation; this snapshot may now be stale.

## Risks and blockers
- Do not apply database migrations without explicit user approval.
- Do not assume the historical verification results still pass after subsequent changes.
- Preserve all existing uncommitted changes and submodule divergence.
- Re-check root and each application repository Git state before editing or committing.
- The current roadmap in `ROADMAP_NEXT.md` is the governing task order; reconcile it with newer user instructions if it changes.
