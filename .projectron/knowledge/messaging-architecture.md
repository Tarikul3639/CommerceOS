# CommerceOS Messaging Architecture — Fixed Scaffold

## User-approved target (2026-11-29)

The exact target structure supplied by the user is authoritative. Do not add, rename, move, or remove paths inside this target tree unless the user explicitly approves a structural change.

- Feature root: `backend/src/modules/messaging/`
- Infrastructure root: `backend/src/infrastructure/messaging/`
- Messaging is an independent top-level feature module, not nested under application-wide `core/`.
- Channels include System/In-app Notification, Email, WhatsApp, SMS, Telegram.
- Channel strategies, use cases, events, templates, management, controllers and DTOs belong under `modules/messaging/`.
- Provider adapters, queue and outbox belong under `infrastructure/messaging/`.
- Preserve the exact template folders and filenames from the user-provided tree.

## Scaffold status

- The exact user-provided module tree exists under `backend/src/modules/messaging/`; its files were initially empty.
- The exact user-provided infrastructure tree exists under `backend/src/infrastructure/messaging/`; its files were initially empty.
- The extra legacy directory `backend/src/infrastructure/messaging/email/` conflicted with the exact target tree. It contained existing implementation and templates, so it was first copied in full to:
  `backend/backups/messaging-legacy-2026-11-29/infrastructure/messaging/email/`
  The backup was verified, then the conflicting original directory was moved to Trash.
- No other paths inside the user-approved target tree should be changed.
- Existing uncommitted work unrelated to Messaging was preserved.

## Core contracts implementation — 2026-11-29

Completed the first implementation phase in `backend/src/modules/messaging/core/`:

- Six enums: channel, lifecycle status, message type, priority, recipient type, and template publication status.
- Six provider-neutral contracts: recipient, message payload, result, template, persisted message representation, and channel strategy.
- Three shared types: channel code, message correlation/business context, and template variables.
- Shared defaults/queue/idempotency constants and Nest injection tokens.
- Application-level Messaging errors and provider delivery errors, including retryability and retry-after metadata.
- No Prisma model/schema or migration was introduced. The contracts are intentionally persistence- and provider-neutral.
- The exact approved core tree contains 19 files; no extra file was retained.

Verification for this phase:
- Prettier on core TypeScript files: PASS.
- ESLint on core TypeScript files: PASS.
- Isolated strict TypeScript compile of all 19 core files: PASS.
- `git diff --check`: PASS.
- Full backend `tsc --noEmit`: BLOCKED by the known legacy Email migration state: the archived backup contains stale relative imports and existing app/auth/checkout/user consumers still import the deleted `infrastructure/messaging/email` path. No errors were reported in the new core files. These are known pre-existing migration blockers and are not fixed in the core phase.

## Email provider infrastructure — 2026-11-29

Implemented the SMTP and Resend email provider infrastructure files under `backend/src/infrastructure/messaging/providers/email/`:

- `smtp/smtp.config.ts`: validates and resolves the existing `mail.*` configuration from SMTP environment settings.
- `smtp/smtp.provider.ts`: uses NestJS `MailerService` to send rendered text/HTML, returns normalized `ACCEPTED` results and provider message IDs, and maps SMTP failures into retryable/permanent delivery errors. The `@nestjs-modules/mailer` package was already installed.
- `resend/resend.provider.ts`: sends through Resend's HTTPS API using Node's native fetch, timeout handling, normalized acceptance results, and HTTP/rate-limit error mapping.
- The user explicitly decided SendGrid is not needed. `sendgrid/sendgrid.provider.ts` was moved to Trash and all SendGrid environment validation entries/references were removed. Do not recreate or add SendGrid unless the user asks.
- Added optional Joi environment validation entries for `RESEND_API_KEY` and `RESEND_FROM`. Resend sender address falls back to existing `SMTP_FROM` (`mail.from`) when provider-specific sender is omitted.
- Both adapters accept the provider-neutral `MessagePayload` and return `MessageResult`; they do not expose provider-specific types to the Messaging feature.
- Provider acceptance is represented as `MessageStatus.ACCEPTED`, not `SENT` or `DELIVERED`; later lifecycle updates belong to Messaging status/webhook handling.
- No API credentials were added and no live provider request was made.

Verification for this phase and SendGrid removal:
- Prettier on provider files and env validation: PASS.
- ESLint on SMTP, Resend and env validation: PASS.
- Isolated strict TypeScript compile of SMTP and Resend providers and their imported contracts: PASS.
- Search confirmed no `SENDGRID_API_KEY`, `SENDGRID_FROM`, or `SendGridProvider` references remain under `backend/src`.
- Backend-wide `tsc --noEmit`: BLOCKED by the previously recorded legacy Email migration imports and stale backup imports; no errors were reported in the new provider files.
- Backend `git diff --check`: PASS.

## Phase 3 — Email template system — 2026-11-29

Implemented the approved email template paths under `backend/src/modules/messaging/templates/`:

- Registry: `registry/template.registry.ts` defines 11 stable email template keys, template file paths, channel/type/status, locale, subject, required variables, descriptions and version.
- Resolver: `registry/template-resolver.ts` resolves registry keys into provider-neutral `MessageTemplate` definitions, reads template files relative to the module at runtime, registers shared Handlebars layouts, and throws `TemplateResolutionError` for unknown/missing templates.
- Shared layouts: `email/layouts/base.hbs` and `email/layouts/auth.hbs`.
- Auth templates: verify-email, reset-password, welcome.
- Order templates: order-confirmation, order-processing, order-shipped, order-delivered, order-cancelled.
- Payment templates: payment-successful, payment-failed.
- Inventory template: low-stock.
- Visual style follows the archived CommerceOS email templates: white background, 560px content width, system font stack, #24292f headings/buttons, #57606a body copy, #8c959f footer, #d0d7de separators/tables and #0969da text links. No new visual system was introduced.
- Existing legacy templates remain preserved in `backend/backups/messaging-legacy-2026-11-29/`; no backup was removed.
- Updated `backend/nest-cli.json` asset copying from the removed legacy email path to `modules/messaging/templates/email/**/*`, ensuring template assets are included in the compiled application output.

Verification for this phase:
- Prettier on registry/resolver and Nest CLI config: PASS.
- ESLint on registry/resolver: PASS.
- Runtime smoke test resolved and Handlebars-rendered all 11 registered templates with the shared base/auth layouts: PASS.
- Full backend `tsc --noEmit`: BLOCKED only by the already-known legacy Email migration issues (stale archived backup imports and existing consumers still importing the removed legacy EmailModule/EmailService paths); no errors were reported in the new template registry/resolver.
- No database schema/migration, dependency, commit or push was changed.

## Important migration warning

The deleted legacy source path was still imported by existing code:
- `app.module.ts`
- `modules/auth/auth.module.ts`
- `modules/checkouts/checkouts.module.ts`
- `modules/users/user.module.ts`
- Auth customer/user services, user creation service, and admin checkout service/tests imported the old `EmailService`.

Those imports have NOT yet been migrated. The backend may therefore fail typecheck/build until the later Messaging implementation phase restores compatible injection/module wiring. Do not silently restore the legacy directory or change the approved tree. During implementation, migrate these consumers to the new Messaging API while preserving behavior.

## Implementation guardrails

1. Before coding, load this note and inspect current source plus the legacy backup.
2. Implement in small, verified phases while preserving the exact user-approved tree.
3. Keep business event creation in the originating business modules; Messaging handles event-to-delivery orchestration.
4. Keep provider SDKs in infrastructure adapters behind provider-neutral contracts.
5. System Notification is a channel; read/unread, pagination, unread count and user-facing notification queries are Messaging application/management use cases, not strategy responsibilities.
6. Keep ActivityLog separate from System Notification.
7. Preserve transactional messages (e.g. verification/reset/abandoned-checkout email) when migrating the legacy EmailService.
8. Do not delete the backup until the user explicitly approves and the migration is verified.
9. Do not change unrelated working-tree files or commit/push unless explicitly asked.

## Phase 4 — Message persistence and orchestration — 2026-11-29

Implemented the nine requested Messaging application files:

1. `strategies/email/email.strategy.ts`
2. `strategies/messaging-strategy.factory.ts`
3. `services/resolve-recipient.service.ts`
4. `services/resolve-template.service.ts`
5. `services/message-preference.service.ts`
6. `services/create-message.service.ts`
7. `services/message-status.service.ts`
8. `services/dispatch-message.service.ts`
9. `services/retry-message.service.ts`

Implementation details:
- `EmailStrategy` renders a registered Handlebars template through `ResolveTemplateService` and delegates transport to the infrastructure `SmtpProvider`.
- `MessagingStrategyFactory` resolves registered channel strategies through the `MESSAGING_STRATEGIES` injection token. The current module registers EMAIL only; other channel strategies are not yet operational.
- Recipient resolution supports local USER/ADMIN and CUSTOMER records plus explicitly supplied external destinations, and validates the address required by the selected channel.
- Template resolution validates active status and required variables before rendering. Direct messages require subject plus text or HTML.
- Preference checks use the existing singleton `NotificationPreferences` record and preserve the orders/returns/inventory/payments Email/InApp switches. Authentication messages bypass category preferences.
- Message creation persists the request and dispatches immediate messages. Future scheduled messages are persisted as QUEUED; no scheduler/queue worker has yet been connected to release them.
- Dispatch claims an attempt atomically, records each `MessageAttempt`, stores normalized provider results, and computes bounded exponential retry delays for retryable failures.
- Retry service only permits failed/retrying messages with remaining attempts and respects `nextRetryAt`.
- The SMTP MailerModule is now composed by `MessagingInfrastructureModule`, and `MessagingModule` is registered in the application module.

### Persistence model replacement
- Removed the email-only Prisma `EmailLog` model and `EmailStatus` enum.
- Retained `Notification` as the separate System/In-app notification record; ActivityLog remains separate.
- Added provider-neutral Prisma enums: `MessageChannel`, `MessageStatus`, `MessageType`, `MessagePriority`, and `RecipientType`.
- Added `Message` for the cross-channel lifecycle and `MessageAttempt` for immutable attempt/provider outcome history.
- Replaced User.triggeredEmails with User.triggeredMessages.
- Created migration `20261129170000_replace_email_logs_with_messages`. It renames the existing `email_logs` table to `messages`, maps the legacy email columns, retains existing email rows, adds the new channel/lifecycle fields and creates `message_attempts`. The migration has NOT been applied.
- Updated the existing Admin email-log read/summary services, sidebar failed-email count, user deletion relation count, and email seed to query the EMAIL subset of Message. The Admin-facing response keeps the existing email-log shape for compatibility.
- No database migration was applied, no live SMTP send was performed, and no commit/push was made.
- Re-inspection found the current Resend provider source is still a TODO placeholder; it is not registered in the active strategy factory. SMTP is the only wired email transport.

Verification for Phase 4:
- Prisma format: PASS.
- Prisma Client generation: PASS.
- Prisma schema validation: PASS.
- ESLint on changed TypeScript files: PASS after final enum comparison fixes.
- `git diff --check`: PASS.
- Full backend `tsc --noEmit` remains BLOCKED by the known legacy Email migration imports and stale imports inside the archived backup. No new Phase 4 source errors were reported in the latest compiler run.
- Migration SQL is prepared only; it has not been applied or validated against a live database.

## 2026-11-29 — Strict Prisma model separation from Notification

Follow-up correction requested by the user:
- `Notification` and `NotificationType` live only in `prisma/models/notification.prisma`.
- `Message`, `MessageAttempt`, and all message lifecycle/channel enums live only in `prisma/models/message.prisma`.
- The two models map to independent database tables (`notifications` and `messages`); there is no relation, foreign key, inheritance, or shared table between them.
- `User.notifications` relates only to Notification. `User.triggeredMessages` relates only to Message as the optional actor/triggering user relation; it is not a Notification relation.
- The existing migration transforms the legacy `email_logs` table into `messages` and creates `message_attempts`; it does not rename, modify, or migrate the `notifications` table.
- `MessageChannel.SYSTEM` remains a messaging delivery-channel value per the previously agreed channel contract; it does not make Message records Notification records.
- Verified after separation: Prisma format, validate, and client generation passed; source-level grep confirms model definitions reside in separate Prisma model files. Migration remains unapplied.

## 2026-11-29 — Phase 5 Queue/Outbox scope deferred pending BullMQ installation

User confirmed that the initial delivery-channel scope is Email and WhatsApp only. SMS, Telegram, and System channel processing are deferred.
- BullMQ and Redis are not currently present in backend dependencies or source configuration.
- The six Phase 5 files `outbox.service.ts`, `outbox.worker.ts`, `outbox.module.ts`, `messaging.queue.ts`, `messaging.worker.ts`, and `messaging-queue.module.ts` contain explicit English TODO comments only; no queue/outbox behavior is implemented yet.
- `messaging-infrastructure.module.ts` retains its existing SMTP/MailerModule registration so Email delivery is not broken, and now documents the pending BullMQ/Redis integration and initial Email/WhatsApp scope.
- No package was installed and no Redis connection, queue, worker, outbox processing, or scheduler was configured.
- Current messaging strategy registration still includes Email only; WhatsApp provider/strategy wiring remains separate work and must be verified before claiming WhatsApp is operational.
- Prettier check, ESLint for the infrastructure module, and `git diff --check` passed for this bounded change.


## 2026-11-29 — Phase 5 Queue and Outbox implementation

Supersedes the earlier Phase 5 note that described the queue/outbox files as TODO placeholders.

Implemented:
- Added `@nestjs/bullmq`, `bullmq`, and `ioredis` backend dependencies; updated `package.json` and `pnpm-lock.yaml`. pnpm reported an ignored optional native build script for `msgpackr-extract`; the packages are installed, and this optional accelerator is not required for the queue implementation.
- `queue/messaging-queue.module.ts`: configures BullMQ using Redis connection settings (host, port, optional password, DB) and registers the shared `messaging` queue.
- `queue/messaging.queue.ts`: enqueues idempotently named message jobs with bounded BullMQ retry/backoff and cleanup settings.
- `queue/messaging.worker.ts`: processes delivery jobs with concurrency 10 and delegates to the application `DispatchMessageService`.
- `outbox/outbox.service.ts`: polls durable Message rows for Email/WhatsApp in PENDING, due QUEUED, or due RETRYING states and publishes jobs to Redis. The Message table itself is used as the durable delivery outbox; no separate Outbox table was introduced.
- `outbox/outbox.worker.ts`: runs the outbox scan every five seconds, prevents overlapping scans within one process, and logs scan/enqueue failures so a later scan can retry.
- `outbox/outbox.module.ts`: wires the database, queue, outbox service and polling worker.
- `messaging-infrastructure.module.ts`: composes SMTP, queue and outbox infrastructure.
- `MessagingModule` registers the queue processor so infrastructure does not import application services.
- `CreateMessageService` now persists immediate messages as PENDING and returns without synchronous delivery; the outbox publishes them asynchronously. Future scheduled messages remain QUEUED and are picked up when due.
- Added optional Redis environment validation/defaults and documented REDIS_HOST/PORT/PASSWORD/DB in `.env.example`.
- Added a Redis 7 service, healthcheck, persistent volume, backend dependency and Docker network hostname configuration to `compose.yaml`.

Important limitations:
- No Redis service was started and no live queue/SMTP/WhatsApp delivery was run.
- Docker Compose config validation could not run because this workspace has no `.env` file (compose.yaml references it).
- WhatsApp is included in the outbox channel query, but current MessagingStrategyFactory still registers Email only and the WhatsApp provider files are empty. Do NOT claim WhatsApp delivery is operational; WhatsApp strategy/provider wiring remains a prerequisite.
- The outbox uses Message as the durable delivery record, not a separate OutboxEvent table. This guarantees that persisted messages can be republished after Redis outages, but it does not by itself make message creation atomic with a separate business-domain transaction. Phase 6 domain-event integration must account for that.
- No Prisma schema/migration was added or applied.
- No commit or push was made.

Verification:
- Prettier check on all changed Phase 5 files/config: PASS.
- ESLint on changed TypeScript files: PASS.
- `git diff --check`: PASS.
- Full backend `tsc --noEmit` still fails only on the previously known legacy Email migration blockers: stale imports inside the archived backup and existing app/auth/checkout/user imports of the deleted legacy EmailModule/EmailService paths. The compiler reported no errors in the new queue/outbox implementation.


## 2026-11-29 — Phase 6 Messaging Events implementation

Implemented the approved event/publisher/listener/handler tree under `backend/src/modules/messaging/events/`:
- `messaging-event.publisher.ts`: typed business-event payloads and event names for user registered, password reset, order created/updated/cancelled, payment successful/failed, and low stock.
- `messaging-event.listener.ts`: Nest EventEmitter listeners dispatch each event to its dedicated handler.
- Eight handlers create provider-neutral EMAIL messages through `CreateMessageService`, so business modules do not call EmailService directly:
  - User registered → `email.auth.welcome`
  - Password reset → `email.auth.reset-password`
  - Order created → `email.orders.order-confirmation`
  - Order updated → processing/shipped/delivered template according to status; unrelated statuses are ignored.
  - Order cancelled → `email.orders.order-cancelled`
  - Payment successful/failed → corresponding payment templates.
  - Low stock → `email.inventory.low-stock`
- Added `@nestjs/event-emitter` and initialized `EventEmitterModule.forRoot()` in AppModule.
- Registered all handlers/listener/publisher in MessagingModule and exported MessagingEventPublisher for business modules.
- Replaced direct EmailService calls with event publication for staff welcome invitation and user/customer password reset.
- Order creation, order status changes (PROCESSING/SHIPPED/DELIVERED), and direct order cancellation now publish events after their business transaction commits.
- Manual payment status changes to PAID/FAILED publish corresponding payment events after the payment transaction commits.
- Updated affected module imports and existing service unit-test constructor mocks.

Known scope/limitations:
- Events currently use in-process EventEmitter2. A process crash between the business transaction commit and handler persistence can lose an event; the Message-backed Phase 5 outbox only becomes durable after a handler creates the Message row. Fully atomic domain-event delivery requires a transactional domain outbox or persisting the message within the originating business transaction.
- LowStockHandler/listener is implemented, but no automatic stock-change publisher is wired: the current Prisma schema/settings have no configured low-stock threshold. Do not invent a threshold; add a real threshold setting before triggering it.
- Payment events are wired to the existing manual payment status use case. Verify and wire the checkout/Stripe callback path separately if customer payment-success/failure emails must cover gateway payments.
- UserRegistered event is currently published for staff invitation creation. Customer self-registration does not publish this event because its current flow does not use the staff welcome/password-setup template.
- All handlers currently target Email only. WhatsApp is not operational yet; the handler contract remains channel-neutral for later extension.
- No live SMTP send or event/Redis end-to-end test was performed.
- The archived legacy Email migration blockers remain: TypeScript compilation still fails on stale imports in the backup and deleted legacy EmailModule/EmailService imports in app/auth/checkout/verify-email paths. The latest tsc output reported only these known missing-module errors, not errors in Phase 6 source.
- No database migration was created/applied; no commit or push.

Verification for Phase 6:
- Prettier check on all changed Phase 6 files: PASS.
- ESLint on all changed Phase 6 source and tests: PASS.
- Targeted Vitest: 3 files, 9 tests passed (CreateUserService, CancelOrderService, UpdatePaymentStatusService).
- Backend `git diff --check`: PASS.
- Full backend `tsc --noEmit`: BLOCKED by the previously known legacy Email migration missing-module imports listed above.

## 2026-11-29 — Phase 7 Messaging API and module integration

Implemented the requested API/integration files under `backend/src/modules/messaging/`:
- `dto/send-message.dto.ts`: validates channel, type, recipient destination, priority, template data, direct content, idempotency key, schedule time, context and metadata.
- `dto/retry-message.dto.ts`: validates the message identifier for an explicit retry request.
- `controllers/messaging.controller.ts`: JWT-protected `POST /messaging/send` creates/persists a provider-neutral message; `POST /messaging/retry` delegates retry eligibility and execution to RetryMessageService. Send returns the persisted message and does not claim that a provider delivered it.
- `interfaces/provider-webhook.interface.ts`: provider-neutral signature verification and normalized delivery-event parsing contract.
- `controllers/messaging-webhook.controller.ts`: resolves a registered provider adapter, requires the exact raw request bytes, verifies the signature before parsing, then delegates normalized status changes to MessageStatusService.
- `MessageStatusService.updateFromProviderWebhook()`: correlates provider message IDs, applies only valid forward delivery transitions, records event timestamps/errors, and avoids regressing delivered/read/cancelled states.
- `messaging.module.ts`: registers both controllers and the webhook-provider token.

Integration notes and limitations:
- Nest raw-body support was already enabled in `main.ts` using `NestFactory.create(AppModule, { rawBody: true })`; the webhook controller relies on this for signature verification.
- No concrete Email/WhatsApp webhook adapter is registered yet. The module currently binds an empty provider list; requests to an unregistered provider return 404. This is intentional: do not accept unverified provider callbacks or invent provider-specific signature logic.
- The generic send endpoint is authenticated with the existing UserJwtAuthGuard. No new messaging-specific permission enum was added.
- The current strategy factory still has Email only; WhatsApp is not yet operational.
- The Phase 5 queue/outbox implementation persists/queues work asynchronously; API response status must not be interpreted as provider delivery.
- No database schema or migration was changed, and no commit/push was made.

Verification for Phase 7:
- Prettier on all changed Phase 7 files: PASS.
- ESLint on all changed Phase 7 files: PASS.
- Backend `tsc --noEmit`: BLOCKED only by the known legacy Email migration missing-module imports in the archived backup and remaining app/auth/checkout/user consumers. The latest compiler run reported no errors in Phase 7 source files.

### Phase 7 follow-up — System channel strategy

After the Phase 7 API integration review, the user pointed out that the already-approved strategy scaffold also includes System and WhatsApp. The System strategy was missing and is now implemented:
- `strategies/system/system-notification.strategy.ts` persists an in-app Notification row using the existing independent Notification model/table; the corresponding Message remains the channel-delivery audit record.
- Maps message type/optional notificationType metadata to NotificationType, sanitizes HTML body content to plain text, and carries supported link/entity context into Notification.
- Registered SystemNotificationStrategy alongside EmailStrategy in MessagingModule.
- Expanded the durable outbox channel scan to include SYSTEM, so system messages are actually dispatched by the existing worker.
- Prettier, ESLint and `git diff --check` pass. Latest full backend TypeScript run reports only the previously known legacy Email missing-module imports; no System strategy type errors remain.

WhatsApp provider decision (user-confirmed 2026-11-29): use the official Meta WhatsApp Cloud API, not Twilio. The user explicitly selected Meta. Implement `infrastructure/messaging/providers/whatsapp/meta/meta-whatsapp.config.ts` and `meta-whatsapp.provider.ts`, then the feature-layer `strategies/whatsapp/whatsapp.strategy.ts` and the Meta webhook adapter. Use validated Meta credentials (access token, phone number ID, Graph API version/base URL, and webhook verification/signature settings as applicable); never hardcode secrets. Map the provider-neutral WhatsApp template definitions to Meta-approved template names, languages, categories, and component parameters only after approved template details are supplied. Normalize accepted message IDs/errors and webhook delivery statuses. Register the strategy/provider only after implementation and validation. The Twilio scaffold remains inactive and must not be implemented or registered unless the user explicitly changes this decision. WhatsApp sending is still NOT operational; no credentials, approved template IDs, or live API calls have been supplied/performed.

## 2026-11-29 — Messaging template coverage review

Reviewed the complete approved backend/src/modules/messaging/templates/ tree against the active Messaging implementation.

Completed/verified:
- The Email template registry and resolver cover 11 active templates: verify-email, reset-password, welcome, order-confirmation, order-processing, order-shipped, order-delivered, order-cancelled, payment-successful, payment-failed, and low-stock.
- The two shared Email layouts (base.hbs, auth.hbs) and all 11 Email template files already contained their final Handlebars content; they were preserved rather than rewritten unnecessarily.
- Runtime smoke test instantiated TemplateResolver, resolved each registered key, compiled the subject/body with representative required variables, and successfully rendered all 11 templates.
- nest-cli.json already copies the Email template assets into the build output.

Explicitly deferred template files now contain actionable English TODO comments rather than remaining empty:
- System: 7 notification templates (order created/updated/cancelled, payment successful/failed, low stock, return requested). The System delivery strategy itself is implemented; these reusable System template builders are not yet registered or dispatched. Return-request messaging is also not wired to the event pipeline.
- WhatsApp: 5 templates (phone verification, order confirmation/shipped/delivered, payment successful). Provider-specific template IDs/parameter mapping must wait until the user selects Meta Cloud API or Twilio and approved templates are available.
- SMS: 3 templates (phone verification, order confirmation, payment successful). SMS provider/strategy is deferred.
- Telegram: 1 order-created template. Telegram channel is deferred.
- These TODO-only files do not register or activate any deferred channel.

Verification:
- Prettier check for all TypeScript files under templates: PASS.
- ESLint for registry/resolver and all TODO TypeScript template files: PASS.
- Runtime rendering smoke test for all 11 registered Email templates: PASS.
- git diff --check: PASS.
- A broad Prettier check including .hbs files reports parser errors because the installed Prettier configuration does not support Handlebars partial-block syntax ({{#> ...}}); this is a formatter/parser limitation, not a Handlebars runtime failure. Do not rewrite valid Handlebars partial-block templates merely to satisfy this parser.
- No dependencies, schema, migration, provider registration, or commits were changed.

## 2026-11-29 — System and WhatsApp template implementation

Replaced the System and WhatsApp template TODO placeholders with provider-neutral definitions and registered them in the shared template resolver.

System templates (7):
- system.orders.order-created
- system.orders.order-updated
- system.orders.order-cancelled
- system.payments.payment-successful
- system.payments.payment-failed
- system.inventory.low-stock
- system.returns.return-requested

WhatsApp templates (5):
- whatsapp.auth.verify-phone
- whatsapp.orders.order-confirmation
- whatsapp.orders.order-shipped
- whatsapp.orders.order-delivered
- whatsapp.payments.payment-successful

Implementation:
- Each template exports a typed MessageTemplate with channel, message type, active status, locale, subject/body, required variables, description and version.
- Added system/system-template.registry.ts and whatsapp/whatsapp-template.registry.ts.
- TemplateResolver now resolves Email, System and WhatsApp keys.
- ResolveTemplateService validates that the selected channel matches the template channel, validates required variables, renders Handlebars content, and emits channel-appropriate payloads: Email receives HTML, while System and WhatsApp receive rendered text. WhatsApp provider metadata (utility/authentication category and stable template name) is carried in payload metadata for a future provider adapter.
- No provider-specific WhatsApp template IDs or Meta approval claims were fabricated. The five WhatsApp definitions are provider-neutral content drafts; actual production sending still requires the user to choose Meta Cloud API or Twilio, configure the provider, map approved template IDs/parameters, and register its strategy/webhook adapter.
- System templates are now resolvable and can be passed to the already registered SystemNotificationStrategy. Existing event handlers still dispatch Email only; this work did not silently change event fan-out or recipient targeting. Return-requested remains a definition only until the return event is wired.

Verification:
- Prettier on changed System/WhatsApp templates, registries and resolver/service: PASS.
- ESLint on all changed TypeScript files: PASS.
- Runtime smoke test resolved and Handlebars-rendered all 23 registered templates: Email 11, System 7, WhatsApp 5 — PASS.
- git diff --check: PASS.
- Backend-wide tsc --noEmit remains blocked only by the known legacy Email missing-module imports in the archived backup and remaining app/auth/checkout/user consumers; no new Messaging template errors were reported.
- No dependencies, schema, migration, provider registration, or commits were changed.


## 2026-11-29 — Centralized multi-channel template registry structure

Corrected the template registry placement after reviewing the Email-only registry and cross-channel resolver:

- Moved the Email-specific registry from `templates/registry/template.registry.ts` to `templates/email/email-template.registry.ts`. Its metadata and all 11 Email keys remain unchanged.
- `templates/system/system-template.registry.ts` remains the System channel registry.
- `templates/whatsapp/whatsapp-template.registry.ts` remains the WhatsApp channel registry.
- `templates/registry/template.registry.ts` is now the single central aggregation registry. It imports the three channel registries, exports `TEMPLATE_REGISTRY`, `getRegisteredTemplate()`, and `getRegisteredTemplateKeys()`.
- `templates/registry/template-resolver.ts` now depends only on the central registry. It discriminates Email file-backed entries from inline System/WhatsApp definitions, and preserves the existing Email Handlebars layout/file loading behavior.
- This keeps channel-specific definitions beside their channel assets while retaining one cross-channel lookup entry point. No duplicate registry assembly remains inside TemplateResolver.
- No template content, keys, channel behavior, providers, schema, migration, dependencies, or event fan-out were changed.

Verification:
- Prettier on the moved Email registry, central registry, and resolver: PASS.
- ESLint on those three files: PASS.
- Backend `git diff --check`: PASS.
- Full backend `pnpm exec tsc --noEmit`: still BLOCKED by the known legacy Email migration missing-module imports in the archived backup and remaining app/auth/checkout/user consumers. No new registry/resolver type errors were reported.
- No commit or push was made.

## 2026-11-29 — Complete channel-specific template registry coverage

Added the missing channel registries for deferred channels:
- `templates/sms/sms-template.registry.ts`
- `templates/telegram/telegram-template.registry.ts`

Both registries intentionally start empty and include actionable TODO guidance. They do not activate SMS or Telegram delivery and do not claim either channel is operational.

Updated `templates/registry/template.registry.ts` to aggregate all five channel registries: Email, System, WhatsApp, SMS, and Telegram. The single cross-channel `templates/registry/template-resolver.ts` remains the resolver for every channel; no per-channel resolver duplication was introduced.

Verification for this change:
- Prettier write on the three changed files: PASS.
- ESLint on the three changed files: PASS.
- Runtime resolver smoke test: all 23 currently registered Email/System/WhatsApp templates resolved successfully; empty SMS/Telegram registries are ready for future additions.
- Backend `git diff --check`: PASS.
- No provider, strategy, delivery behavior, schema, migration, dependency, or commit was changed.

## 2026-11-29 — Meta WhatsApp Cloud API send implementation (mock-tested)

The user confirmed the implementation should start without credentials and use mocked provider tests. Implemented the initial Meta Cloud API outbound delivery slice while preserving the approved feature/infrastructure boundary.

Implemented:
- `infrastructure/messaging/providers/whatsapp/meta/meta-whatsapp.config.ts`: optional Meta credentials and a JSON mapping from internal template keys to the exact Meta-approved template name, language code, and ordered body parameter keys. Meta credentials remain optional so local development does not require a Meta account.
- `infrastructure/messaging/providers/whatsapp/meta/meta-whatsapp.provider.ts`: native fetch adapter for the Graph API `/{phone-number-id}/messages` endpoint; sends approved template payloads only, normalizes accepted WAMID into `MessageResult(ACCEPTED)`, validates destination/parameters, applies a 15-second timeout, and maps provider/network failures to existing retryable/permanent DeliveryError types. Access tokens are never logged or returned.
- `modules/messaging/strategies/whatsapp/whatsapp.strategy.ts`: validates the channel/template requirement, resolves and renders the registered template through ResolveTemplateService, and delegates to MetaWhatsAppProvider.
- Registered MetaWhatsAppProvider in MessagingInfrastructureModule and WhatsAppStrategy in MessagingModule's MESSAGING_STRATEGIES factory. The existing outbox already scans WHATSAPP messages.
- Added optional Joi validation and documented META_WHATSAPP_ACCESS_TOKEN, META_WHATSAPP_PHONE_NUMBER_ID, META_WHATSAPP_BUSINESS_ACCOUNT_ID, META_WHATSAPP_GRAPH_API_VERSION, META_WHATSAPP_APP_SECRET, META_WHATSAPP_VERIFY_TOKEN, and META_WHATSAPP_TEMPLATE_MAP in .env.example.
- The example template mapping is intentionally blank/commented: no real Meta-approved template name, language, category, or approval was invented. Each configured mapping must use the exact approved Meta Manager values and ordered body parameter keys.
- Added mocked tests for accepted send payload/WAMID normalization, missing credentials, missing approved mapping, retryable rate limiting, permanent provider rejection, invalid phone number, and strategy rendering/delegation.

Verification in this task:
- Targeted Vitest: 2 files, 8 tests passed.
- ESLint on all changed TypeScript files: PASS.
- Prettier write completed on changed TypeScript files.
- Backend `git diff --check`: PASS.
- Backend `pnpm exec tsc --noEmit` remains blocked by only the previously known legacy Email migration missing-module imports in the archived backup and app/auth/checkout/verify-email/admin-checkout/user module consumers. The compiler output contained no errors in the new Meta provider/config/strategy, tests, or module registration.
- No Meta credentials were added, no real Meta HTTP request was made, no live delivery was tested, and no commit/push was made.

Not yet implemented:
- Meta webhook GET verification and POST `X-Hub-Signature-256` verification/status parsing/deduplication. The generic MessagingWebhookController still has an empty provider list; do not claim delivery/read status callbacks are active.
- Event handlers still create Email messages only; WhatsApp strategy availability does not automatically fan out business events to WhatsApp.
- No approved Meta template mapping exists until the user supplies the exact Meta Manager template details. Without a mapping, sending fails closed before any HTTP request.
- Live integration remains pending Meta Developer App/WABA/phone-number configuration and secure local environment setup.
