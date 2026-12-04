# CommerceOS — Architecture & Codebase Map

Original audit baseline: 2026-11-28  
Current source verification: 2026-12-04
This document is a navigation index plus a record of verified findings. It is not a claim that every source line has been exhaustively reviewed. Use targeted file inspection before modifying any feature.

## 1. Repository layout

```text
CommerceOS/
├── backend/       NestJS API, Prisma schema/migrations/seeds
├── admin/         Next.js operations dashboard
├── storefront/    Next.js customer shop
├── AGENTS.md
├── PROJECT_CONTEXT.md
├── PROJECT_ARCHITECTURE.md
└── ROADMAP_NEXT.md
```

Each app is a separate package/repository with its own `.git` directory. Working-tree status is checked at the end of each implementation batch.

## 2. Backend

### Stack and bootstrap
- NestJS 11, TypeScript, Prisma 7, PostgreSQL using `@prisma/adapter-pg`.
- JWT + Passport, bcrypt, class-validator/class-transformer, Joi config validation.
- Nodemailer via `@nestjs-modules/mailer` and Handlebars templates.
- Cloudinary uploads, Swagger, cookie-parser.
- `src/main.ts`: global validation pipe (`whitelist`, `transform`, `forbidNonWhitelisted`), `/api` prefix and URI versioning, credentialed CORS, optional Swagger.
- `src/app.module.ts`: registers feature modules and a global audit-context interceptor. No global APP_GUARD is registered in the inspected module.

### Shared infrastructure
- `src/infrastructure/database`: `DatabaseModule` owns the Prisma-backed `PrismaService`; the Prisma 7 generated client is stored at `src/infrastructure/database/generated/prisma` (configured in `prisma/schema.prisma`). All application, test-mock and seed imports target the infrastructure-generated client directly; `src/lib/` has been removed.
- `src/infrastructure/messaging/email`: `EmailModule`/`EmailService`, Nodemailer transport, delivery templates and email-log persistence.
- `src/infrastructure/storage/cloudinary`: upload signature/controller/service.
- `src/common/guards`, `strategies`, `decorators`: separate user/customer JWT and permission/role primitives. `common/` is reserved for cross-cutting application concerns, not external integrations.
- `src/common/audit`: AsyncLocalStorage-style request audit context and interceptor.
- `src/config`: app/auth/bcrypt/cloudinary/CORS/database/logger/mail/Swagger configs and Joi env schema.

### Feature modules
`src/modules` includes:
- `auth`: separate user and customer login/register/refresh/logout/password reset/email verification flows.
- `users`, `customers`, `permissions`: staff/customer management and role permissions.
- `catalog`: products, product images/options/variants, brands and categories; separate admin/store product controllers plus the existing public `StoreProductsController` for product listing, details and homepage-specific product sections. New Arrivals has its own query DTO/service and shares the store product response mapper.
- `inventory/stocks`: stock reads and manual adjustments.
- `carts`: customer cart CRUD plus a staff-only, read-only Admin cart overview (`GET /admin/carts`) protected by `UserJwtAuthGuard`, `PermissionsGuard` and `CART_READ`.
- Product variant creation/update no longer accepts stock quantities; stock mutations are isolated to STOCK_UPDATE-protected stock adjustment APIs. Stock adjustments use atomic increments and Serializable transactions; variants/products with positive stock cannot be deleted until stock is adjusted to zero through the Stock module. Variant combination generation is capped at 500. Catalog product/image/option/variant mutations now record the authenticated staff actor in Activity Logs. Product Image endpoints do not UUID-parse their identifiers; image URL and Cloudinary public ID replacements are paired.
- `orders`: order lifecycle and order returns.
- `purchases`, `purchase-return`, `suppliers`: supplier purchasing and return lifecycle. Purchase create/update/cancel now validate financial inputs and use conditional PENDING-only state writes. Purchase receiving is deliberately blocked because PurchaseItem references Product rather than ProductVariant; it cannot safely update variant stock. Since purchase returns require RECEIVED purchases, the return-create workflow is currently unreachable through normal APIs. Purchase-return approval now uses a Serializable transaction for cumulative return-quantity checks; completion still lacks safe variant-level stock decrement semantics.
- `payments`: payment records/refunds, provider-neutral application ports and strategy registry. Stripe's concrete SDK adapter lives under infrastructure. Payment Gateway configuration is consolidated inside the existing `settings` module; Admin/backend naming is `payment-gateway`.
- `banners`, `size-guides`, `settings`, `notifications`, `activity-logs`, `emails`, `dashboard`, `analytics`.

### Database model organization
- `prisma/schema.prisma` configures the generated client and PostgreSQL datasource.
- Models are split into `prisma/models/*.prisma`: user/access, customer, catalog, product, variant, order/cart/returns, purchase/supplier/returns, payment/gateway config, system/audit/notifications/settings/banners.
- Migrations live in `prisma/migrations`; seeds live in `prisma/seed`.
- `discount.prisma` defines coupon-code discounts (PERCENTAGE/FIXED), unique codes, minimum order threshold, optional percentage cap, validity dates, optional total usage cap and staff audit relations. Checkout validates eligible codes, atomically reserves usage capacity, consumes the reservation when an order is finalized, and releases it when a pending checkout is cancelled or expires. Verify the current migration state and database-backed acceptance tests before release.

### Important backend observations
- Authentication is split between `UserJwtAuthGuard` and `CustomerJwtAuthGuard`; permission checks are an additional `PermissionsGuard`.
- The root module does not apply authentication globally. Protected Admin controllers explicitly apply UserJwtAuthGuard + PermissionsGuard with method-level permission metadata; public catalog GETs and store/products remain intentionally public. Cloudinary upload-signature generation is staff-authenticated and guarded by folder-specific create/update grants (including an allow-list; unsupported folders are denied). Permission checks are backed by current database role grants; SUPER_ADMIN is the only unconditional bypass. Authenticated role-by-role Settings E2E remains pending against a migrated test database.
- Product store read controller is public by design; admin writes must not be.
- Order creation uses a Prisma transaction, Decimal arithmetic, duplicate line validation, product/variant validation and conditional variant stock decrement. Stock is represented on ProductVariant.
- Customer cart add/get/update/remove/clear endpoints are now protected by `CustomerJwtAuthGuard`; customer identity is taken from `@CurrentCustomer('id')`. Admin cart listing is isolated in a separate staff-only controller to avoid mixing customer and staff authentication.
- Payment records, refund workflows and gateway configuration remain owned by their existing feature modules. Checkout-first online processing is implemented separately from Order-based payment reporting. `modules/payments/strategies` owns provider-neutral application ports and strategy registration; `infrastructure/payment-gateways/stripe` implements the Stripe adapter and contains Stripe SDK session, signature, balance and refund calls. Checkout consumes normalized provider events and owns idempotent Order/Payment settlement. The staff refund service reserves a refund and cancellation intent, submits eligible Stripe refunds, and reconciles asynchronous outcomes through verified refund webhooks; order cancellation and stock restoration occur only after all captured payments are fully refunded. SSLCommerz, bKash, Nagad and Rocket are not implemented/available for hosted checkout or automatic refunds. Gateway balance reporting is a separate capability under `modules/payments/contracts`; Stripe is the implemented balance adapter. Balance GET endpoints read stored snapshots; the Admin Refresh action fetches and records a new snapshot. Scheduled balance sync is disabled. See `docs/architecture/payment-gateway-balances.md`.
- Discount CRUD is implemented, and the checkout service applies eligible coupon codes with atomic usage-limit reservation/consumption and release handling. This replaces the 2026-11-19 CRUD-only status recorded in the historical Discounts integration note below.
- Backend `.env.example` names `PRISMA_DATABASE_URL`, while `src/config/env.validation.ts`, `src/config/database.config.ts`, `PrismaService` and `prisma.config.ts` use `DATABASE_URL`. Reconcile the example without inspecting real secret files.

## 3. Admin dashboard

### Stack
- Next.js 16.3, React 19, TypeScript, Tailwind 4, Redux Toolkit + RTK Query, React Hook Form, Zod, TanStack Table, Recharts, shadcn-style UI components.
- `src/lib/api/base-api.ts`: RTK Query base API, cookie credentials, mutex-protected refresh flow, API tags.
- `src/store`: Redux store, auth/notification/UI slices and providers.
- `src/proxy.ts`: protects `/dashboard/:path*` by checking whether `user_access_token` cookie exists; this is a presence check, not token validation. API must enforce auth independently.
- `src/config/navigation.config.ts` and `permissions.config.ts`: dashboard navigation and permission names.
- `src/features/*`: feature-oriented API, types, schemas and UI components.
- `src/app/(dashboard)/dashboard/*`: route entrypoints.

### Feature coverage in route inventory
Routes exist for activity logs, analytics, banners, brands, carts, categories, customers, emails, employees, notifications, orders, payments, permissions, products, purchase returns, purchases, returns, settings, size guides, stock, suppliers and users.

### Important admin observations
- `OrdersContent` has a paginated/searchable/filterable order table, detail dialog, status progression and cancellation workflow. `NotificationsContent` has a permission-aware inbox. `EmailsContent` now has a paginated delivery-log table, status filter and details dialog; backend logs actual mail attempts and exposes read-only endpoints behind `EMAIL_READ`. Retry is intentionally unsupported because no safe replay payload is stored. `EmployeesContent` now reuses the staff user contracts for a paginated manager/employee directory and employee creation via a dedicated `POST /users/employees` contract that restricts roles to MANAGER/EMPLOYEE. The backend user list supports a staff-only filter and all user-management routes enforce staff JWT plus USER_* permissions.
- `PaymentsContent` provides a paginated/searchable payment and refund transaction table with method/status/type filters and a lazy-loaded detail dialog. The Admin transaction ledger remains read-only; the order/payment refund action uses the backend refund workflow. Stripe hosted-session creation, verified webhook settlement, staff-initiated Stripe refunds and asynchronous refund-status reconciliation are implemented. Other online payment gateways are not operational.
- `ReturnsContent` provides a permission-aware, paginated/searchable order-return table with status filters, lazy-loaded details, and ORDER_UPDATE-gated approve/reject/complete actions. Backend decisions are staff-JWT protected: approve/reject only PENDING returns; complete only APPROVED returns. Approval checks cumulative approved/completed quantities against the ordered quantity using a serializable transaction. Rejection requires a reason and records actor/time. Completion records actor/time and restores stock only for tracked product variants in the same transaction. Order-return approval/rejection/completion is separate from payment refunds. Completing an order return restores the returned tracked variant stock, but this return workflow does not itself issue a gateway refund; the separate staff payment-refund workflow supports Stripe. A migration adds rejection/completion audit fields; it must be applied in the target database before using these endpoints.
- The Carts dashboard is implemented as a read-only active-cart overview backed by a staff-protected paginated API. `CART_READ` exists in Admin and backend permission configuration; its migration must be applied before use. Discounts now has a staff-protected CRUD API and Admin coupon management screen; the new discounts migrations must be applied before use. Checkout now validates coupon eligibility, reserves usage capacity atomically, consumes it when the order is finalized, and releases it when checkout is cancelled or expires.
- Settings includes General, Payment Gateway, Shipping, Notification Preferences and Security UI/API surfaces. Mutations in all five settings areas persist actor-attributed Activity Logs in the same Prisma transaction; Size Guide create/update/delete do the same. Banner, Discount, Category, Brand, Supplier and Customer mutations also couple actor audit entries to their database mutations. `GET/PATCH /settings`, `/settings/payment-gateway`, shipping settings and security settings use staff JWT plus dedicated `SETTING_READ/SETTING_UPDATE`; Notification Preferences are also exposed through the Settings module. Gateway settings reject credential-like keys on writes and strip legacy secret-like keys from responses. Payment Gateway is not a separate backend module: its controller, service, DTOs and utility are registered directly in `SettingsModule`. The Admin feature path is `features/settings/components/payment-gateway/` and API/type files use `payment-gateway` naming. Shipping supports district/city zones and an optional free-shipping threshold; the checkout service calculates the shipping fee from the customer's destination and server-side checkout subtotal. Notification Preferences persist category toggles for in-app/email; notification creation and operational email sending consult them, but event producer call sites are not comprehensively wired. Security Settings persist and enforce staff access/refresh token lifetimes, remember-me session lifetime, minimum password length, failed-login threshold and lockout duration. Save appears only when the Security form is dirty. Relevant Settings migrations have been created but have NOT been applied.
- The backend has no global staff-authentication guard. The Admin security audit therefore applies UserJwtAuthGuard + PermissionsGuard at controller/method level. Dashboard/Analytics, customers, stock, size guides, suppliers, Admin product CRUD/images/options/variants, notifications, purchases and purchase returns are now protected. Brand/category write methods are protected while GET catalog reads remain public for storefront use; store/products is intentionally public. Staff logout/logout-all/change-password now require UserJwtAuthGuard.
- The Prisma Permission enum is being reconciled with Admin permissions.config.ts. Dashboard/Analytics, Customer, Category, Brand, Product Restore, Supplier, Cart and Notification permissions were added with ordered enum/grant migrations. The Admin permission group UI now includes the missing feature groups and Product Restore. Do not use new guarded routes with an existing database until the corresponding migrations and permission grants have been applied.
- Staff/customer JWT strategies now re-check the current database account on each protected request and reject inactive/deleted accounts; the staff strategy also refreshes role/name/email from the database so stale JWT role claims cannot retain old privileges. CurrentCustomer now reads Passport's request.user payload.
- Refresh/logout token consumption is conditional and atomic for staff and customers, preventing concurrent reuse; staff refresh rotation consumes the old token and creates the replacement in one Serializable transaction. Initial login token persistence rechecks active account and expected password hash inside a Serializable transaction, preventing stale-password login races. CustomerRefreshTokenService uses bcrypt compare with plaintext first. Password reset and email-verification tokens are single-use, require active accounts and are invalidated when email changes or accounts are deactivated/deleted. Forgot-password responses do not reveal whether an account exists.
- Staff invitation creates a one-time password-setup token and sends a welcome email with a setup link; completing password setup also verifies the staff email and revokes any existing sessions. Customer soft deletion revokes refresh sessions and removes outstanding reset/verification tokens.
- Customer list queries can explicitly retrieve soft-deleted customers for restore; default listing excludes them. Customer profile changes and catalog/customer/supplier mutations record the acting staff ID in Activity Logs. Avatar/image URL and Cloudinary public ID updates are paired to prevent mismatched asset references. Admin General Settings and Payment Gateway pages gate reads by SETTING_READ and mutations by SETTING_UPDATE; read-only users can inspect but cannot change gateway configuration. Role permission assignments are SUPER_ADMIN-only at the service boundary to prevent a user with PERMISSION_UPDATE from granting privilege-escalating permissions to other roles. Authenticated users can read their own effective permissions without requiring PERMISSION_READ. CreateActivityLogService supports the caller's Prisma transaction; order, purchase, purchase-return and payment status mutations now persist audit records atomically. Product/variant deletion and option deletion/type changes are blocked when active cart/order/variant references could break historical data or later stock restoration. Purchase receiving remains blocked until PurchaseItem is linked to a product variant. Paid orders cannot be cancelled until refund settlement exists; payment status updates prevent duplicate paid transactions and derive order paymentStatus from all payment attempts.
- Staff account management is least-privilege: only SUPER_ADMIN can create/assign/manage ADMIN accounts; ADMIN cannot modify or delete other ADMIN accounts, cannot change its own role, and cannot delete itself. Non-SUPER_ADMIN user lists/details do not expose SUPER_ADMIN accounts. Deactivation/deletion revokes active refresh sessions; refresh rotation revalidates the current active user and role.
- The Admin UI uses the shared PermissionDenied state and gates read/create/update/delete actions for audited catalog, customer, user, employee, size-guide, dashboard, analytics and Settings pages. Sidebar parent groups remain visible when at least one child action is allowed, so create-only users can reach their permitted create routes. Role permission editing is hidden without PERMISSION_UPDATE and cannot target SUPER_ADMIN.
- This is an in-progress audit, not a completed authorization certification: staff role escalation, remaining UI page/action coverage, purchase/return invariants, service ownership rules and additional focused authorization tests still require review.
- `src/proxy.ts` only checks cookie presence. Do not treat this as API authorization.
- The backend Orders controller now uses `UserJwtAuthGuard` + `PermissionsGuard` with per-route ORDER_CREATE/READ/UPDATE permissions. Order status changes follow PENDING → CONFIRMED → PROCESSING → SHIPPED → DELIVERED; shipped/delivered orders cannot be cancelled.

## Checkout lifecycle (active redesign)

- Canonical lifecycle and implementation handoff: `CHECKOUT_ARCHITECTURE.md` at the repository root.
- Backend feature module: `backend/src/modules/checkouts`; provider-neutral application contracts/factory are in `backend/src/modules/payments/strategies`, while Stripe SDK/session/signature/refund integration is in `backend/src/infrastructure/payment-gateways/stripe`.
- Online checkout attempts do not create Orders or Payment rows. Only the verified, idempotent Stripe settlement transaction creates an Order, OrderItems and PAID Payment. COD creates the Order immediately and marks Checkout completed.
- Inventory holds continue to use the existing StockReservation services: stock is decremented when a reservation is created, restored on release, and not decremented again on consume.
- Implementation order is Backend completion → Admin abandoned-checkout management → Storefront checkout UX.

## 4. Storefront

### Stack and structure
- Next.js 16 App Router, React 19, TypeScript and Tailwind CSS 4.
- `app/` contains route entrypoints; `features/` contains feature-specific APIs, components, hooks, schemas, types and state.
- `lib/api/base-api.ts` provides browser API requests and `lib/api/server-api.ts` supports server-side fetching.
- `providers/` configures TanStack Query and theme behavior; Zustand stores transient customer/cart UI state.
- `proxy.ts` gates customer account routes based on customer cookie presence. Backend guards and ownership checks remain the security boundary.

### Implemented customer journeys
- Public discovery: homepage, product listing/details, category and brand pages, search, product filters and order tracking.
- Shopping: guest/authenticated cart, stock-aware quantity handling, wishlist, address-aware checkout, promo-code validation and payment selection.
- Customer identity: registration, login, email verification, password reset/change, profile, addresses and account deletion.
- Customer account: orders/details/documents, returns, payment history, coupons, notifications, settings and wishlist.
- AI assistant: guest product discovery and public order tracking, with authenticated customer-scoped tools enforced by backend authorization.

### API and rendering behavior
- Public catalogue pages use server-side fetching; product listing requests are cached with a 60-second revalidation interval.
- Browser API calls use the same-origin `/api/v1` proxy and cookie credentials; server-side calls use the configured backend origin.
- Cart operations synchronize remote customer cart state with local guest-cart state. The backend remains authoritative for stock, prices, checkout totals and order creation.


## 5. Build/test baseline (2026-11-18; historical baseline, not a current full-repository audit)

| App | Check | Result |
|---|---|---|
| backend | `pnpm build` | Pass |
| backend | `pnpm test --runInBand` | Pass, but only one trivial placeholder test |
| admin | `pnpm typecheck` | Pass |
| admin | `pnpm build` | Pass |
| storefront | `pnpm build` | Fail: zero-byte addresses page is not a module |

Current backend verification (2026-11-19): production build passes; Vitest passes 14 files / 44 tests; ESLint passes; `git diff --check` passes. Authenticated role-by-role Settings E2E remains pending because no test session/migrated test database was provided.

## 6. Suggested architectural priorities
1. Enforce authentication and authorization at every protected API boundary; add regression tests.
2. Implement storefront as an end-to-end customer journey using existing public product, customer auth, cart, order and payment API contracts.
3. Complete payment provider integration only after defining secure credential storage, session creation, callback/webhook verification and idempotent status transitions.
4. Complete missing admin order/payment/notification/return workflows and reconcile nav routes.
5. Define discount domain/schema/API/UI or remove unsupported references until it is planned.
6. Expand domain tests and update configuration examples.

## 7. Session workflow
Use `PROJECT_CONTEXT.md` as the fast handoff and this file for orientation. When working on a feature, inspect its exact controller/service/DTO/model/API/UI/tests and direct dependencies only. Update these docs after discoveries or material changes.

### Discounts integration status (2026-11-19)
- Discounts is registered in AppModule, backed by the Prisma Discount model and User creator/updater relations, with staff JWT + DISCOUNT_* permission checks and Admin RTK Query CRUD.
- Admin navigation places Discounts under Marketing beside Banners, not Catalog.
- The module is currently configuration/CRUD only: cart/order checkout does not yet apply coupon codes, and usageLimit is not counted or enforced. Do not describe the module as a complete redemption workflow.


## 8. Infrastructure and payment architecture update (2026-11-19)
- New infrastructure ownership: `src/infrastructure/database/` contains the Prisma module/service; `src/infrastructure/storage/cloudinary/` contains Cloudinary module, service, controller, upload guard, types and DTOs. `src/common/` remains for application-wide guards, strategies, decorators, interceptors, filters, pipes, interfaces, constants and utilities.
- No compatibility facades remain under `src/common/prisma/` or `src/common/cloudinary/`; application imports use `src/infrastructure/...` directly.
- Payment application contracts, strategy token and registry/factory live in `src/modules/payments/strategies`; generic monetary conversion lives in `src/modules/payments/utils`. The Stripe SDK client and `StripePaymentGatewayAdapter` live in `src/infrastructure/payment-gateways/stripe`.
- Dependency direction follows Dependency Inversion: application contracts do not import infrastructure; provider adapters import and implement application-owned ports. `PaymentModule` is the composition boundary that imports `StripeGatewayModule` and registers its adapter collection.
- Checkout services consume normalized `CheckoutPaymentEvent` and `CheckoutPaymentSession` values. Stripe SDK types are translated inside the infrastructure adapter and do not leak into Checkout settlement services. Only Stripe currently has a complete online adapter; other provider enum values remain unavailable.


### 2026-11-19 — Direct Prisma infrastructure imports
- Removed `src/common/prisma/` completely. All backend application imports and Vitest mocks now reference `src/infrastructure/database/prisma.service.js` or `prisma.module.js` directly; common guards/mail/strategies also use the infrastructure path.
- No compatibility facade remains under `common/prisma`; `common/` is reserved for cross-cutting application code.
- Cloudinary imports were also migrated to `src/infrastructure/storage/cloudinary` and its nested `services/`, `controllers/`, `guards/` and `types/` folders as part of keeping the infrastructure move buildable.
- Verification after the direct-import migration: backend `npm run build` PASS; `npm test -- --run` PASS (14 files / 44 tests); `git diff --check` PASS. No migration, seed, database write, commit or push.

### 2026-11-19 — Consolidated backend cleanup and verification
- Normalized generated Prisma Client imports across backend source, Vitest mocks and seed modules to `src/infrastructure/database/generated/prisma`; removed `src/lib/` and the former `src/common/prisma/` implementation.
- Completed infrastructure relocation for Prisma/database, email delivery and Cloudinary storage. `DatabaseModule` exposes `PrismaService`; email delivery is provided by `EmailModule`/`EmailService`.
- Payment strategy architecture is implemented for Stripe hosted checkout and Checkout settlement. Admin-initiated refund request settlement and other online providers remain incomplete; do not mark them available until their end-to-end flows are implemented and tested.
- Latest verification: `npm run build` PASS; `npm test -- --run` PASS (14 files / 44 tests); `npm run lint` PASS; `git diff --check` PASS. No migrations, seed execution or database writes were run.

### Admin profile self-service (2026-11-20)
- Admin `/dashboard/profile` is implemented under `features/profile/`; the existing sidebar profile dropdown links to this route.
- `GET /auth/user/me` returns the authenticated staff member's public profile fields including `publicId` and `createdAt`. `PATCH /auth/user/profile` is protected by `UserJwtAuthGuard` and derives the target user ID exclusively from the JWT; it does not require `USER_UPDATE` and cannot target another account.
- Profile updates support name, phone and paired avatar URL/Cloudinary public ID. The profile mutation and actor-attributed Activity Log share a Prisma transaction. Old Cloudinary assets are cleaned up after commit.
- Signed uploads to the `users` folder are scoped to `rootFolder/users/{authenticatedUserId}`. The self-profile service only accepts a newly assigned public ID from that user's folder; unchanged legacy avatar references are retained. Password changes reuse the existing authenticated change-password workflow and session revocation behavior.
- No schema migration is required.


### Wishlist domain (2026-11-20)
- Backend feature lives at src/modules/wishlists/ and is registered in AppModule. A customer owns one Wishlist; WishlistItem rows link saved Product records and enforce uniqueness per wishlist/product. Customer deletion cascades through the wishlist; product deletion is restricted while a saved reference exists, matching the existing cart/order product-retention policy.
- Customer API routes use CustomerJwtAuthGuard and CurrentCustomer; staff reporting uses a separate AdminWishlistController with UserJwtAuthGuard, PermissionsGuard and WISHLIST_READ. Admin cannot mutate customer wishlist data.
- Admin feature lives at src/features/wishlists/ and route /dashboard/wishlists; it is a read-only searchable/paginated customer wishlist report.
- Migrations 20261120220000_add_wishlists (enum + tables/relations) and 20261120220100_grant_wishlist_permission (ADMIN grant) must be applied before the API is used. They have not been applied as of this note.
- Customer endpoints return product availability separately so existing saved products can still be displayed/removed if a product is unpublished or soft-deleted.

## Checkout-first lifecycle (verified implementation baseline — 2026-11-28)
- Canonical detailed design, invariants, schema inventory, lifecycle flows, migration rules and session-resume checklist: CHECKOUT_ARCHITECTURE.md at the monorepo root. Treat it as authoritative for checkout work.
- Backend implementation is in backend/src/modules/checkouts; Stripe-specific session/signature code remains under backend/src/infrastructure/payment-gateways/stripe; stock reservation logic remains centralized in backend/src/modules/stock-reservations.
- Online checkout creates a Checkout only; verified paid webhook settlement creates Order/OrderItems/PAID Payment atomically. COD creates Order immediately with PENDING order status and COMPLETED Checkout. Abandoned online attempts are not Orders.
- Backend implementation has code-level verification recorded in the canonical handoff (Prisma validate/generate, TypeScript, build, 21 test files / 69 tests, changed-file ESLint and diff check passed). DB-backed verification is still pending; do not mark Backend complete based on unit/build checks alone.
- Migration history blocker found 2026-11-28: read-only prisma migrate status reports local migration 20261128100000_add_checkout_lifecycle pending and database migration 20261122120000_simplify_banner_content missing locally. Last common migration: 20261127200000_link_orders_stock_reservations. Reconcile before any migration apply. Never invent/guess missing historical migration SQL.
- Preserve existing working tree and untracked canonical handoff. No migration apply, database write, commit or push was performed during this audit.

## Checkout lifecycle completion update (2026-11-28)
- The migration-history mismatch described above was resolved on the disposable local development database after the user's explicit approval to reset development data. The local DB now has all 49 local migrations applied, including the checkout lifecycle migration; status is up to date. Do not apply this history to production without a separate production migration plan.
- The shipping/address seed was executed and audited. Development DB now has 4 shipping zones and a default shipping settings row; MANUAL is enabled and online gateways remain disabled.
- Backend checkout-first lifecycle is verified by the DB-backed smoke runner `backend/scripts/checkout-db-smoke.ts`: COD order/payment, Stripe paid settlement/duplicate idempotency, async failure, expiry, late paid/no stock refund, and one-time recovery-email claim. Stripe/email network adapters are faked in this smoke runner. Unit tests: 21 files / 71 tests; TypeScript/build/Prisma/changed-file lint/diff checks pass.
- Admin checkout operations UI and Storefront Checkout-first checkout/success/cancel flows are implemented; both app typechecks, production builds, changed-file ESLint and diff checks pass.
- A live Stripe sandbox round trip remains unverified because Stripe is disabled in the local gateway configuration and no real test-mode provider action was performed. The existing backend e2e suite is only one generic root-route test, not checkout e2e coverage.
- Current implementation order has been fulfilled: Backend → Admin → Storefront. Use CHECKOUT_ARCHITECTURE.md for the complete design and PROJECT_CONTEXT.md for the task log.


## Backend module structure convention (2026-11-28)
- CommerceOS Backend uses feature-first NestJS modules; do not introduce a mandatory `presentation/` or four-layer folder set in every feature.
- Standard feature layout is `src/modules/<feature>/{controllers,services,dto/{requests,responses},interfaces,utils,strategies,processors}` as needed, with the Nest module file at the feature root. Create folders only when they contain real code.
- HTTP controllers belong to their owning feature's `controllers/`. Checkout webhook HTTP handling remains in `modules/checkouts/controllers/`; provider signature verification and provider-event mapping stay in `infrastructure/payment-gateways/<provider>/`.
- Reusable cross-feature framework concerns belong in `common/`; do not create a generic `common/controllers/` or generic webhook controller unless a genuinely shared controller abstraction exists. Provider-specific routes must remain feature-owned.
- Payment strategy contracts/factory/tokens belong in `modules/payments/strategies/`; concrete Stripe integration belongs in `infrastructure/payment-gateways/stripe/`.
- During structure migration, move and update imports rather than deleting working feature implementations. Preserve routes, DTOs, authorization decorators, service behavior and API contracts.
- Structural cleanup on 2026-11-28 moved the two remaining feature-root HTTP controllers into `modules/purchases/controllers/` and `modules/purchase-return/controllers/`; module imports and relative imports were updated. No endpoint behavior or route paths were changed.

## Documents module (2026-11-29)
- Prisma model is isolated in `backend/prisma/models/document.prisma`; Order, Payment, OrderReturn and User relations are added in their existing model files. The model stores immutable JSON snapshots, document/version metadata, status, file metadata, checksum and generator attribution.
- `backend/src/modules/documents` is registered in `AppModule`. It provides staff-protected order document list/generation/preview/download endpoints and customer-authenticated document listing/download endpoints scoped to the owning order. Customer access is restricted to invoices and payment/refund receipts; internal packing/shipping/delivery documents are not exposed.
- PDF rendering uses the installed `puppeteer` package through a lazy, shared Chromium browser service. Each document has one standalone `.hbs` file containing its complete HTML and inline CSS; Handlebars compiles the HTML and escapes interpolated values by default, then Puppeteer renders the PDF. No shared partials, external stylesheet, Tailwind build, React renderer, or Admin/Storefront HTML is used. Nest copies `.hbs` templates into the production build.
- Generated files are stored privately on the backend filesystem under `DOCUMENT_STORAGE_PATH` (default `backend/storage/documents`, ignored by Git). Configure a persistent volume for deployment; multi-instance deployments should replace the local adapter with shared object storage before scaling horizontally.
- Admin Order Details contains a Documents section for Invoice, Packing Slip, Shipping Label and Delivery Slip; settled payment/refund transactions can generate their respective receipts. Admin Return Details can generate a Return Slip. Storefront Order Details lists and downloads customer-accessible generated documents.
- Migration `20261129120000_add_documents` was created but NOT applied. Run migration only after explicit user approval. PDF smoke test using Puppeteer + the invoice template passed; backend, Admin and Storefront typechecks/builds passed in this implementation batch.


### AI module composition (2026-12-01)
- `backend/src/modules/ai` owns provider-neutral AI configuration, registry/factory and future application services. Concrete OpenAI, Google Gemini and Anthropic AI SDK adapters plus credential access live under `backend/src/infrastructure/ai`.
- `AIModule` binds the `AI_PROVIDER_ADAPTERS` token to the three infrastructure adapters and exports `AIConfigurationService`, `AIProviderRegistry` and `AIProviderFactory`. The module is currently composed but not yet imported by `AppModule`; HTTP endpoints and generation/chat services are still pending.


### AI application layer update (2026-12-01)
- AI request/response DTOs and four application services are now implemented under `backend/src/modules/ai`: streamed chat, text generation, JSON-Schema-constrained object generation, and safe provider metadata listing. `AIModule` registers/exports these services.
- The AI controller is still empty and `AIModule` is not yet registered in `AppModule`, so these services are not yet exposed as HTTP endpoints.

### AI module application registration (2026-12-01)
- `AIModule` is imported by the root `AppModule`; its controller endpoints are now mounted by the NestJS application.
- `AIModule` imports `AuthModule` to use the exported `UserJwtAuthGuard`; the AI endpoints remain staff-authenticated.


## AI API integration test coverage (2026-12-01)
- HTTP-level tests are in `backend/test/ai.e2e-spec.ts`. They cover AI controller routing, DTO validation, the staff-authentication boundary, safe provider metadata, and the streamed chat response.
- The tests use mocked application services and a mocked guard; they do not contact OpenAI, Google Gemini or Anthropic, and do not verify real JWT cryptographic validation.


## AI provider configuration (2026-12-01)
- AI domain/application code is under `backend/src/modules/ai`; concrete provider adapters and credential/configuration integration are under `backend/src/infrastructure/ai`.
- Admin management is `/dashboard/settings/ai` and uses the shared `SETTING_READ` / `SETTING_UPDATE` permission model.
- Active provider and per-provider model IDs are persisted in singleton `AISettings`; API keys are never stored in the database or exposed to Admin. Keys are backend environment/secret-manager configuration.
- Runtime AI generation resolves the persisted provider/model on each request; unavailable credentials cause an explicit service-unavailable response and do not trigger a provider fallback.
- Migration `20261201090000_add_ai_settings` is authored and Prisma Client generated, but migration has not been applied to any database.

## Current source verification — 2026-12-04

This section supersedes older implementation-status statements in the dated notes above where they conflict with the current repositories. The review inspected the Admin, Backend and Storefront source trees and selected implementation files; it was not an executed build, test or deployment audit.

### Repository boundaries
- Workspace: [CommerceOS](https://github.com/Tarikul3639/CommerceOS), with separate Git submodules for [Admin](https://github.com/Tarikul3639/commerceos-admin), [Backend](https://github.com/Tarikul3639/commerceos-backend), [Storefront](https://github.com/Tarikul3639/commerceos-storefront) and [Docs](https://github.com/Tarikul3639/commerceos-docs).
- Admin and Storefront are independent Next.js applications. Backend is the shared NestJS API and business-rule boundary.

### Current AI implementation
- `backend/src/modules/ai` is registered in `AppModule` and exposes public, customer and staff AI controllers.
- Provider adapters for OpenAI, Google Gemini, Anthropic and Meta are implemented under `backend/src/infrastructure/ai/providers/`; provider-neutral selection and orchestration live under `backend/src/modules/ai/strategies/` and `services/`.
- Streaming chat, text/object generation, tool registry/factory, actor-aware access policies, tool authorization, scoped knowledge resolution and Redis-backed throttling are present in the source tree.
- The storefront assistant supports public guest discovery and order tracking plus customer-scoped tools. Staff dashboard tools require authenticated staff context and relevant backend permissions. AI access is not an unrestricted administrative agent.

### Current operational boundaries
- Checkout applies configured shipping-zone/free-shipping rules and eligible coupon codes. Coupon usage is reserved atomically and is consumed or released with the checkout lifecycle.
- Stripe is the only implemented online hosted-checkout and automatic refund adapter. Manual COD is supported. Other gateway enum values are not proof of working integrations.
- Staff payment-refund handling submits Stripe refunds and reconciles provider outcomes. Order cancellation/stock restoration is gated on full refund settlement; a customer return workflow is separate and does not automatically initiate a payment refund.
- MessagingModule currently registers Email (SMTP), WhatsApp (Meta Cloud API) and staff-facing System notification strategies. SMS and Telegram enum values are not currently registered as delivery strategies.
- Purchase receiving remains blocked because PurchaseItem is not linked to ProductVariant. Purchase returns depend on received purchases, so the normal purchase-return lifecycle is constrained by that blocker.
- Storefront and Admin feature route inventories are implemented in their respective applications; repository presence alone does not establish production readiness.

### Verification note
No package install, build, typecheck, test suite, database migration, seed, external payment, or live deployment health check was run during this documentation review. Check the relevant app manifests, migration history and runtime environment before making release-readiness claims.
