# Requirements Specification

Requirements below are derived from the existing Google Sheets/CSM fields
supplied by the team and from behavior actually present in the source repository
at commit `a5f47b0`. Status values are: **Implemented**, **Partially implemented**,
or **Not implemented**.

## Functional requirements

### Public visitor and CSM functions

| ID | Requirement | Status | Evidence / notes |
| --- | --- | --- | --- |
| FR-01 | Provide a public landing page with Time In and Time Out actions | Implemented | `frontend/src/pages/PublicVisitorPage.jsx`, route `/` |
| FR-02 | Public Time In captures date (server-forced to today in Asia/Manila), name, gender, purpose (Others requires description), and PH mobile number; client-supplied `time_in` is rejected | Implemented | `POST /api/visitors/public`, `backend/src/validation/visitors.js`, `routes/visitors.js` |
| FR-03 | Record `time_in` on the server and audit the public creation without a user account | Implemented | `visitors.js` transaction; `source = 'public'`; audit `actor_id` null |
| FR-04 | Apply public honeypot and rate-limit protection to Time In and CSM/checkout endpoints | Implemented (server) / Partially implemented (visitor UI) | Server validates `website` must be empty; rate limits 60/15 min for Time In, 20/15 min for CSM, 10/15 min for checkout start. The visitor UI honeypot input is not bound to state and the payload hardcodes `website: ''` (see issues). |
| FR-05 | Public Time Out finds the visitor's open visit today by matching name and contact number, then allows Time Out only after a valid CSM survey | Implemented | `POST /api/checkout/start` → 15-minute signed JWT; `POST /api/checkout/complete` saves CSM and closes visit in one transaction |
| FR-06 | Return the same generic 404 for missing, wrong-format, wrong-detail, or ambiguous checkout lookups | Implemented | `routes/checkout.js`; tested |
| FR-07 | Provide a standalone public CSM survey with date, age group, sex, gender, region, service type, office, optional comment, and Other descriptions | Implemented | `frontend/src/pages/SurveyPage.jsx`, `POST /api/csm`, `/survey` |
| FR-08 | Show the CSM confidentiality notice and contact points and do not collect email | Implemented | Survey page constants; migration 010 removed `email`; test confirms no email column |
| FR-09 | Do not provide public visitor read, update, delete, or standalone void endpoints | Implemented | Only public visitor route is write-only `POST /api/visitors/public` |
| FR-10 | CSM responses remain separate from visitor logs (no visitor reference column) | Implemented | Schema has no visitor FK in `csm_responses`; tested |

### Staff visitor-log functions

| ID | Requirement | Status | Evidence / notes |
| --- | --- | --- | --- |
| FR-11 | Authenticate staff with username/password and an httpOnly JWT cookie | Implemented | `routes/auth.js`, `middleware/auth.js`; cookie 8 hours |
| FR-12 | Support roles `front_desk` and `administrator` only; legacy `reviewer` migrated to `front_desk` | Implemented | Migration 011; DB check constraint |
| FR-13 | Front desk and administrators can create staff visitor entries dated today; clients cannot set `time_in` | Implemented | `POST /api/visitors`; date forced to today for front desk; admin may backdate |
| FR-14 | List/search/filter/paginate visitor logs by name, date range, purpose, voided inclusion, and "still inside" | Implemented | `GET /api/visitors`; `VisitorTable.jsx` |
| FR-15 | Edit visitor details; editing is blocked for voided records; purpose consistency enforced | Implemented | `PATCH /api/visitors/:id`; audit diff generated |
| FR-16 | Only administrators may change `visit_date` or correct `time_in`/`time_out`; corrections are audited | Implemented | Role check in `routes/visitors.js`; tested |
| FR-17 | Front desk and administrators can void a visit with an optional reason; voided records are kept and cannot be edited or timed out | Implemented | `POST /api/visitors/:id/void`; `void` audit action |
| FR-18 | Staff can close an open visit without a survey only by supplying a reason; visit is marked `time_out_by = 'staff'`, `survey_completed = false`, and audited | Implemented | `POST /api/visitors/:id/close`; tested |
| FR-19 | Public Time Out closes the visit with `time_out_by = 'visitor'`, `survey_completed = true`, and creates exactly one CSM row in the same transaction | Implemented | `routes/checkout.js`; tested |
| FR-20 | Reject a public Time Out completion that is already closed, voided, or invalid/expired token | Implemented | `POST /api/checkout/complete` returns 401/409; tested |

### Administrator functions

| ID | Requirement | Status | Evidence / notes |
| --- | --- | --- | --- |
| FR-21 | Monthly visitor summary: total, male, female, and today's active visits | Implemented | `GET /api/dashboard/summary`; voided records excluded; month boundaries inclusive |
| FR-22 | Range analytics by purpose, day, month, and gender | Implemented | `GET /api/dashboard/analytics` |
| FR-23 | CSM summaries by service type, office, age group, region, sex, and gender, plus comments list | Implemented | `GET /api/csm/summary`, `GET /api/csm/comments` |
| FR-24 | Visitor-volume forecast for weekly and monthly granularity with holdout accuracy metrics | Implemented | `GET /api/forecast?granularity=week|month`; UI requests weekly |
| FR-25 | Export summary reports as CSV and PDF with aggregates only; no names, phone numbers, or CSM comment text; neutralize spreadsheet formula prefixes | Implemented | `GET /api/export/summary.csv`, `.pdf`; tested |
| FR-26 | User management: list, create, update role/active status, and reset password via API | Implemented (reset password API only) | `/api/admin/users`; no reset-password UI; admin cannot deactivate or demote self |
| FR-27 | Lookup management for purposes, offices, and regions | Implemented (age groups not manageable) | `/api/admin/lookups/:type`; UI exposes three types only |
| FR-28 | Audit log viewer with action filter in UI and action/user/date/pagination filters in API | Implemented | `GET /api/admin/audit`; UI only filters by action and page 1, 50 rows |
| FR-29 | Legacy CSV import for visitors and CSM responses: dry run, column mapping, duplicate detection, confirm, rejected-row CSV, batch record | Implemented | `/api/import/*`; CSM comment column is not mapped |
| FR-30 | Guard against repeated legacy visitor imports unless the administrator confirms continuation | Implemented | `confirmPreviousImport=true` required when prior visitor import exists |
| FR-31 | Account deactivation and role changes take effect on the next request | Implemented | `requireAuth` reloads user from DB every request |

### System/data functions

| ID | Requirement | Status | Evidence / notes |
| --- | --- | --- | --- |
| FR-32 | Store data in PostgreSQL using versioned SQL migrations with checksums | Implemented | 12 migrations; `backend/scripts/migrate.js` |
| FR-33 | Provide synthetic development seed that refuses production (`NODE_ENV=production`) | Implemented | `database/seeds/seed.js`; 300 visitors, 150 CSM, 5 purposes, 15 offices, 17 regions, 6 age groups, 2 demo users |
| FR-34 | Provide a database backup helper | Implemented | `scripts/backup.js` using `pg_dump --format=custom` |
| FR-35 | Provide high-level documentation and setup steps for developers | Implemented | `se/README.md`, `se/database/README.md`, `se/tests/README.md` |
| FR-36 | Automated browser/UI test suite | Not implemented | Repository tests are API/integration and verification scripts; historical headless Chrome checks were manual |
| FR-37 | Docker/CI/production deployment configuration | Not implemented | No Dockerfile, CI config, or process-manager config in the repository |

## Non-functional requirements

| ID | Requirement | Status / evidence |
| --- | --- | --- |
| NFR-01 | Validate on client and server and reject values outside allow-lists | Implemented with gaps: Zod server validation; client validation; CSM server rejects future dates while client does not (see issues) |
| NFR-02 | Keep contact numbers and CSM comments out of aggregate dashboards and exports | Implemented: dashboards/exports return aggregate data only; comments are a separate admin-only list; tests verify exports contain no names/phone/comment |
| NFR-03 | Protect session cookies | Implemented: httpOnly, SameSite=Lax, `secure` when `NODE_ENV=production`, 8-hour expiry, JWT secret minimum 32 characters enforced at server start |
| NFR-04 | Hash passwords | Implemented: bcrypt cost 12 for creation/reset; seed uses bcrypt 12 |
| NFR-05 | Restrict access by role at API and UI route levels | Implemented: `requireAuth`/`requireRole`; `ProtectedRoute`; tested role matrix |
| NFR-06 | Limit abuse of anonymous endpoints | Implemented: express-rate-limit rules for login, public Time In, CSM, checkout start; default in-memory store |
| NFR-07 | Avoid SQL injection | Implemented: parameterized `pg` queries; dynamic SQL identifiers come from fixed lookup map/allow-list, not user input |
| NFR-08 | Avoid spreadsheet formula injection in exports/rejected rows | Implemented: cells starting with `=`, `+`, `-`, `@` receive a leading apostrophe; tested |
| NFR-09 | Preserve records instead of hard-deleting visitor logs | Implemented: `voided` flag; no DELETE route |
| NFR-10 | Keep audit entries consistent with the data change | Implemented: audit insert uses the same transaction/client; actor null for public; readable audit redacts sensitive keys |
| NFR-11 | Use only synthetic data in the repository | Implemented: seed/fixtures are fabricated; `.gitignore` excludes `.env`, real/private data folders; `.env` untracked |
| NFR-12 | Support responsive public/staff pages | Partially verified: CSS includes responsive rules; historical 360px headless Chrome check recorded; no automated UI suite |
| NFR-13 | Logically separate CSM responses from visitor logs | Implemented by schema and checkout transaction design |
| NFR-14 | Gracefully handle missing history for forecasts | Implemented: minimum 8 weeks or 4 months; returns empty forecast with explanatory note |
| NFR-15 | Keep sensitive values out of logs/audit details | Implemented in application code: audit details exclude passwords/contact numbers/email; error handler returns generic 500 message; server logs errors on 5xx only |
| NFR-16 | Operability/observability (metrics, monitoring, centralized logs) | Not implemented / not specified |

## Constraints and data rules

- Contact numbers must match `^(09\d{9}|\+639\d{9})$` at API and database level.
- Names are 1–120 trimmed characters; purpose descriptions 1–120 when `Others`.
- `visitor_logs.purpose` must reference an active `purposes.name` at write time.
- `visitor_logs.visit_date` cannot be in the future relative to Asia/Manila today.
- CSM `response_date` cannot be in the future; office must belong to the selected
  service type; `Other` age/gender requires description; non-Other must not include
  those descriptions; comment maximum 1,000 characters.
- `visitor_logs` requires `time_out >= time_in` when both are set.
- One active (non-voided) visitor row is not deduplicated by the database; duplicate
  detection applies only to CSV import.
- CSM response count is independent from visitor logs; the public checkout creates
  one survey row per completed visit but the schema does not store the link.

## Acceptance criteria traceability

The automated and verification tests mapping to these requirements are listed in
[`../07_testing/test_cases.md`](../07_testing/test_cases.md). Results are recorded in
[`../07_testing/test_results.md`](../07_testing/test_results.md).
