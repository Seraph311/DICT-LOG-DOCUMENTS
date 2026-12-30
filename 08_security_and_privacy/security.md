# Security

This document describes security controls implemented in the source repository and
identifies limitations. It is not a penetration-test report or a compliance
certification.

## Authentication

| Control | Implementation |
| --- | --- |
| Password storage | bcrypt cost 12 (`backend/src/routes/admin.js`, seed); password hashes never returned by APIs |
| Session transport | JWT in `token` cookie: `httpOnly`, `SameSite=Lax`, `secure` when `NODE_ENV=production`, path `/`, 8-hour expiry |
| Signing secret | `JWT_SECRET` required; `server.js` exits if missing or shorter than 32 characters |
| Login rate limit | 10 attempts per IP per 15 minutes; 429 response |
| User lookup | Username lowercased/trimmed before lookup; invalid credentials return 401; disabled accounts with correct password return 403 |
| Session freshness | `requireAuth` reloads `id`, `username`, `full_name`, `role`, `is_active` from PostgreSQL on every request; missing/inactive user gets 401 and cookie cleared |
| Logout | Clears cookie; no server-side session table |
| Checkout token | Separate signed JWT (`visit_id`, `purpose: 'checkout'`) valid 15 minutes; not tied to login cookie |

### Limitations

- No multi-factor authentication.
- No session revocation list or password-version check; changing a password does
  not invalidate already-issued JWT cookies before their 8-hour expiry unless the
  account is deactivated.
- Login timing/user existence is partially mitigated by generic 401 for wrong
  username/password; a valid password on a disabled account returns a specific 403.
- Rate limits use `express-rate-limit`'s default in-memory store (per process,
  resets on restart), not a shared store for horizontal scaling.
- `TRUST_PROXY` defaults to `loopback`; it must be configured correctly behind a
  reverse proxy or rate limiting will see proxy addresses (README instructs setting
  it to match deployment topology).

## Authorization

- Role checks are enforced in the API by `requireAuth` + `requireRole`.
- Administrator-only: dashboard summary/analytics, CSM summary/comments, forecast,
  exports, import, all `/api/admin/*` routes.
- Front desk and administrator: all staff visitor-log routes, with field-level
  restrictions:
  - Front desk cannot change `visit_date` or correct `time_in`/`time_out`.
  - Front desk entries are forced to today; administrators may backdate.
- Frontend route protection uses `ProtectedRoute` for UX; API authorization remains
  the enforcement point.
- Administrator cannot deactivate or demote their own account.
- Public side has no visitor read, update, or delete endpoints. Public CSM and Time
  In are write-only; Time Out requires a valid checkout token.

## Input validation

- Client-side validation provides immediate feedback; server-side Zod schemas are
  authoritative and re-check all allow-lists and formats:
  - Visitor name (trim 1–120), gender (`Male`, `Female`, `Others`), active purpose,
    `purpose_other` required iff `Others` (≤120), PH mobile regex
    `^(09\d{9}|\+639\d{9})$`, date real and not in the future (Asia/Manila today).
  - CSM date real and not future; age group/sex/gender/region/service type/office
    allow-lists; office must match service type; Other descriptions required/forbidden
    consistently (30/50 chars); comment ≤1000; honeypot empty.
  - Dashboard/analytics real dates and ordered range; month format `YYYY-MM`
    (year 2000–9999).
  - IDs coerced to positive integers.
- Database constraints duplicate critical protections (phone regex, enum checks,
  trimmed length checks, `purpose_other` consistency, `time_out >= time_in`,
  referential integrity, unique keys).
- JSON body limit 100 KB; CSV upload 5 MB with `.csv`/`text/csv` filter and
  in-memory storage.
- SQL queries use `pg` parameters. Dynamic identifiers in admin lookup updates come
  from the fixed `LOOKUPS` map; update `SET` fields come from allow-lists.

## Output and injection safety

- React escapes rendered values; comments are stored and shown as text (a test
  stores an HTML-looking comment as plain text).
- CSV export and rejection CSV neutralize spreadsheet formula prefixes (`=`, `+`,
  `-`, `@`) with a leading apostrophe and quote cells containing commas/quotes/newlines.
- PDF report text also neutralizes formula-prefix characters.
- Exports are aggregate-only: no visitor names, contact numbers, CSM comments, or
  emails.
- Error handler returns generic `Internal server error` for 5xx; server logs the
  error. 4xx errors return controlled messages/field errors.
- Helmet sets security headers; CORS allows only `CLIENT_ORIGIN` with credentials.

## Audit trail

- Every create/edit/void/import/export action in the application writes to
  `audit_log`:
  - Visitor create/edit/void/close and checkout completion.
  - Public visitor Time In and public CSM.
  - Imports (batch id as entity id).
  - CSV/PDF exports (format/from/to).
  - User and lookup create/edit (including password reset as `edit` with
    `action: 'reset_password'`, not the password itself).
- Audit writes use the caller's transaction client so they commit/rollback with the
  change.
- `details` avoid passwords, password hashes, contact numbers, and email; the audit
  read endpoint recursively redacts `email`, `contact_number`, `password`, and
  `password_hash` keys as defense in depth.
- Visitor edits record before/after snapshots excluding the contact number, mark
  contact number changes as `"changed"`, and record time changes as ISO strings.
- Audit log access is administrator-only. The UI exposes only an action filter and
  the first 50 rows; the API supports action, user, date range, and pagination.

## Privacy-supporting security design

- CSM responses are not linked to visitor logs; no visitor ID or foreign key is
  stored in `csm_responses`.
- Public visitor endpoints cannot read records; public checkout returns the same
  generic 404 for missing, wrong, and ambiguous matches to reduce enumeration.
- Checkout token binds only the visit ID and purpose for 15 minutes.
- Voiding preserves rows instead of deleting them; there is no delete API for
  visitor logs or CSM responses.
- CSM collects no email, name, or contact number (email column removed by migration
  010).
- Repository commits exclude `.env` and sensitive files via `.gitignore`; the seed
  refuses `NODE_ENV=production`.

## Operational security gaps

- No production deployment configuration, TLS termination, reverse proxy hardening,
  database TLS/role least-privilege setup, or secret manager is included.
- No dependency audit automation/CI; historical and current audit observations are
  recorded in [`../07_testing/test_results.md`](../07_testing/test_results.md).
- No automated backup schedule/retention or tested restore procedure; only a manual
  backup helper exists.
- No monitoring, alerting, or centralized log management.
- No formal threat model, penetration test, or security sign-off in the repository.
- Public forms do not enforce a consent step in the UI. During the local
  side-by-side trial, the project team reports asking visitors verbally before
  entering their information in the prototype; see the
  [`deployment record`](../10_deployment/deployment_record.md).
- Sensitive personal data (visitor names and contact numbers) is shown to staff in
  the visitor log as required for operations; UI access is role-restricted but
  shared-workstation safeguards are not specified.
