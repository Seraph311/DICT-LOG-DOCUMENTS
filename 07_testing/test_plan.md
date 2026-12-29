# Test Plan

## Basis

The source repository contains an automated Vitest/Supertest API suite and three
manual verification scripts, plus a historical test record in
`se/docs/TEST_RESULTS.md` (dated 2026-11-25). There is no separate formal test-plan
document in the source repository; this plan describes the checks that exist and
how to reproduce them.

## Test objectives

1. Verify API validation, role enforcement, visitor/CSM workflows, checkout
   integrity, legacy import behavior, audit logging, dashboard counts, and export
   privacy.
2. Verify the forecast algorithm against a hand-computed example and MAPE edge
   case.
3. Compare dashboard summary output against independent SQL.
4. Verify aggregate exports contain no personal data/comments and enforce roles and
   audit.
5. Verify the front-end builds for production; historical checks also covered
   responsive rendering in headless Chrome.

## Test environment

- Node.js `v24.21.0`, npm `11.19.0`, PostgreSQL `16.15` (documentation environment,
  2026-12-29).
- Tests use the repository's `.env` database settings to connect to PostgreSQL for
  administrative setup, but the test harness creates a fresh temporary database
  with a unique `dict_logsheet_test_<16 hex>` name, applies migrations 001–012, runs
  the synthetic seed, executes Vitest, and drops the database in a `finally` block.
- `NODE_ENV=test`, `DATABASE_URL=''`, and `DATABASE_NAME=<temp>` are forced for the
  child processes; `DATABASE_SOCKET` or default `/run/postgresql` and `DATABASE_USER`
  or the OS user are used for the admin connection.
- Verification scripts (`verify:dashboard`, `verify:export`) require a running API
  and the configured development database with the synthetic seed. `verify:forecast`
  needs no database or server.

## Test levels and tools

| Level / check | Tool | Location |
| --- | --- | --- |
| API/integration | Vitest 5.1.2 + Supertest 7.3.2 | `se/tests/app.test.js` via `npm test` |
| Forecast unit/hand check | Node assertions | `se/tests/verification/verify-forecast.js` via `npm run verify:forecast` |
| Dashboard vs independent SQL | Node script + `pg` + HTTP | `se/tests/verification/verify-dashboard.js` via `npm run verify:dashboard` |
| Export privacy/access | Node script + `pdf-parse` + HTTP + SQL | `se/tests/verification/verify-export.js` via `npm run verify:export` |
| Production build | Vite 8.3.8 | `npm run build` |
| Database smoke/manual | `psql`, `pg_dump` | Reorg verification on 2026-12-29 (recorded in results) |
| Browser/responsive | Headless Chrome manual checks | Only in the 2026-11-25 historical record; no automated script in repo |

## Test data

- Automated tests create their own synthetic records (unique names, phones) inside
  the isolated database and use the seeded synthetic lookups/users.
- CSV fixtures under `se/tests/fixtures/sample-data/` are fabricated:
  `visitors.csv`, `csm.csv`, `google-sheet-export-sample.csv`,
  `google-form-export-sample.csv` (25 data rows each for the Google-style samples),
  and `renamed-visitor-export-sample.csv`.
- No production data or real personal data is used.

## Entry/exit criteria (as practiced)

- **Entry:** dependencies installed; PostgreSQL available with rights to create and
  drop a temporary database; `.env` (or environment variables) provides database
  connection and a ≥32-character `JWT_SECRET` for server runs; for dashboard/export
  verification, API running against a seeded development database and synthetic
  demo credentials.
- **Exit:** `npm test` exits 0 with all tests passing; verification scripts print
  PASS; build exits 0. Known non-failing warnings (e.g., Vite chunk-size warning)
  are reported rather than suppressed.

## What is not covered

- No automated frontend component, accessibility, or end-to-end browser tests.
- No load/performance testing, penetration testing, or formal security audit in the
  repository.
- No automated test of the password-reset endpoint, user-management UI, lookup UI,
  audit UI, import UI upload flow (API-level import tests exist), or browser
  behavior.
- No test on a production deployment topology; none is configured in the repository.
- No test of deployment-period data; deployment evidence is separate and tracked in
  [`../10_deployment/deployment_record.md`](../10_deployment/deployment_record.md).
