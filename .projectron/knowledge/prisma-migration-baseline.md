# Prisma Migration History Squash — 2026-11-30

## User request
The user explicitly requested deleting all old Prisma migration files. Implemented as a migration squash/baseline rather than leaving the repository with no migration history.

## Result
- Removed the entire old contents of `backend/prisma/migrations/` (all historical migration folders).
- Kept PostgreSQL provider lock file.
- Added one canonical baseline migration:
  `backend/prisma/migrations/20261130040000_baseline/migration.sql`
- Baseline SQL was generated from the complete current multi-file Prisma schema using Prisma 7.10 `migrate diff --from-empty --to-schema=prisma --script`; 1,702 lines / 61,675 bytes.
- Existing local DB migration history was reset (only `_prisma_migrations` metadata, not application data), then the baseline was marked applied with `prisma migrate resolve --applied 20261130040000_baseline`.
- Local database now reports one migration and is up to date. `migrate deploy` reports no pending migrations.
- Future clean databases should bootstrap from this baseline. Existing databases with the old migration history must be transitioned using the same baseline procedure; do not run the baseline SQL against a database whose schema already exists.

## Schema drift found and reconciled before baseline
- Before squashing, `prisma migrate diff --from-schema=prisma --to-config-datasource --exit-code` detected drift between current Prisma schema and local DB.
- Differences included legacy Permission enum value EMAIL_READ, unused Banner buttonText/description columns, indexes, decimal precision, and Message nullability/defaults.
- Read-only inspection confirmed zero non-null Banner buttonText/description values, zero role_permissions rows using EMAIL_READ, and zero Message rows missing recipientEmail/subject/preview.
- Generated DB-to-current-schema SQL with Prisma migrate diff and applied it using `prisma db execute`.
- Re-ran schema diff: `No difference detected`. Prisma validation passed.
- This alignment removed the zero-populated legacy Banner columns and old enum variant, adjusted indexes/types/defaults/nullability to current Prisma schema.

## Backup
- Before schema alignment and history reset, created and verified custom-format full DB dump:
  `/tmp/commerceos-before-migration-squash.dump`
  size 224,871 bytes; `pg_restore --list` verified 439 archive entries including TABLE DATA.
- Earlier backup from before Message/Notification consolidation remains at `/tmp/commerceos-before-messaging-merge.dump`.
- Do not move backups into the project or recreate `backend/backups/`.

## Verification
- `pnpm prisma migrate deploy`: PASS; no pending migrations.
- `pnpm prisma migrate status`: PASS; one migration found, database schema up to date.
- `pnpm prisma validate`: PASS.
- `pnpm prisma migrate diff --from-schema=prisma --to-config-datasource --exit-code`: PASS; no difference detected.
- Backend `git diff --check`: PASS.
- Temporary diagnostic scripts were removed.
- No commit or push.
