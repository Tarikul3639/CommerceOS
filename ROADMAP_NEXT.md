# CommerceOS — Development Roadmap

Updated: 2026-11-28. The latest product-owner instruction supersedes prior sequencing: finish Checkout Backend first, then Admin abandoned-checkout management, then Storefront checkout integration.

## Milestone A — Checkout Backend (current)

Canonical design and session-resume source: `CHECKOUT_ARCHITECTURE.md` at the monorepo root. Read it before making changes or resuming in a new session.

- Implement the Shopify-style lifecycle: online attempts create Checkout only; a verified successful Stripe event creates the real Order, OrderItems and PAID Payment atomically. COD creates the Order immediately with PENDING order/payment status and a COMPLETED Checkout.
- Current implementation includes the Checkout Prisma models and migration file; customer Checkout APIs; Stripe hosted-session creation; signed webhook verification and event idempotency; stock/coupon reservation and release; late-payment re-reservation/refund; expiry and reconciliation processors; Admin abandoned-checkout read/recovery-email APIs; order response snapshot fields and coupon allocation.
- Backend code checks currently pass: Prisma validate/generate, TypeScript typecheck, Nest build, Vitest 21 files / 69 tests, changed-file ESLint and backend `git diff --check`.
- **Still pending before Backend is declared complete:** review the new SQL migration against the actual migration history; obtain explicit approval before applying it to the development database; run DB-backed smoke tests for COD, Stripe success/duplicate/failure/expiry, late-payment refund, coupon usage cap and recovery email; verify seed/bootstrap state and API documentation; then update this section with the exact results.
- Do not begin Admin UI or Storefront implementation until these Backend completion checks are done. Preserve existing feature-first structure and concise comments for transaction, stock and idempotency rules.

## Milestone B — Admin abandoned-checkout management (after Backend)

The existing Admin feature inventory below is a historical baseline. Once Backend passes its migration/DB smoke-test gate, implement the new Abandoned Checkouts list/detail/recovery-email UI, navigation/permission wiring, and verify existing Order/Payment views against the updated response fields. Do not repeat completed Admin work or start this milestone early.

Work one module at a time. After implementation, run relevant checks and preserve user changes. For the Full Admin consistency/security audit, the product owner explicitly requested continuous sequential progress across audit areas without pausing between them; other modules still follow the normal user-verification gate. Never commit or push unless explicitly requested.

### Module status and remaining order

1. **Orders** — Implemented; backend staff authentication/permissions, status progression and cancellation constraints are in place.
2. **Payments** — Admin transaction list/search/filters/details implemented. Stripe hosted-session creation, webhook verification, idempotent settlement and late-payment refund are now owned by the Checkout Backend; Admin remains focused on payment reporting/status operations.
3. **Order Returns** — Agreed lifecycle implemented: PENDING → APPROVED/REJECTED; APPROVED → COMPLETED. Approval validates cumulative quantities; completion restores tracked variant stock transactionally. Refund execution remains deferred.
4. **Notifications** — Admin inbox list/detail, type/read filters, unread count, mark-one/all-read and delete are implemented. Backend notification records are user-scoped and routes are staff-authenticated. No mark-unread endpoint exists.
5. **Emails** — Implemented: searchable/paginated delivery logs, details, status filters and centralized PENDING/SENT/FAILED send-attempt logging. Retry is intentionally unavailable because safe replay payloads are not retained.
6. **Employees** — Implemented using the existing staff user domain, restricted MANAGER/EMPLOYEE creation and staff-protected user-management routes.
7. **Carts** — Implemented and user-verified: read-only Admin active-cart overview; customer cart APIs use customer JWT identity; Admin overview uses staff JWT + CART_READ.
8. **Discounts** — Implemented and user-verified: percentage/fixed coupon CRUD, search/status filter, create/edit/delete, validation and staff permission checks. Coupon reservation, usage-limit enforcement and consumption are now implemented in the Checkout Backend.
9. **Settings** — Implemented; user verification is pending. Verify in this order:
   1. **Shipping Settings** — District/city zones, flat rates, active/inactive state, optional global free-shipping threshold; Admin CRUD and protected backend API. Checkout Backend now calculates shipping from these zones and the free-shipping threshold; DB-backed smoke verification remains pending.
   2. **Notification Preferences** — Store-wide in-app/email category toggles persisted through Settings API and Admin UI. Notification creation and operational email sending consult the relevant preferences. Event producer call sites are not comprehensively wired, so do not claim complete event delivery integration.
   3. **Security Settings** — Persisted security policy and Admin form. Defaults: access token 15 minutes, standard refresh session 7 days, remember-me session 30 days, minimum password length 12, maximum failed login attempts 5, lockout 15 minutes. Enforced in staff token/session and login/password flows. Admin save action appears only when the form is dirty.
   4. **Full Settings verification** — Verify General, Payment Gateway, Shipping, Notification Preferences and Security end-to-end, including permissions, validation, loading/error states, responsive UI, runtime enforcement and migrations.
   - Payment Gateway configuration is part of the existing Settings module, not a separate backend module. Naming is `payment-gateway`; routes use `/settings/payment-gateway`. Credential-like keys are rejected on writes and secret-like legacy settings are stripped from responses. Provider credentials remain server-side environment/secret-manager values.
   - Relevant Prisma migrations have been created but NOT applied. Confirm migration status before using these features against a database.
10. **Full Admin consistency and security audit** — code and static permission audit complete; authenticated role-by-role Settings E2E remains pending against a migrated test database. Work through one audit area at a time without waiting for Settings verification between areas. Batch 1: route authorization and permission catalog completed; Dashboard/Analytics, customer, stock, size-guide, supplier, product, notification, purchase and purchase-return routes protected; brand/category writes protected; staff session endpoints secured. Batch 2: staff/customer JWTs revalidate active database accounts and current staff roles; CurrentCustomer identity extraction fixed; permission-aware page/action gating added to audited Admin screens; guard/JWT strategy tests added. Batch 3: SUPER_ADMIN-only ADMIN account management, no self-role change/self-delete, SUPER_ADMIN privacy, refresh-token revocation on deactivation/deletion, current-role refresh rotation and staff-management tests. Batch 4: purchase financial input validation, conditional PENDING-only update/cancel and Serializable purchase-return approval quantity checks. Backend tests: 14 passing. Critical finding: purchase receiving is deliberately blocked because purchase items are product-linked rather than variant-linked; purchase returns require RECEIVED purchases and cannot currently be created through the normal flow. Variant-level purchase/stock modeling is a required design decision. Batch 5: payment idempotency responses verify customer order ownership; customer IDs are no longer written into the staff User foreign key; manual payment settlement is CASH-only and conditional from PENDING; refunds link to original payments and use Serializable balance checks. Backend Jest: 17 tests passing. Gateway settlement/refund execution remains deferred pending verified provider workflows. Batch 6: removed stock writes from product variant CRUD and routed all stock changes through STOCK_UPDATE; stock adjustments are atomic/Serializable and reject negative balances; variant/product deletion is blocked while stock is positive; variant generation capped at 500; Products pages now gate reads/actions by permission and broken category/brand/size-guide links were removed. Backend Jest: 21 tests passing; backend/Admin production builds pass. Batch 7: catalog product/image/option/variant mutations now record the staff actor; image URL/publicId updates are paired; invalid UUID parsing removed from image IDs; product/category/brand references reject soft-deleted records; product/variant deletion is blocked while stock remains; Products, Purchase Create and Permissions pages now gate reads/actions. Backend Jest: 21/21 and backend build pass. Batch 8: category/brand/supplier/customer mutations now attribute the acting staff user; customer deleted records can be listed/restored; customer soft deletion revokes sessions and clears outstanding reset/verification tokens; email changes invalidate prior tokens; avatar/image URL and Cloudinary public ID updates are paired. Batch 9: staff invitation now sends a one-time password setup link; staff/customer forgot-password is non-enumerating; reset and verification tokens are single-use and active-account-bound; reset revokes sessions; refresh/logout token consumption is atomic and customer bcrypt argument order is fixed. Backend Jest: 26/26 across 11 suites; backend build passes. Batch 10: General Settings, Notification Preferences, Shipping, Security and Payment Gateway pages gate reads with SETTING_READ, skip protected queries without permission and hide/disable mutations without SETTING_UPDATE; gateway cards, toggles, empty states and dialogs are read-only for non-editors. Admin production build passes. Batch 11: staff refresh rotation now atomically consumes old token and creates replacement in one Serializable transaction; login token persistence rechecks account status and password hash to close password-reset races; UserJwtStrategy requires verified staff accounts. Backend Jest: 26/26 across 11 suites and backend build pass. Batch 12: role-permission assignment is SUPER_ADMIN-only at the service boundary; Admin edit action is SUPER_ADMIN-only; `/permissions/me` requires authentication but not PERMISSION_READ so all staff can bootstrap their own permission state. Backend Jest: 28/28 across 12 suites; backend and Admin builds pass. Batch 13: CreateActivityLogService can write through the caller transaction; order transitions/cancellations, purchase changes, purchase-return actions and payment status/refund creation now record actor audit entries atomically. Product/variant deletion and option removal/type changes are blocked when stock or cart/order/variant references could damage history or stock restoration. Purchase receiving remains blocked pending variant-linked purchase items. Backend Jest: 28/28 across 12 suites; backend build passes. Batch 14: paid orders cannot be cancelled while refund settlement is unsupported; Admin hides the action and backend independently checks order/payment records. Payment updates prevent duplicate paid transactions and recalculate order payment state across all attempts. Backend Jest: 30/30 across 12 suites; backend/Admin builds pass. Batch 15 (2026-11-19): remaining Settings actor attribution is now transactional for General, Payment Gateway, Shipping, Notification Preferences and Security; Size Guide create/update/delete now couple actor audit records transactionally. Discount delete was verified transactional; Banner DB deletion and audit now commit before external Cloudinary cleanup. Verification: backend build PASS, 29 tests across 11 files PASS, Admin build PASS (43 routes), backend diff check PASS. Batch 16: Discount create/update, Banner create/update, Category/Brand/Supplier/Customer create/update/delete/restore now write actor-attributed audit records in the same Prisma transaction as their mutations. Cloudinary cleanup for Banner/Brand/Customer occurs after DB commit. Cloudinary upload signatures require staff JWT and folder-specific create/update permission; unsupported folders are denied and signature responses are no-store. Shipping zone whitespace normalization fixed. Admin sidebar parent groups remain visible when a user has an allowed child action; Create Purchase navigation added. Verification: backend build PASS; Vitest 14 files / 43 tests PASS; Admin build PASS (43 routes); Admin typecheck PASS. Runtime unauthenticated checks: Settings pages redirect to login; Settings APIs and Cloudinary signature API return 401. Admin ESLint now runs with React 19.2.8 explicitly configured; changed Admin files lint clean, while full-project lint reports 20 existing errors and 61 warnings in other Admin files. Authenticated role-by-role Settings E2E remains unverified without a test session and migrated test DB. Purchase receiving remains blocked on variant-linked purchase item modeling; payment settlement/refund remains provider-adapter/callback dependent.

### Completion gate

- Inspect the feature's backend controller/service/DTO/schema, Admin API/types/schema/components and neighboring patterns before editing.
- Preserve established feature-first structure and existing user changes.
- Implement real API integration, permission-aware actions, validation and responsive loading/error/empty states.
- Run relevant typecheck/build/tests and `git diff --check`.
- Update `PROJECT_CONTEXT.md`, `PROJECT_ARCHITECTURE.md` and this roadmap after material implementation changes.
- Report actual checks and limitations; leave changes uncommitted unless asked.

## Milestone C — Storefront checkout integration (after Admin)

The user has explicitly directed that Storefront work begin. Read `storefront/PROJECT_REQUIREMENTS.md` before implementation; it is the persistent source of truth for architecture and acceptance requirements.

Confirmed client/server data architecture:
- Next.js App Router Server Components + Native Fetch for server-side and SEO-critical data.
- TanStack Query for client-side server state (API cache, mutations, refetching).
- Zustand for client-only UI state; do not duplicate backend-owned cart, wishlist, customer or order records in Zustand.
- Do not add Redux Toolkit/RTK Query unless the user changes this decision.

Implementation sequence:
1. Inspect Storefront's own Git status and installed Next.js 16.4 documentation; verify the shadcn preset setup and baseline build/typecheck.
2. Build root layout, shadcn design tokens/components, independent Light/Dark/System theme and query provider.
3. Implement tenant-aware typed server/browser API clients, customer auth/cookie handling, safe caching and normalized errors.
4. Implement per-store SEO/social metadata, canonical URLs, Open Graph/Twitter, JSON-LD, sitemap and robots.
5. Implement server-rendered homepage, catalog, categories, search and product details.
6. Implement cart, wishlist, customer auth/account, checkout and order confirmation against verified NestJS backend contracts.
7. Add consent-aware GTM/GA4, Meta Pixel + secure server-side CAPI, Google Ads conversion tracking; TikTok Pixel can follow later. Ensure event deduplication and per-store isolation.
8. Complete responsive/accessibility/performance, SEO/social crawler and tracking QA, tests and production build.

Work one vertical slice at a time. Do not install all planned packages upfront; add dependencies when implementing the relevant foundation/feature. Preserve existing user changes and do not commit/push unless asked.

## Milestone D — Platform hardening and release readiness

- Complete bKash/SSLCommerz sessions, callback/webhook signature verification, idempotency and refund flows.
- Add domain/integration tests for auth, permissions, cart, orders, stock, payments, returns, notifications and mail.
- Reconcile backend `.env.example` mismatch (`PRISMA_DATABASE_URL` vs code's `DATABASE_URL`) without exposing secrets.
- Add health/readiness checks, structured logs, rate limits, monitoring and deployment runbooks.

## Explicitly out of scope unless requested

Google OAuth / Google Calendar is not an evidenced core CommerceOS requirement. Do not prioritize it unless the product owner explicitly asks.


### 2026-11-19 — Permission guard regression coverage
- Added a multi-permission AND-semantics regression test for `PermissionsGuard`; backend suite now passes 44 tests across 14 files and backend build passes.
- Still pending: authenticated role-by-role Settings E2E against a migrated test database. No migration or DB write was run.


### 2026-11-19 — Payment/infrastructure architecture scaffold
- Backend technical integrations are being separated from `common`: Prisma now lives in `src/infrastructure/database`, Cloudinary in `src/infrastructure/storage/cloudinary`, with temporary re-export facades at the former common paths.
- Payment domain stays under `src/modules/payments`; Strategy contract/factory belong there, while bKash and SSLCommerz concrete strategies/clients/configuration live under `src/infrastructure/payment-gateways`.
- The payment files created in this step are empty scaffolding; provider sessions, callback verification, settlement and refunds are still unimplemented. Next implementation: shared Strategy contract/factory, then SSLCommerz sandbox session and verification flow.


### 2026-11-19 — Direct Prisma infrastructure imports
- Removed `src/common/prisma/` completely. All backend application imports and Vitest mocks now reference `src/infrastructure/database/prisma.service.js` or `prisma.module.js` directly; common guards/mail/strategies also use the infrastructure path.
- No compatibility facade remains under `common/prisma`; `common/` is reserved for cross-cutting application code.
- Cloudinary imports were also migrated to `src/infrastructure/storage/cloudinary` and its nested `services/`, `controllers/`, `guards/` and `types/` folders as part of keeping the infrastructure move buildable.
- Verification after the direct-import migration: backend `npm run build` PASS; `npm test -- --run` PASS (14 files / 44 tests); `git diff --check` PASS. No migration, seed, database write, commit or push.

### Architecture cleanup — infrastructure naming
- Completed: email integration is under `backend/src/infrastructure/messaging/email` (`EmailModule`, `EmailService`); Prisma-backed database access is exposed by `DatabaseModule` while the ORM adapter remains `PrismaService`.
- Next: continue with payment gateway strategy implementation under the established infrastructure/domain boundary.

### 2026-11-19 — Infrastructure migration closeout
- Completed direct imports for Prisma generated client and removed `src/lib/` and `src/common/prisma/`; database module/service live under `src/infrastructure/database`.
- Email delivery and Cloudinary integrations are located under `src/infrastructure/messaging/email` and `src/infrastructure/storage/cloudinary` respectively. `common/` remains for cross-cutting application concerns.
- Added payment domain/gateway scaffolding under `src/modules/payments` and `src/infrastructure/payment-gateways`. This is not a working gateway integration: session creation, signature-verified callbacks, settlement and refunds remain next implementation work.
- Latest backend checks: build PASS; Vitest 14 files / 44 tests PASS; ESLint PASS; diff check PASS. No database migrations or writes were performed.

### 2026-11-20 — Admin Profile page completed
- Added the Admin self-service profile route, personal details/avatar editing, account metadata and password-change form.
- Added the staff-only self-profile API and user-scoped Cloudinary avatar upload signatures; profile updates are actor-audited transactionally.
- Verification: backend build PASS; Vitest 17 files / 53 tests PASS; changed backend ESLint PASS; Admin typecheck/build PASS; changed Admin ESLint PASS; both app diff checks PASS.
- No migrations, database writes, commits or pushes. Continue with remaining Admin completion work; do not begin Storefront until the Admin milestone is explicitly declared complete.


### 2026-11-20 — Storefront architecture and requirements approved
- User directed that Storefront work begin. Replaced the former Admin-first blocker with Storefront as the current milestone; the Admin code/static permission audit is complete, while authenticated role-by-role Settings E2E remains a known unverified gap.
- Recorded `storefront/PROJECT_REQUIREMENTS.md` as the Storefront source of truth. Confirmed Native Fetch + Next.js Server Components for server-side/SEO data, TanStack Query for client server-state, and Zustand for client-only UI state; no Redux Toolkit/RTK Query unless the user changes the decision.
- Added SEO, social sharing, per-store marketing tracking, Meta Pixel/CAPI, GA4/GTM, Google Ads, consent, event deduplication, theme, security and implementation sequence requirements.
- No application source changes, dependency installs, builds, tests, migrations, commits or pushes.

### 2026-11-28 — Development DB migration reset/deploy completed (explicit user approval)
- User explicitly approved applying/deploying migrations and confirmed this is development data where loss is acceptable.
- The earlier Prisma history mismatch was caused by a DB-only migration `20261122120000_simplify_banner_content` absent from the local migration chain. Because the target is the disposable local development DB (`commerceos` on `localhost:5432`) and the user approved data loss, reset the dev schema from the authoritative local migration chain instead of fabricating historical SQL.
- `pnpm exec prisma migrate reset --force`: PASS. This dropped/recreated the local development schema and applied all 49 local migrations, including `20261128100000_add_checkout_lifecycle`. The checkout migration now uses Checkout.customer `ON DELETE RESTRICT` in line with the schema and customer hard-delete policy.
- `pnpm exec prisma migrate deploy`: PASS; no pending migrations.
- `pnpm exec prisma migrate status`: PASS; database schema is up to date.
- `pnpm exec prisma db seed`: PASS. The current seed entrypoint populated development staff/customer/settings and existing Admin test fixtures (order-return/email/cart/wishlist). It does not currently seed catalog products/categories/brands because those calls are commented out in prisma/seed/index.ts. Payment gateway option defaults are included in migration `20261127150000_seed_payment_gateway_options`; shipping settings are covered by seedSettings.
- Important: this was a destructive reset of local dev data, explicitly approved by the user. No production or remote deployment was performed; only local development DB migration deployment. No app hosting target/deployment pipeline was specified.
- Backend remains in Milestone A until DB-backed checkout smoke tests are run: COD, Stripe success, duplicate webhook, async failure, expiry, late-payment re-reservation/refund, coupon usage cap, recovery email, plus verification of gateway/shipping settings and API documentation. Next action is to build/run those DB-backed smoke checks against the freshly migrated and seeded local DB. Admin UI and Storefront remain blocked until Backend completion.


## Current next actions — Backend checkout completion (2026-11-28)
1. Run the new idempotent shipping/address seed against the local development database, then re-run `scripts/checkout-db-audit.ts` to verify checkout prerequisites.
2. Build DB-backed integration coverage for COD, Stripe paid webhook + duplicate delivery, async failure, expiry, late payment inventory/coupon re-acquisition/refund, coupon usage cap and recovery email. Use Stripe test/mocked provider behavior; do not expose credentials.
3. Verify gateway settings, shipping-zone/free-shipping behavior and Swagger/API contract.
4. Run Prisma migration status/validate/generate, TS, unit + e2e tests, build, lint and diff review.
5. Only mark Backend complete after those gates pass; then proceed to Admin abandoned-checkout management. Storefront remains last.

## Latest milestone status — Checkout-first flow (2026-11-28)
**Status: Completed locally**
- Backend lifecycle, local DB migration/seed, DB-backed smoke scenarios, unit/build/type/lint checks are complete. See `CHECKOUT_ARCHITECTURE.md` and `PROJECT_CONTEXT.md` for exact verification and limitations.
- Admin abandoned-checkout management is implemented at `/dashboard/checkouts` with ORDER_READ/ORDER_UPDATE permission boundaries.
- Storefront checkout initiation, COD/Stripe hosted checkout routing, success polling and cancel/release return flow are implemented. COD and Stripe are the only supported checkout payment modes; Stripe is intentionally disabled by default in the local gateway settings.
- The DB smoke test uses a fake Stripe adapter and fake email sender. Real Stripe sandbox/CLI verification remains a separate external gate requiring test credentials and an enabled Stripe test gateway. Do not enable real providers or initiate real-money transactions without explicit instruction.
- Next product milestone is not another checkout rewrite: first complete a real Stripe test-mode round trip when credentials are configured, then decide the next Storefront roadmap slice with the product owner.
