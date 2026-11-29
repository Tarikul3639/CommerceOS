# Messaging Management Implementation — 2026-11-30

## Approved architecture
- Keep Messaging as one independent top-level backend feature at `backend/src/modules/messaging/`.
- Admin-facing APIs remain grouped by use case:
  - `management/messages` for cross-channel delivery monitoring.
  - `management/notifications` for the signed-in staff member's own in-app inbox.
- Shared orchestration remains in `services/`; channel behavior remains in `strategies/`; templates remain grouped by channel.
- Provider adapters, queue and outbox remain in `backend/src/infrastructure/messaging/`.
- Do not recreate separate top-level Email or Notification backend feature modules.
- ActivityLog remains separate and uses Messaging for staff notifications.

## Backend management API
Messages:
- GET `/messaging/messages`: paginated channel/status/date/search filters.
- GET `/messaging/messages/summary`: total, accepted, delivered (includes read), pending, failed, cancelled and per-channel counts.
- GET `/messaging/messages/:id`: safe details plus attempt timeline. Do not expose raw rendered body, HTML, template variables or authentication tokens.
- POST `/messaging/messages/:id/retry`: retry only eligible failed/retrying messages.
- Permissions: `MESSAGES_READ`, `MESSAGES_RETRY`.
- 2026-11-30: list query supports dedicated `recipient` and `templateKey` filters. These combine with channel, status, date range and general search using AND semantics; recipient matches name/email/phone.

Notifications:
- GET `/messaging/notifications`: current staff user's own inbox with pagination/read/type filters.
- GET `/messaging/notifications/summary`: user-scoped total/unread/read counts.
- GET `/messaging/notifications/:id`, PATCH `/messaging/notifications/:id/read`, PATCH `/messaging/notifications/read-all`, DELETE `/messaging/notifications/:id`.
- Existing NOTIFICATION_READ/UPDATE/DELETE permissions retained.
- System strategy's providerMessageId is the Notification ID; marking a notification read also moves its independent Message audit row to READ. No FK/relation was added between Message and Notification.
- ActivityLog-generated admin notifications go through CreateMessageService with SYSTEM channel; preferences are checked centrally and delivery is tracked as Message.

Messaging Settings and Templates (2026-11-30):
- Activated the existing `message-settings.controller.ts` and `message-templates.controller.ts` under MessagingModule; no new controller directory or alternate module was introduced.
- GET/PATCH `/messaging/settings`: channel enablement for SYSTEM (In-app), EMAIL, WHATSAPP, SMS and TELEGRAM. Uses existing SETTING_READ/SETTING_UPDATE permissions.
- GET `/messaging/templates`: lists registered templates with safe metadata only; no template source/body or rendered HTML is exposed.
- PATCH `/messaging/templates/:key`: enables/disables a registered template. Only ACTIVE registered templates can be enabled.
- Added `MessagingChannelSetting` and `MessagingTemplateSetting` persistence models in `prisma/models/message.prisma`; channel defaults are seeded enabled by migration, and template overrides are stored by stable registered key. Unconfigured templates inherit their registry ACTIVE state.
- `MessagePreferenceService` now checks global channel enablement and template enablement before accepting new messages, while retaining the existing category-level NotificationPreferences behavior and AUTHENTICATION category-preference bypass.
- `DispatchMessageService` rechecks channel/template enablement before delivery and cancels queued work if the channel or template has since been disabled.
- SMTP and Meta credentials remain environment-managed secrets; no credentials are stored in DB or exposed through settings APIs.
- SMS and Telegram controls exist, but delivery strategies/providers remain deferred and are not made operational by these settings controls.
- Admin UI added at `/dashboard/settings/messaging` with channel switches and registered-template enablement switches; Settings navigation includes Messaging. Existing notification-category preferences remain separate at `/dashboard/settings/notifications`.

## Admin implementation
- Legacy Emails page was replaced with `/dashboard/messages`; sidebar label Messages.
- `admin/src/features/messages/` retains the existing feature structure: api, components, constants and types.
- Messages page includes total, accepted/sent, pending and failed summary cards; channel and channel-aware status filters; dedicated recipient and template filters; date range; general search; pagination and refresh.
- Table displays recipient, channel, template/subject, status, provider, attempts and created timestamp.
- Message details open in a right-side Sheet drawer and show recipient/destination, channel, type, priority, template/subject, provider and provider message ID, attempt limits, scheduled/next-retry times, lifecycle timestamps, safe preview, related entity, trigger, attempt timeline, provider attempt IDs/errors and retry eligibility.
- Retry action is only rendered when permission, status, retryable attempt, attempt limit and retry schedule permit it.
- Raw rendered HTML/body, template variables and authentication tokens remain intentionally excluded from Admin details.
- Notifications remain a separate `/dashboard/notifications` inbox with read/unread and type filters, summary, pagination, details, mark-read, mark-all-read and delete actions.
- Manual Email/WhatsApp composer is not in scope.

## Legacy removal and database state
- Backend source feature directories `src/modules/emails/` and `src/modules/notifications/` were removed during migration to Messaging.
- Old EmailModule imports were replaced with CreateMessageService/template-based messages; abandoned-checkout template remains in the new Email template registry.
- The user explicitly requested deletion of `backend/backups/`; the entire directory was moved to Trash and must not be recreated automatically.
- Applied local development migrations: `20261129170000_replace_email_logs_with_messages`, `20261129180000_add_messaging_management_permissions`, `20261129180100_grant_messaging_permissions`, `20261130010000_remove_legacy_email_read_permission`, and `20261130020000_add_messaging_channel_and_template_settings`.
- Prisma reported all 60 migrations up to date after the latest migration.
- Legacy EMAIL_READ role_permissions rows were removed after grants were migrated; current Permission enum no longer contains EMAIL_READ.

## Verification (2026-11-30)
- Backend Prisma validate: PASS.
- Backend Prisma Client generation: PASS.
- Backend migration deploy/status: PASS; local development database is up to date at 60 migrations.
- Backend TypeScript `tsc --noEmit`: PASS after Messaging Settings/Templates implementation.
- Backend ESLint on changed Messaging files: PASS.
- Backend Messaging Vitest scope: 1 test file, 2 tests passed (WhatsApp strategy).
- Backend `git diff --check`: PASS.
- Admin TypeScript `tsc --noEmit`: PASS.
- Admin ESLint on new Messaging Settings UI/API/navigation files: PASS.
- Admin `git diff --check`: PASS.
- No authenticated browser E2E or live SMTP/Meta delivery test was run.
- No commit or push was created. Existing unrelated/uncommitted changes were preserved.

## Remaining messaging work
- Implement/test Meta WhatsApp webhook verification/signature validation, deduplication and delivery-status mapping; current webhook provider list is intentionally empty.
- Verify live Redis/queue/outbox behavior and real SMTP/Meta delivery only with configured credentials; no live delivery was performed.
- Confirm Stripe checkout payment events are wired to Messaging events; current business event handlers primarily dispatch Email.
- Add automated tests for management list filtering, settings/template toggles and notification correlation.
