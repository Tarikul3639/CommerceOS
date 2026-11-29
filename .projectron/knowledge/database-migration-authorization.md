# Standing Database Migration Authorization

The project owner explicitly grants standing permission for CommerceOS implementation work to perform database migration operations without requesting per-operation approval.

This authorization includes:
- Creating and editing Prisma schema and migration files.
- Running Prisma format, validate and generate.
- Applying pending database migrations (including `prisma migrate deploy` / equivalent non-interactive deployment migration commands) when required by the implementation.
- Rolling forward or repairing migrations as needed.
- Deleting migration files, including the entire migration history directory, when the implementation task explicitly requires that change.
- Updating migration history/schema as part of approved project implementation.

Operational safeguards remain mandatory:
- Inspect the current schema, migration history, database target and migration status before applying or deleting migrations.
- Verify a recoverable database backup exists before destructive data/schema/history operations.
- Never run destructive reset/drop commands against a database unless the task specifically requires that outcome; standing permission does not mean choose destructive reset as a shortcut.
- Preserve data where possible and validate migration ordering, generated client, build and tests afterward.
- If the target database is ambiguous (e.g. local development vs staging vs production), inspect configuration and environment safely; do not print or expose secrets.
- Report exactly which migrations were applied/deleted and any remaining risk.

This replaces the previous assumption that explicit approval was needed before each database migration.