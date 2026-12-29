# Entity-Relationship Diagram

The database is PostgreSQL 16. The final schema is produced by migrations 001–012
and summarized in `se/database/schema.sql`. There are ten tables, including the
migration ledger `schema_migrations`.

```mermaid
erDiagram
    USERS ||--o{ VISITOR_LOGS : "created_by (nullable)"
    USERS ||--o{ AUDIT_LOG : "actor_id (nullable)"
    USERS ||--o{ IMPORT_BATCHES : "uploaded_by"
    PURPOSES ||--o{ VISITOR_LOGS : "purpose"
    AGE_GROUPS ||--o{ CSM_RESPONSES : "age_group"
    REGIONS ||--o{ CSM_RESPONSES : "region"
    OFFICES ||--o{ CSM_RESPONSES : "office and service_type"

    USERS {
        int id PK
        text username UK
        text full_name
        text role
        text password_hash
        boolean is_active
        timestamptz created_at
    }

    VISITOR_LOGS {
        bigint id PK
        date visit_date
        text name
        text gender
        text purpose FK
        text purpose_other
        text contact_number
        int created_by FK
        timestamptz created_at
        timestamptz updated_at
        boolean voided
        text source
        timestamptz time_in
        timestamptz time_out
        text time_out_by
        boolean survey_completed
        varchar close_reason
    }

    CSM_RESPONSES {
        bigint id PK
        date response_date
        text age_group FK
        text age_other
        text sex
        text gender
        text gender_other
        text region FK
        text service_type
        text office
        text comment
        timestamptz created_at
    }

    PURPOSES {
        int id PK
        text name UK
        boolean is_other
        int sort_order
        boolean active
    }

    OFFICES {
        int id PK
        text name
        text service_type
        boolean active
    }

    REGIONS {
        int id PK
        text name UK
        int sort_order
        boolean active
    }

    AGE_GROUPS {
        int id PK
        text label UK
        int sort_order
        boolean active
    }

    AUDIT_LOG {
        bigint id PK
        int actor_id FK
        text action
        text entity
        text entity_id
        jsonb details
        timestamptz created_at
    }

    IMPORT_BATCHES {
        bigint id PK
        text filename
        int uploaded_by FK
        int row_count
        int success_count
        int error_count
        int duplicate_count
        text status
        timestamptz created_at
    }

    SCHEMA_MIGRATIONS {
        text version PK
        text checksum
        timestamptz applied_at
    }
```

## Relationship and integrity rules

| Relationship | Cardinality | Nullability / behavior |
| --- | --- | --- |
| `visitor_logs.created_by` → `users.id` | Many logs per user | Nullable; `NULL` for public/anonymous Time In. No cascade delete configured. |
| `audit_log.actor_id` → `users.id` | Many audit rows per user | Nullable; `NULL` for public actions. |
| `import_batches.uploaded_by` → `users.id` | Many batches per user | Required. |
| `visitor_logs.purpose` → `purposes.name` | Many logs per purpose | Required; updates to purpose name cascade. API additionally requires the purpose to be active at insertion. |
| `csm_responses.age_group` → `age_groups.label` | Many responses per age group | Required; label updates cascade. |
| `csm_responses.region` → `regions.name` | Many responses per region | Required; name updates cascade. |
| `csm_responses (office, service_type)` → `offices (name, service_type)` | Many responses per office/service type | Composite FK ensures the office belongs to the selected service type; updates cascade. |
| `csm_responses` ↔ `visitor_logs` | None | **No foreign key or shared identifier.** The two datasets are intentionally separate. The public checkout flow inserts a CSM row and closes the visit in one transaction without storing a link. |

## Referential notes

- `users` uses `username` uniqueness and a check that `username = lower(username)`;
  there is no email column.
- `offices` has a composite unique constraint `(name, service_type)`, allowing the
  same office name to appear for different service types if needed.
- `purposes`, `regions`, and `age_groups` have unique name/label constraints.
- No `ON DELETE` clauses are specified; the application has no user deletion
  endpoint and uses voiding for visitor logs. Deleting referenced lookup or user
  rows directly in SQL would be restricted by the foreign keys.
- `schema_migrations` is created by the migration runner, not a migration file.

See [`data_dictionary.md`](data_dictionary.md) for every column, check constraint,
and index.
