# Message and In-app Notification Consolidation — 2026-11-30

## User-approved decision
- Combine the in-app inbox with the existing `Message` model.
- Add exactly two Prisma fields to `Message`: `link String?` and `deletedAt DateTime?`.
- Do not add `isRead`, a Prisma `NotificationType`, or a TypeScript `NotificationType` enum. Read state uses `Message.status = READ` and `readAt`.
- Reuse `subject` for title, `text`/ `preview` for body, `recipientId` for recipient, and `entityType`/`entityId` for related records.
- Keep notification inbox UI presentation minimal for now; user asked to update UI later.

## Implemented source changes
- Removed `prisma/models/notification.prisma`, the `User.notifications` relation, and `src/modules/messaging/core/enums/notification-type.enum.ts`.
- Removed all backend TypeScript references to `NotificationType` and `metadata.notificationType`; notification creation uses `MessageType.NOTIFICATION`, while the inbox response maps ALERT to WARNING and other types to INFO for current UI compatibility.
- `Message` has only the two approved new fields (`link`, `deletedAt`).
- `SystemNotificationStrategy` accepts the already-persisted SYSTEM Message; it no longer creates a separate Notification row.
- Notification management endpoints remain under `/messaging/notifications`, backed by Message rows filtered by SYSTEM channel and recipient user. Read state uses status/readAt; delete is soft delete via deletedAt.
- Existing Admin `/dashboard/notifications` inbox remains. Old Admin Settings > Notifications preferences page/navigation were removed earlier; UI changes beyond that are deferred per user instruction.
- Backend `NotificationPreferences` model/service remains because `MessagePreferenceService` still uses category-level delivery preferences; this is not the inbox Notification model.
- `MessageStatusService.markAccepted` uses a conditional update to avoid overwriting a concurrent inbox read.

## Database migration
- Migration: `backend/prisma/migrations/20261130030000_merge_in_app_notifications_into_messages/migration.sql`.
- Migration adds `messages.link` and `messages.deletedAt`, enriches correlated SYSTEM Message rows, copies orphan Notification rows into Message, then drops the old `notifications` table and Prisma `NotificationType` enum.
- Old read state maps to `MessageStatus.READ` and `readAt`. No NotificationType metadata is retained.
- On 2026-11-30 the user's first `pnpm prisma migrate deploy` attempt failed with P3009. The recorded SQL error was PostgreSQL 23502: `messages.recipientEmail` was NOT NULL in the actual database, while the migration inserted null for that field.
- Inspection showed the first attempt had applied the two approved columns, but had not copied any rows or dropped the old table. There were 10 Notification rows and all 10 had a matching User.
- A full custom-format pg_dump was created at `/tmp/commerceos-before-messaging-merge.dump`, size 227,797 bytes, and verified successfully using `pg_restore --list` (448 archive entries). This is outside the project and does not recreate `backend/backups/`.
- Fixed the migration by making the two column additions `IF NOT EXISTS` (to recover safely from the partial first attempt), adding `recipientEmail` to the insert and selecting it from the related `users.email`.
- Marked the failed attempt rolled back with `prisma migrate resolve --rolled-back`, then successfully ran `pnpm prisma migrate deploy`.
- Verified on the local `commerceos` database: migration has `finished_at`; `notifications` table is absent; `NotificationType` enum is absent; `messages.link` and `messages.deletedAt` exist; 10 SYSTEM messages were migrated; all 10 have recipientEmail; no source notification rows were left behind.
- `pnpm prisma migrate status`: database schema is up to date (61 migrations found).
- `pnpm prisma validate`: passed.
- Keep the verified dump in `/tmp` for recovery until it is no longer needed. Never recreate `backend/backups/`.

## Verification
- Prisma format/validate/generate, backend TypeScript, Nest build, backend changed-file ESLint, Admin typegen/typecheck, targeted WhatsApp tests (2), and diff checks passed in the previous task.
- After removing the TypeScript enum and its references: backend Prettier, `tsc --noEmit`, and `git diff --check` passed. Grep confirms no backend source references to `NotificationType`, `notification-type.enum`, or `notificationType`.
- Current migration deploy, post-migration database checks, migrate status, and Prisma validation passed.
- No commit/push was made.
