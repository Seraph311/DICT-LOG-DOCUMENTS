# Data Dictionary

Source: migrations `001`–`012` and generated `se/database/schema.sql` (PostgreSQL
16.15). All tables are in schema `public`. Identity columns use
`GENERATED ALWAYS AS IDENTITY`. Timestamps are `timestamptz` unless noted.

## `age_groups`

| Column | Type | Null | Default | Constraints / notes |
| --- | --- | --- | --- | --- |
| `id` | `integer` | No | identity | Primary key |
| `label` | `text` | No | — | Unique; referenced by `csm_responses.age_group` |
| `sort_order` | `integer` | No | `0` | Ordering for lookup responses |
| `active` | `boolean` | No | `true` | Added by migration 008; inactive groups omitted from public lookups |

Seed values (6): `18-25`, `26-35`, `36-45`, `46-60`, `60 and above (60 pataas)`,
`Other`.

## `audit_log`

| Column | Type | Null | Default | Constraints / notes |
| --- | --- | --- | --- | --- |
| `id` | `bigint` | No | identity | Primary key |
| `actor_id` | `integer` | Yes | — | FK → `users.id`; `NULL` for public/checkout actions |
| `action` | `text` | No | — | Check: `create`, `edit`, `void`, `import`, `export` |
| `entity` | `text` | No | — | Logical entity name such as `visitor_log`, `csm_response`, `user`, `summary` |
| `entity_id` | `text` | Yes | — | Identifier stored as text |
| `details` | `jsonb` | No | `'{}'::jsonb` | JSON details; sensitive keys redacted on API read |
| `created_at` | `timestamptz` | No | `now()` | Indexed descending |

Indexes: `audit_log_actor_idx (actor_id)`,
`audit_log_created_at_idx (created_at DESC)`.

## `csm_responses`

| Column | Type | Null | Default | Constraints / notes |
| --- | --- | --- | --- | --- |
| `id` | `bigint` | No | identity | Primary key |
| `response_date` | `date` | No | `CURRENT_DATE` | Indexed |
| `age_group` | `text` | No | — | FK → `age_groups.label` ON UPDATE CASCADE |
| `age_other` | `text` | Yes | — | Required non-blank ≤30 chars when `age_group = 'Other'`; must be `NULL` otherwise |
| `sex` | `text` | No | — | Check: `Male`, `Female`, `Prefer not to say` |
| `gender` | `text` | No | — | Check: `Masculine`, `Feminine`, `Non-Binary`, `Prefer Not to Say`, `Other` |
| `gender_other` | `text` | Yes | — | Required non-blank ≤50 chars when `gender = 'Other'`; must be `NULL` otherwise |
| `region` | `text` | No | — | FK → `regions.name` ON UPDATE CASCADE |
| `service_type` | `text` | No | — | Check: `External/Serbisyong Panlabas`, `Internal/Serbisyong Panloob` |
| `office` | `text` | No | — | Composite FK `(office, service_type)` → `offices (name, service_type)` ON UPDATE CASCADE |
| `comment` | `text` | Yes | — | Check: `NULL` or length ≤1000 |
| `created_at` | `timestamptz` | No | `now()` | — |

Indexes: `csm_responses_response_date_idx (response_date)`,
`csm_responses_office_idx (office)`.

Notes: migration 010 removed the former `email` column and its check constraint.
There is no visitor identifier in this table.

## `import_batches`

| Column | Type | Null | Default | Constraints / notes |
| --- | --- | --- | --- | --- |
| `id` | `bigint` | No | identity | Primary key |
| `filename` | `text` | No | — | Uploaded file's original name |
| `uploaded_by` | `integer` | No | — | FK → `users.id` |
| `row_count` | `integer` | No | `0` | Check ≥0 |
| `success_count` | `integer` | No | `0` | Check ≥0 |
| `error_count` | `integer` | No | `0` | Check ≥0 |
| `duplicate_count` | `integer` | No | `0` | Check ≥0; added by migration 008 |
| `status` | `text` | No | `'pending'` | Check: `pending`, `completed`, `failed`; imports insert `completed` |
| `created_at` | `timestamptz` | No | `now()` | Indexed descending |

Index: `import_batches_created_at_idx (created_at DESC)`.

## `offices`

| Column | Type | Null | Default | Constraints / notes |
| --- | --- | --- | --- | --- |
| `id` | `integer` | No | identity | Primary key |
| `name` | `text` | No | — | Unique together with `service_type` |
| `service_type` | `text` | No | — | Check: External/Internal labels as above |
| `active` | `boolean` | No | `true` | Inactive offices omitted from public lookups |

Seed values: 8 external offices and 7 internal offices (see the existing-system
analysis).

## `purposes`

| Column | Type | Null | Default | Constraints / notes |
| --- | --- | --- | --- | --- |
| `id` | `integer` | No | identity | Primary key |
| `name` | `text` | No | — | Unique; referenced by `visitor_logs.purpose` |
| `is_other` | `boolean` | No | `false` | Seed marks `Others` as true; not dynamically used to validate `purpose = 'Others'` literal |
| `sort_order` | `integer` | No | `0` | Lookup ordering |
| `active` | `boolean` | No | `true` | Inactive omitted from public lookups and rejected for new writes |

Seed values (5): `PSA Appointment`, `eGovPH app Assistance`, `NBI Appointment`,
`SSS assistance`, `Others`.

## `regions`

| Column | Type | Null | Default | Constraints / notes |
| --- | --- | --- | --- | --- |
| `id` | `integer` | No | identity | Primary key |
| `name` | `text` | No | — | Unique |
| `sort_order` | `integer` | No | `0` | Lookup ordering |
| `active` | `boolean` | No | `true` | Added by migration 008; inactive omitted from public lookups |

Seed values (17): NCR, CAR, Region I–XIII, and BARMM using the full names defined
in `se/backend/src/validation/csm.js` and `se/database/seeds/seed.js`.

## `schema_migrations`

Created by `se/backend/scripts/migrate.js`.

| Column | Type | Null | Default | Constraints / notes |
| --- | --- | --- | --- | --- |
| `version` | `text` | No | — | Primary key; migration filename such as `001_lookups.sql` |
| `checksum` | `text` | No | — | SHA-256 of the SQL file |
| `applied_at` | `timestamptz` | No | `now()` | Application time |

The runner refuses to proceed if an already-applied migration file's checksum
differs.

## `users`

| Column | Type | Null | Default | Constraints / notes |
| --- | --- | --- | --- | --- |
| `id` | `integer` | No | identity | Primary key |
| `username` | `text` | No | — | Unique; check `username = lower(username)` |
| `full_name` | `text` | No | — | Display name |
| `role` | `text` | No | — | Check: `front_desk`, `administrator` (legacy `reviewer` migrated) |
| `password_hash` | `text` | No | — | bcrypt hash; never returned by API |
| `is_active` | `boolean` | No | `true` | Deactivated users receive 401 on next request |
| `created_at` | `timestamptz` | No | `now()` | — |

No email column. At least one administrator is needed to administer the system;
the seed creates two demo accounts. The API prevents self-deactivation and
self-demotion.

## `visitor_logs`

| Column | Type | Null | Default | Constraints / notes |
| --- | --- | --- | --- | --- |
| `id` | `bigint` | No | identity | Primary key |
| `visit_date` | `date` | No | `CURRENT_DATE` | API sets today for public/front desk; admin may backdate |
| `name` | `text` | No | — | Check trimmed length 1–120 |
| `gender` | `text` | No | — | Check: `Male`, `Female`, `Others` |
| `purpose` | `text` | No | — | FK → `purposes.name` ON UPDATE CASCADE; API requires active purpose |
| `purpose_other` | `text` | Yes | — | Check trimmed length 1–120; check: required iff `purpose = 'Others'` |
| `contact_number` | `text` | No | — | Check regex `^(09[0-9]{9}|\+639[0-9]{9})$` |
| `created_by` | `integer` | Yes | — | FK → `users.id`; `NULL` for public entries |
| `created_at` | `timestamptz` | No | `now()` | — |
| `updated_at` | `timestamptz` | No | `now()` | Updated by edit/void/close statements |
| `voided` | `boolean` | No | `false` | Void keeps row; blocks further edits/closures |
| `source` | `text` | No | `'staff'` | Check: `public`, `staff`, `import` |
| `time_in` | `timestamptz` | Yes | — | Added by migration 012; server-set for new entries, `NULL` for legacy/import rows |
| `time_out` | `timestamptz` | Yes | — | Added by migration 012 |
| `time_out_by` | `text` | Yes | — | Check: `visitor`, `staff` |
| `survey_completed` | `boolean` | No | `false` | True only for visitor checkout with CSM; staff closure sets false |
| `close_reason` | `varchar(200)` | Yes | — | Staff close reason; API requires non-empty ≤200 chars |

Indexes:
`visitor_logs_visit_date_idx (visit_date)`,
`visitor_logs_purpose_idx (purpose)`,
`visitor_logs_voided_visit_date_idx (voided, visit_date)`,
`visitor_logs_name_lower_idx (lower(name))`.

Additional check constraint: `visitor_logs_time_order` — `time_out >= time_in`
(allows either or both to be `NULL`). The constraint label
`visitor_logs_purpose_other_required` implements the allowed combinations:

- `purpose = 'Others'` → `purpose_other` must not be `NULL` (and must satisfy the
  separate trimmed-length check).
- `purpose <> 'Others'` → `purpose_other` must be `NULL`.

## Data-volume notes (development database)

The repository's development seed creates 300 synthetic visitor logs and 150
synthetic CSM responses, plus 5 purposes, 15 offices, 17 regions, 6 age groups,
and 2 demo users. The local development database used while writing this
documentation is not a deployment database; its data must not be reported as
deployment participation. See
[`../10_deployment/deployment_record.md`](../10_deployment/deployment_record.md).
