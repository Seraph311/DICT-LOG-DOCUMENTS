# Implementation Status and Code Map

Baseline: source repository commit `a5f47b0` (branch `main`), 2026-12-29. No
feature logic was changed during the documentation pass; the earlier 2026-12-29
commits reorganized folders, updated docs/env examples, and added comments outside
runtime behavior.

## Repository layout (source)

```text
se/
  frontend/                 React + Vite SPA
    src/
      api.js                fetch wrapper with credentials and ApiError
      App.jsx               public/protected routes
      auth/AuthContext.jsx  session bootstrap, login, logout
      components/           Layout, TopBar, ProtectedRoute, VisitorForm, VisitorTable
      lib/                  client validation, CSM constants, role labels
      pages/                PublicVisitorPage, SurveyPage, LoginPage,
                            VisitorLogPage, DashboardPage, AdminPage,
                            ForbiddenPage, NotFoundPage
      styles.css            plain CSS incl. responsive rules
    index.html, vite.config.js, package.json
  backend/
    src/
      app.js, server.js, config.js
      db/pool.js
      middleware/auth.js
      routes/               auth, visitors, checkout, csm, dashboard,
                            forecast, export, import, admin, lookups
      validation/           visitors, csm, dashboard, forecast (Zod)
      import/               csv parser, legacy column mapping/normalization
      lib/                  audit, HttpError/asyncHandler, parseOrThrow
      forecast.js           forecast model and metrics
    scripts/migrate.js      migration runner with SHA-256 checksums
    package.json, vitest.config.js
  database/
    migrations/             001–012 SQL files
    schema.sql              pg_dump --schema-only snapshot
    seeds/seed.js           guarded synthetic seed
    README.md
  tests/
    app.test.js             Vitest/Supertest integration suite
    run-tests.js            temporary database harness
    verification/           verify-forecast, verify-dashboard, verify-export
    fixtures/sample-data/   synthetic CSV fixtures
    README.md
  scripts/
    setup.sh, seed.sh, backup.js
  docs/
    README.md, TEST_RESULTS.md (historical 2026-11-25 record)
  package.json, README.md, AGENTS.md, .env.example, .gitignore
```

## Feature status

| Area | Status | Implementation details |
| --- | --- | --- |
| Public Time In | Implemented | `/` Time In form; `POST /api/visitors/public`; server-forced date/time; audit row; honeypot server check; 60/15 min rate limit |
| Public Time Out | Implemented | Name + contact lookup for today's unique open visit; 15-min checkout JWT; CSM required; CSM + closure in one transaction; generic 404 lookup errors |
| Standalone CSM | Implemented | `/survey`; all validation; confidentiality notice in English/Filipino; contact points; optional comment; no email; 20/15 min rate limit |
| Authentication | Implemented | Login/logout/me; bcrypt; httpOnly JWT cookie; DB reload each request; 10/15 min login limit |
| Roles | Implemented | `front_desk`, `administrator`; API middleware and frontend route guards; self-deactivation/demotion blocked |
| Staff visitor log | Implemented | Create, search/filter/paginate, edit, void, close without survey with reason; admin-only date/time corrections; full change auditing |
| Dashboard | Implemented | Monthly summary (total, male, female, today), range analytics by purpose/day/month/gender, CSM summary and comments, weekly forecast tab |
| Forecast API | Implemented | Weekly/monthly moving average + weekday seasonality with holdout metrics; UI weekly only |
| Exports | Implemented | CSV and PDF aggregate summary; no PII or comments; formula neutralization; admin-only; audit `export` |
| User management | Partially implemented in UI | List/create/change role/toggle active in UI; password reset API exists without UI |
| Lookup management | Partially implemented | UI/API for purposes, offices, regions; `age_groups` not manageable through admin UI/API (public lookups read it) |
| Audit viewer | Partially implemented in UI | API supports action, user, from, to, pagination; UI shows action filter and first 50 rows with no pager |
| CSV import | Implemented | Visitor and CSM dry run/confirm, mapping, duplicates, rejects CSV, batch + audit; CSM comments not mapped; visitor re-import confirmation |
| Migrations/seed/backup | Implemented | 12 migrations with checksum runner; guarded synthetic seed; pg_dump custom backup helper |
| Automated tests | Implemented (API/integration) | Vitest + Supertest in isolated DB; verification scripts; no frontend component/E2E suite in repo |
| Production operations | Not implemented | No Docker, CI, process manager, reverse proxy/TLS config, monitoring |
| Self-service password change | Not implemented | No endpoint/UI for a logged-in user to change own password |
| CSM edit/delete | Not implemented | No API/UI for modifying/deleting CSM responses |
| Public visitor read/update/delete | Not implemented (by design) | Public is write-only with checkout token for Time Out |
| Time Out changes requested in feedback | Not implemented | Source at HEAD still requires name/contact + full CSM to time out; no change recorded after 2026-11-26 feature code |

## Frontend behavior details

- **Public landing page:** action toggle (Time In / Time Out). After a successful
  Time In, a success alert and a button linking to `/survey` appear. Time In form
  fields come from `VisitorForm` where purposes are loaded from `/api/lookups` with
  a static fallback; the date field is read-only for public users; hint says Enter
  saves.
- **Survey:** loads lookup values from `/api/lookups` with static fallback; filters
  office options by selected service type; clears dependent Other/office fields when
  selection changes; shows character count for comments; handles both standalone
  and checkout-token submission; success screen shows recorded time out when
  applicable.
- **Staff visitor log:** table shows date, name, gender, purpose (+other), contact
  number, time in/out, computed duration, status (`Voided`, `Legacy` if no `time_in`,
  `Left`, `Inside`), and actions. Filters include search by name, date range,
  purpose dropdown (currently from static `PURPOSES` list), show voided, still inside,
  reset; 25 rows per page. Edit opens a modal; Escape or backdrop click closes it.
- **Dashboard:** tab layout; month selector updates the summary month and chart
  range start/end; visitor tab shows four summary cards and up to three charts;
  CSM tab shows six horizontal bar charts and paginated comments; forecast tab
  shows weekly line chart + model/naive MAE/MAPE table or a "not enough history"
  state; export buttons link directly to API URLs (cookie-authenticated).
- **Admin:** panels for Users, Lookups, Import, Audit. Import panel supports
  type selection (visitors/CSM), file pick, dry run, mapping selects for missing
  fields, preview, rejected-row CSV download, confirmation with prior-visitor-import
  checkbox, and batch success alert. Audit panel lists first 50 rows and action
  filter only. Users panel does not expose password reset. Lookups panel supports
  purposes/offices/regions add and activate/deactivate only.

## Backend behavior details

- Validation helpers:
  - Visitor phone regex shared by client/server; `todayISO()` uses Asia/Manila on
    server; future dates rejected by Zod.
  - `csmSchema` validates Other fields, office-service match, honeypot, and future
    response date; shared by standalone CSM and checkout completion.
  - Dashboard/analytics query schemas validate real ISO dates, month format, and
    range order.
- Audit writes use the caller's transaction client:
  - Public Time In: `create` on `visitor_log` with `{source:'public'}`.
  - Staff create: `create` with after-snapshot (no contact number).
  - Edit: `edit` with changed field diffs; contact number marked `'changed'`;
    time changes stored as ISO before/after.
  - Void: `void` with optional reason.
  - Staff close: `edit` with `{field:'time_out', by:'staff', reason}`.
  - Checkout complete: `edit` with `{field:'time_out', by:'visitor'}`.
  - Public CSM: `create` on `csm_response` with date/service type/office.
  - Exports: `export` on `summary` with format/from/to.
  - Imports: `import` on `visitor_logs` or `csm_responses` with counts/filename.
  - Admin user/lookup changes: `create`/`edit` on user/purpose/office/region.
- Import normalization:
  - Accepted date formats: `YYYY-MM-DD`, `M/D/YYYY`, `Mon D, YYYY` (and full month
    names).
  - Gender case-insensitive; phone `9XXXXXXXXX` normalized to `09XXXXXXXXX`;
    unknown visitor purpose values become `Others` with the raw purpose as
    description and counted as `mapped`.
  - CSM imports can merge separate external/internal office columns when neither
    generic office column is mapped; exactly one must be filled.
  - Header aliases include Google Forms/Sheets export headings such as `Timestamp`,
    `Email Address`, `Purpose of Visit`, `Contact Number`, `Type of availed
    service`, `Office visited/concerned (external)`, etc. Email columns are ignored.
- Export content:
  - Visitor totals (total, male, female, others); purpose/gender breakdowns with
    percentages; every date in range with weekday and count (zero-filled); CSM
    response total; CSM breakdowns by service type, office, age group, region, sex.
    No names, contact numbers, comments, or emails.
  - CSV includes UTF-8 BOM and CRLF line endings; PDF via PDFKit.
  - Formula-prefix neutralization applies to any cell/report text starting with
    `=`, `+`, `-`, `@` by prefixing `'`.

## Code-level issues found during documentation (not fixed)

These are detailed with recommendations in
[`../12_issues_and_improvements/issues_and_recommendations.md`](../12_issues_and_improvements/issues_and_recommendations.md).

1. **Public visitor honeypot is not wired in the UI.** In
   `frontend/src/components/VisitorForm.jsx`, the `website` input has no `value` or
   `onChange`, and the submit payload hardcodes `website: ''` for public mode.
   A bot filling that field would not send the value to the API; the server-side
   `website` validation still protects against direct API requests with a non-empty
   `website`, and the CSM survey's honeypot is controlled.
2. **UTC vs Asia/Manila date defaults in the client.** `frontend/src/lib/csm.js`
   `todayISO()` and `DashboardPage.currentMonth()` use `toISOString()` (UTC),
   while server validation uses Asia/Manila. Near midnight in Manila the default
   CSM date/month can be off by one day; the client CSM validator also has no
   future-date check, though the server rejects future CSM dates.
3. **Seed date construction is timezone-sensitive.** `seed.js` builds dates from an
   Asia/Manila date string and then calls local `setHours(0,0,0,0)` / local date
   methods, so seed dates can shift depending on the host timezone.
4. **Visitor table purpose filter uses a static list.** `VisitorTable` imports
   `PURPOSES` from the client validation file rather than loading active purposes
   from `/api/lookups`; new purposes added through admin will not appear in the
   filter dropdown (the entry form does load live purposes).
5. **Admin UI coverage gaps.** Password reset endpoint has no UI; Audit UI only
   filters by action and does not paginate (first 50 rows); CSM comments ignore the
   selected chart date range and show all dates paginated; lookups do not include
   `age_groups`.
6. **Forbidden page copy is role-page specific.** `ForbiddenPage` always says the
   role does not include visitor log access, even when reached from an admin-only
   route.
7. **Forecast input omits zero-visit periods.** The forecast query groups only
   existing visitor rows; weeks/months with no records are absent rather than zero.
   Minimum-history and moving-average calculations can therefore be affected by
   gaps.
8. **Password reset does not invalidate active sessions.** `requireAuth` checks user
   existence, active flag, and role, but not password version/hash; an already
   issued JWT remains valid until its 8-hour expiry unless the account is
   deactivated. No session revocation list exists.
9. **Rate limits use the default in-memory store.** Limits are per process and
   reset on restart; no shared store is configured for multiple API instances.
10. **No explicit consent checkbox in the UI.** The deployment consent process was
    manual (team asked each visitor). The public forms do not display a consent
    control or privacy notice for visitor details beyond the CSM confidentiality
    notice; this may need review before any future deployment.
11. **CSM comments are not importable.** The legacy CSM import fields exclude
    `comment`, so historical Google Form comments cannot be imported via the
    provided CSV endpoint.
12. **Historical test documentation drift.** `se/docs/TEST_RESULTS.md` records 41
    tests and six high-severity dev-toolchain audit findings from 2026-11-25, while
    the 2026-12-29 run has 51 tests and a fresh `npm install` reported 0
    vulnerabilities. The historical file is intentionally preserved with a banner;
    see [`../07_testing/test_results.md`](../07_testing/test_results.md).
