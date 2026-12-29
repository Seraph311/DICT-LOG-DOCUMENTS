# Migrations, Schema Snapshot, and Synthetic Seed

## Migration runner

`se/backend/scripts/migrate.js` (`npm run migrate`) applies plain SQL files from
`se/database/migrations/` in filename order.

- Acquires a PostgreSQL advisory lock `hashtext('dict_logsheet_migrations')` so two
  runners do not apply migrations concurrently.
- Creates `schema_migrations(version, checksum, applied_at)` if needed.
- Computes a SHA-256 checksum for each migration file and records it.
- Skips already-applied migrations whose checksum matches; exits with an error if
  an applied file changed.
- Applies each pending migration in a transaction and rolls back on failure.

`se/database/schema.sql` is a `pg_dump --schema-only` snapshot of the final schema
from migrations 001–012. It is intended for reference/manual setup; the repository
documents that migrations and the snapshot should **not** both be applied to the
same fresh database.

## Migration history

| File | Summary |
| --- | --- |
| `001_lookups.sql` | Creates `purposes`, `offices`, `regions`, `age_groups` |
| `002_users.sql` | Creates `users` (initially allows `front_desk`, `reviewer`, `administrator`) |
| `003_visitor_logs.sql` | Creates `visitor_logs` with constraints and indexes; `created_by` initially NOT NULL |
| `004_csm_responses.sql` | Creates `csm_responses` with initial `email` column, FKs, and list checks |
| `005_audit_log_and_imports.sql` | Creates `audit_log` and `import_batches` with indexes |
| `006_public_visitor_logs.sql` | Makes `visitor_logs.created_by` and `audit_log.actor_id` nullable; adds `source` (public/staff) |
| `007_import_source.sql` | Extends `source` check to include `import` |
| `008_active_lookups_and_import_duplicates.sql` | Adds `active` to `regions` and `age_groups`; adds `duplicate_count` to `import_batches` |
| `009_csm_other_and_comments.sql` | Adds `age_other`, `gender_other`, `comment`; adds `Other` age group; backfills legacy Other values; adds constraints |
| `010_remove_csm_email.sql` | Drops the CSM email check constraint and `email` column |
| `011_remove_reviewer_role.sql` | Migrates existing `reviewer` users to `front_desk`; restricts role check to two roles |
| `012_visitor_time_tracking.sql` | Adds `time_in`, `time_out`, `time_out_by`, `survey_completed`, `close_reason`; adds time-order check |

Git history shows the migrations were added incrementally alongside features from
2026-11-11 through 2026-11-26. The schema snapshot was generated during the
2026-12-29 repository reorganization and was verified to apply cleanly to a
temporary database.

## Synthetic development seed

`se/database/seeds/seed.js` (`npm run seed`) is guarded: it prints a notice and exits
with status 1 when `NODE_ENV=production`.

It seeds or ensures:

- 5 purposes, 15 offices, 17 regions, 6 age groups.
- 2 synthetic users: `frontdesk` (`front_desk`, display name "Faye Frontdesk") and
  `admin` (`administrator`, display name "Ada Administrator"). Password hashes use
  bcrypt cost 12 and the `SEED_DEMO_PASSWORD` environment value (default
  `Demo#2026`; development only). Existing matching usernames are updated.
- If `visitor_logs` is empty: 300 synthetic visitor logs over approximately the
  previous six months, including 3 open visits dated today with fabricated names
  and contact numbers in the `0917…` range. Some rows are voided/closed by staff
  by design. Uses a deterministic PRNG seed (`20261111`).
- If `csm_responses` has fewer than 150 rows: fills up to 150 synthetic CSM rows
  over approximately the previous six months, including synthetic comments and
  `Other` age/gender examples.
- Seed logs a summary count after completion.

Times/date generation uses Asia/Manila dates but calls local `setHours(0,0,0,0)`
on date objects constructed with `+08:00`; this is timezone-sensitive (noted in
[`../12_issues_and_improvements/issues_and_recommendations.md`](../12_issues_and_improvements/issues_and_recommendations.md)).
The seed is intended for local development/testing, not deployment evidence.

## Backup helper

`se/scripts/backup.js` (`npm run backup [-- path/to/file.dump]`) runs
`pg_dump --format=custom` using libpq environment variables so database passwords
are not exposed on the command line. It writes to `backups/` by default
(`backups/` is gitignored). The helper was exercised against a temporary dump path
during the 2026-12-29 verification; restore automation is not included.
