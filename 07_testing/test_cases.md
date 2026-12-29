# Test Cases and Coverage Map

The automated suite is `se/tests/app.test.js` (Vitest/Supertest). On 2026-12-29 it
reported **51 passing tests** (30 test declarations, with parameterized cases
expanding the total). The test names below are taken directly from the file.

## Automated API/integration suite

### Validation (`describe('validation')`)

| Test / case | What it checks |
| --- | --- |
| Rejects missing required CSM fields | 400 validation response and field errors for required CSM data |
| Requires text for Other age and gender choices | `age_group = Other` / `gender = Other` require descriptions |
| Rejects comments over 1000 characters | Comment length limit |
| Stores an HTML-looking comment as plain text | Comment content is stored as text without executing as HTML in API data |
| Has no CSM email column and ignores an email key in POST bodies | Schema has no email column; extra email input is stripped |
| Sets server time in for public and staff entries and rejects client `time_in` | Server controls `time_in`; client-supplied `time_in` rejected |
| Parameterized role matrix (various endpoints) | Anonymous / `front_desk` / `administrator` status behavior across dashboard, forecast, CSM summary/comments, exports, visitors, admin, import |
| Protects multipart import | Import endpoint role protection |
| Allows checkout start and completion for anonymous, front_desk, and administrator | Checkout endpoints are public/token-based regardless of session |
| Requires a valid checkout token but allows token holders without login | Token authenticity and cookie-free access |

### Visitor checkout (`describe('visitor checkout')`)

| Test / case | What it checks |
| --- | --- |
| Returns the same generic 404 for wrong and ambiguous details | Enumeration resistance for lookup misses/multiple matches |
| Rejects expired tokens and never sets time out without a completed survey | Token expiry and transaction guard |
| Validates the survey before closing, then closes once with a date-only response | Invalid CSM returns 400 and keeps visit open; valid completion closes exactly once, sets visitor/time-out flags, adds exactly one CSM row with no link column |
| Requires a reason for staff close and audits the closure | `close` reason requirement, response flags, audit row; voided visit rejection |
| Restricts time corrections to administrators and audits them | Front desk 403 for time corrections; admin correction audited |
| Limits checkout start to ten requests per fifteen minutes per IP | 429 after 10 attempts |

### Legacy CSV imports (`describe('legacy CSV imports')`)

| Test / case | What it checks |
| --- | --- |
| Dry-runs tolerant visitor exports, normalizes values, and confirms with duplicates protected | Google-style visitor export dry run without writes, aliases, date/phone normalization, confirm, duplicate handling |
| Matches visitor choices case-insensitively and normalizes +639 numbers | Purpose/gender case normalization and phone normalization |
| Merges survey office columns, drops email, and rejects ambiguous offices | External/internal office merge; email ignored; ambiguous office rejection |
| Supports manual column mapping for renamed visitor headers | Mapping UI/API path for nonstandard headers |
| Matches the 25-row synthetic exports without writing during dry run | Fixture row count and no writes on dry run |
| Parameterized fixture cases (included in total) | Additional fixture rows/invalid cases |

### Audit and data integrity (`describe('audit and data integrity')`)

| Test / case | What it checks |
| --- | --- |
| Supports audit action, user, date, and pagination filters | Audit query filters and pagination |
| Writes sanitized audit rows for create, edit, void, import, and export | All five action types; no sensitive fields in details |
| Matches dashboard summary to an independent SQL query including month end | Dashboard monthly counts incl. last day boundary |
| Skips import duplicates and rejects a deactivated user cookie | Import duplicate skipping and immediate account deactivation on next request |

### Export privacy (`describe('export privacy')`)

| Test / case | What it checks |
| --- | --- |
| Excludes CSM comment text from CSV and PDF exports | No free-text comments in exports |
| Has a positive control and no personal data | Positive control ensures privacy scan is meaningful; no names, phones, or `@` in CSV/PDF |
| Includes one row for every date in the period | Zero-filled daily rows across date range |
| Matches CSM export counts to independent SQL counts | Aggregate CSM consistency |
| Matches CSM dashboard counts to the same date range | CSM summary consistency |
| Prints the no-responses message for a period without CSM records | Empty CSM range behavior |

## Verification scripts

| Script | Checks | Date(s) run |
| --- | --- | --- |
| `tests/verification/verify-forecast.js` | Hand-computed weekly forecast predictions `[25, 28.75, 30.9375, 31.171875]`; model/naive MAE and MAPE; zero-actual MAPE handling | 2026-12-29 PASS; also 2026-11-25 historical PASS |
| `tests/verification/verify-dashboard.js` | Logs in as seeded admin; compares monthly summary API to independent SQL for the current and previous two months | 2026-12-29 PASS; 2026-11-25 historical PASS |
| `tests/verification/verify-export.js` | Admin/front-desk/anonymous statuses; CSV/PDF PII and comment checks; PDF extraction positive control; export audit row count/details | 2026-12-29 PASS; 2026-11-25 historical PASS |

## Other evidence recorded

| Check | Date | Evidence |
| --- | --- | --- |
| Repository reorganization smoke checks: build, tests, verification, schema.sql import into temporary DB, backup to temporary dump | 2026-12-29 | [`test_results.md`](test_results.md) |
| Headless Chrome runtime checks at 360px for `/`, `/checkout/survey`, `/visitors`; no horizontal overflow; staff table present | 2026-11-25 only | Historical `se/docs/TEST_RESULTS.md`; not rerun in this documentation pass |
| `npm audit --omit=dev` (production dependencies) pass; full `npm audit` 6 high dev-toolchain findings via `picomatch` | 2026-11-25 only | Historical `se/docs/TEST_RESULTS.md` |
| Fresh `npm install` output reported 0 vulnerabilities | 2026-12-29 | [`test_results.md`](test_results.md); full `npm audit` was not re-run separately in this pass |
