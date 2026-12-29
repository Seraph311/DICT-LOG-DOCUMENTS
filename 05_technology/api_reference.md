# API Reference

Base URL in development: `http://localhost:4000`. All API paths are under `/api`.
JSON request bodies are limited to 100 KB. Authenticated endpoints use the
`token` httpOnly cookie set by `POST /api/auth/login`.

## Conventions

- **Success responses:** JSON unless noted; CSV/PDF endpoints return attachments.
- **Error shape:**

  ```json
  { "error": { "message": "Validation failed", "fields": { "name": "Name is required" } } }
  ```

- **Common statuses:** `400` validation/bad request, `401` unauthenticated or
  invalid session/token, `403` authenticated but wrong role, `404` not found
  (checkout lookup uses a generic message), `409` conflict, `429` rate limited,
  `500` generic `Internal server error` with server-side logging.
- **Auth legend:** `Public` = no login required; `Staff` = `front_desk` or
  `administrator`; `Admin` = `administrator` only.

## Health and public lookups

| Method | Path | Auth | Request | Response / notes |
| --- | --- | --- | --- | --- |
| GET | `/api/health` | Public | — | `200 { "status": "ok" }` |
| GET | `/api/lookups` | Public | — | `200 { purposes: [names], offices: { serviceType: [names] }, regions: [names], age_groups: [labels] }`; active values only, sorted by `sort_order, id` or `id` for offices |

## Authentication

| Method | Path | Auth | Request | Response / notes |
| --- | --- | --- | --- | --- |
| POST | `/api/auth/login` | Public, 10 attempts/15 min/IP | `{ username, password }` (username trimmed, lowercased; 1–50 / 1–200 chars) | `200 { user: { id, username, full_name, role } }` and sets `token` cookie (8 h); `400` missing fields; `401` invalid credentials; `403` disabled account; `429` rate limit |
| POST | `/api/auth/logout` | Public | — | `200 { ok: true }`; clears `token` cookie |
| GET | `/api/auth/me` | Authenticated (`Staff` or `Admin`) | — | `200 { user: { id, username, full_name, role } }`; `401` if missing/invalid/expired or user inactive |

`requireAuth` reloads the user row from PostgreSQL on every request. A deactivated
user or changed role takes effect on the next request.

## Public visitor Time In

| Method | Path | Auth | Notes |
| --- | --- | --- | --- |
| POST | `/api/visitors/public` | Public, 60 requests/15 min/IP | Creates a visit with `created_by = NULL`, `source = 'public'`, server `visit_date` (Asia/Manila today), `time_in = now()`. Returns `201 { ok: true }`. |

Request body (Zod `publicVisitorSchema`):

- `name` — required, trimmed 1–120.
- `gender` — `Male`, `Female`, or `Others`.
- `purpose` — active purpose name from `purposes`.
- `purpose_other` — required non-empty when `purpose = 'Others'` (max 120); cleared
  otherwise.
- `contact_number` — `09XXXXXXXXX` or `+639XXXXXXXXX`.
- `website` — optional honeypot; any non-empty value fails validation (max 0).
- Sending a `time_in` property is rejected with `400` ("time_in is set by the
  server"). A `visit_date` sent by the client is ignored/overridden.
- Server validates the purpose is active and writes an audit `create` row with
  `actor_id = NULL`.

## Staff visitor log

All routes below require `Staff` (`front_desk` or `administrator`) unless noted.

| Method | Path | Auth | Request | Response / notes |
| --- | --- | --- | --- | --- |
| POST | `/api/visitors` | Staff | Visitor fields (`name`, `gender`, `purpose`, optional `purpose_other`, `contact_number`, optional `visit_date`); `time_in` property rejected | `201 { visitor }`; front desk always gets today's Asia/Manila date; administrator may backdate via `visit_date`; `source = 'staff'`, server `time_in = now()` |
| GET | `/api/visitors` | Staff | Query: `q`, `from`, `to` (ISO date, ≤ today), `purpose`, `page` (default 1), `pageSize` (default 25, max 100), `includeVoided=true|false`, `inside=true|false` | `200 { data: [visitor rows], pagination: { page, pageSize, total, totalPages } }`; default excludes voided; `inside` means `time_in IS NOT NULL AND time_out IS NULL AND voided = false`; `from > to` → 400 |
| PATCH | `/api/visitors/:id` | Staff (some fields Admin) | Any of `visit_date`, `name`, `gender`, `purpose`, `purpose_other`, `contact_number`, `time_in`, `time_out` (ISO datetime with offset or `null`) | `200 { visitor }`; `403` if front desk sends `time_in`/`time_out` or changes `visit_date`; `400` no changes, invalid fields, or `time_out < time_in`; `404`; `409` voided; active purpose check; writes `edit` audit with diffs and time changes |
| POST | `/api/visitors/:id/close` | Staff | `{ reason }` required trimmed 1–200 | `200 { visitor }`; sets `time_out = now()`, `time_out_by = 'staff'`, `survey_completed = false`, `close_reason`; `404`; `409` voided or already timed out; audit `edit` |
| POST | `/api/visitors/:id/void` | Staff | `{ reason? }` optional trim max 200 | `200 { visitor }`; sets `voided = true`; `404`; `409` already voided; writes `void` audit |

Visitor row fields returned by staff list/create/update: `id`, `visit_date`,
`name`, `gender`, `purpose`, `purpose_other`, `contact_number`, `created_by`,
`created_at`, `updated_at`, `voided`, `time_in`, `time_out`, `time_out_by`,
`survey_completed`, `close_reason`, and (for mutations) `source` as part of the
`RETURNING *` row.

## Public Time Out (checkout)

| Method | Path | Auth | Request | Response / notes |
| --- | --- | --- | --- | --- |
| POST | `/api/checkout/start` | Public, 10 attempts/15 min/IP | `{ name, contact_number }` | Finds exactly one non-voided open visit today with matching trimmed lower-case name and contact number. `200 { token }` (JWT, 15 min, claims `visit_id` and `purpose: 'checkout'`). Any miss/bad format/multiple matches → same `404` generic message. |
| POST | `/api/checkout/complete` | Public with valid checkout token | `{ token, ...CSM fields }` | Verifies token (401 if missing/invalid/expired), validates CSM (400), then in one transaction inserts `csm_responses`, sets `time_out = now()`, `time_out_by = 'visitor'`, `survey_completed = true`, writes audit; `201 { response_id, time_out }`; `409` if visit already closed or voided |

The token is held in frontend React state only; reloading `/checkout/survey` loses
it and redirects to `/`.

## Public CSM survey

| Method | Path | Auth | Notes |
| --- | --- | --- | --- |
| POST | `/api/csm` | Public, 20 submissions/15 min/IP | Validates `csmSchema`, inserts `csm_responses`, writes audit `create` (`actor_id = NULL`), returns `201 { response: { id, response_date } }`. Unknown fields such as `email` are stripped by Zod and not stored. |

CSM body fields (`csmSchema`):

- `response_date` — required `YYYY-MM-DD`, real date, not after Asia/Manila today.
- `age_group` — one of `18-25`, `26-35`, `36-45`, `46-60`,
  `60 and above (60 pataas)`, `Other`.
- `age_other` — required non-blank ≤30 when `age_group = 'Other'`; must be absent or
  blank otherwise.
- `sex` — `Male`, `Female`, `Prefer not to say`.
- `gender` — `Masculine`, `Feminine`, `Non-Binary`, `Prefer Not to Say`, `Other`.
- `gender_other` — required non-blank ≤50 when `gender = 'Other'`; absent/blank
  otherwise.
- `region` — one of the 17 region labels implemented in validation.
- `service_type` — `External/Serbisyong Panlabas` or `Internal/Serbisyong Panloob`.
- `office` — must belong to the selected service type's office list.
- `comment` — optional, trimmed, max 1000.
- `website` — optional honeypot; any non-empty value rejects submission.

## Administrator analytics

All endpoints require `Admin`.

| Method | Path | Request | Response / notes |
| --- | --- | --- | --- |
| GET | `/api/dashboard/summary` | `month=YYYY-MM` (2000–9999, valid month required) | `{ month, total, male, female, today }`; counts non-voided visits in the month; `today` is today's Asia/Manila non-voided count (not restricted to the selected month); `Others` counts are in `total` but not in `male`/`female` |
| GET | `/api/dashboard/analytics` | `from`, `to` (ISO real dates, `from <= to`) | `{ from, to, byPurpose: [{purpose,count}], byDay: [{day,count}], byMonth: [{month,count}], byGender: [{gender,count}] }`; non-voided only; inclusive range |
| GET | `/api/csm/summary` | `from`, `to` (same date rules) | `{ from, to, total, byServiceType, byOffice, byAgeGroup, byRegion, bySex, byGender }`; each breakdown array has `{ label, count }`; inclusive response date range |
| GET | `/api/csm/comments` | `page` (default 1), `pageSize` (default 10, max 50) | `{ data: [{ date, service_type, office, comment }], pagination }`; only non-blank comments; across all dates; ordered newest first |
| GET | `/api/forecast` | `granularity=week` (default) or `month` | Forecast object from `calculateForecast`; see [`forecast_algorithm.md`](forecast_algorithm.md) |
| GET | `/api/export/summary.csv` | `from`, `to` | `text/csv` attachment `visitor-summary-<from>-to-<to>.csv`; aggregate visitor and CSM sections; no PII; writes `export` audit |
| GET | `/api/export/summary.pdf` | `from`, `to` | `application/pdf` attachment; same aggregate content; writes `export` audit |

## Administration (`/api/admin`)

All endpoints require `Admin`.

### Users

| Method | Path | Request | Response / notes |
| --- | --- | --- | --- |
| GET | `/api/admin/users` | — | `{ users: [{ id, username, full_name, role, is_active, created_at }] }` ordered by username |
| POST | `/api/admin/users` | `{ username, full_name, role, password }`; username trimmed/lowercased 3–50 `[a-z0-9_]`; full_name 1–120; role `front_desk|administrator`; password 8–200 | `201 { user }`; bcrypt hash cost 12; duplicate username `409`; audit `create` on `user` |
| PATCH | `/api/admin/users/:id` | Any of `{ full_name, role, is_active }` | `200 { user }`; `400` no changes, self-deactivation, or self-demotion; `404`; audit `edit` |
| POST | `/api/admin/users/:id/reset-password` | `{ password }` 8–200 | `200 { ok: true }`; updates bcrypt hash; `404`; audit `edit` with action `reset_password`. No UI exists for this endpoint. |

### Lookups

`:type` must be `purposes`, `offices`, or `regions` (not `age_groups`).

| Method | Path | Request | Response / notes |
| --- | --- | --- | --- |
| GET | `/api/admin/lookups/:type` | — | `{ items: [...] }` with all rows including inactive; fields depend on type (purposes include `is_other`, `sort_order`; offices include `service_type`; regions include `sort_order`) |
| POST | `/api/admin/lookups/:type` | `{ name, active?, service_type? }`; `service_type` required for offices and forbidden for other types | `201 { item }`; duplicate `409`; audit `create` on singular entity name; `active` in body is validated but insertion uses table defaults |
| PATCH | `/api/admin/lookups/:type/:id` | `{ name?, active? }`; `service_type` rejected for all types (offices cannot change service type) | `200 { item }`; `404`; duplicate `409`; audit `edit` |

### Audit log

| Method | Path | Request | Response / notes |
| --- | --- | --- | --- |
| GET | `/api/admin/audit` | `action` (one of the five actions), `user` (ILIKE substring on username/full_name), `from`, `to` (`YYYY-MM-DD`), `page` (default 1), `pageSize` (default 25, max 100) | `{ data: [{ id, action, entity, entity_id, created_at, username, full_name, details }], pagination }` newest first; `details` recursively removes keys `email`, `contact_number`, `password`, `password_hash` |

## Legacy CSV import (`/api/import`)

All endpoints require `Admin`. Upload field name is `file`; multipart body may also
include `mapping` (JSON object string mapping schema field → CSV column index) and,
for confirm, `confirmPreviousImport=true`. Files must have `.csv` name or
`text/csv` MIME and be at most 5 MB. CSV parsing handles quoted cells and BOM.

| Method | Path | Request | Response / notes |
| --- | --- | --- | --- |
| GET | `/api/import/status` | — | `{ importedAt }` — latest `created_at` from audit rows with action `import` and entity `visitor_logs` (or `null`) |
| POST | `/api/import/visitors` | multipart `file`, optional `mapping` | Dry run only (no writes): returns `{ accepted, rejected, duplicates, mapped, headers, missingFields, importedAt, preview, rejectedRows, rejectedCsv, rowCount }` |
| POST | `/api/import/visitors/confirm` | same plus optional `confirmPreviousImport` | Re-runs dry run transactionally, requires no missing fields, requires `confirmPreviousImport=true` if a prior visitor import exists; inserts accepted rows with `source = 'import'`, `created_by = requester`, no `time_in`; creates `import_batches` row and audit `import`; returns report plus `{ accepted, rejectedCsv, batchId }` |
| POST | `/api/import/csm` | multipart `file`, optional `mapping` | Dry run for CSM; response same summary shape |
| POST | `/api/import/csm/confirm` | multipart `file`, optional `mapping` | Confirms CSM import transactionally; creates batch and audit |

Import behavior notes:

- Column aliases and normalization are in `se/backend/src/import/legacy.js`
  (e.g., date formats `YYYY-MM-DD`, `M/D/YYYY`, `Mon D, YYYY`; gender case
  normalization; `9XXXXXXXXX` → `09XXXXXXXXX`; legacy external/internal office
  columns merged into one office; email/timestamp columns ignored).
- Visitor duplicates compare normalized date, lower-case trimmed name, contact
  number, and purpose against earlier rows in the same file and non-voided DB rows.
  CSM duplicates compare date, age fields, sex, gender fields, region, service
  type, office, and comment.
- Rejected-row CSV uses `row_number,reason`; formula prefixes are neutralized.
- The CSM import fields are `response_date`, `age_group`, `sex`, `gender`, `region`,
  `service_type`, `office`; `comment` is not in the legacy CSM field list and is
  not imported through this endpoint.
- `mapping` values must be integer CSV column indexes present in the upload;
  invalid mapping JSON returns 400.

## Rate-limit summary

| Endpoint | Window | Limit |
| --- | --- | --- |
| `POST /api/auth/login` | 15 min | 10 |
| `POST /api/visitors/public` | 15 min | 60 |
| `POST /api/checkout/start` | 15 min | 10 |
| `POST /api/csm` | 15 min | 20 |

All use the default in-memory store. In a multi-instance deployment this store
would need to be shared; that is not configured in this repository.
