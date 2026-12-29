# Test Results

Two dated records are kept separate. The current record was produced during the
2026-12-29 repository documentation/reorganization pass. The earlier record is the
historical `se/docs/TEST_RESULTS.md` from 2026-11-25 and is preserved for
traceability; its counts and dependency-audit findings have not been overwritten.

## Current verification — 2026-12-29

Environment: Linux, Node.js `v24.21.0`, npm `11.19.0`, PostgreSQL `16.15`, source
baseline `a5f47b0` (branch `main`, 57 commits).

### Automated and verification checks

| Check | Command | Result | Evidence |
| --- | --- | --- | --- |
| Dependencies installed | `npm install` | Completed; reported 0 vulnerabilities in install output | Resolved `vitest@5.1.2` due caret range; `npm ls --depth=0` completed |
| Front-end production build | `npm run build` | **PASS** | Vite 8.3.8 built 414 modules; `dist/index.html` 0.42 kB, CSS 15.31 kB, JS 701.91 kB (gzip 205.75 kB); one chunk-size warning (>500 kB) only |
| Isolated automated test suite | `npm test` | **PASS — 51/51 tests** | Test Files 1 passed (1); Start 19:03:33; Duration 2.16s; temp DB migrated (12 migrations), seeded (300 visitors, 150 CSM), then dropped |
| Forecast hand check | `npm run verify:forecast` | **PASS** | "Forecast hand-computed example: PASS"; "Zero-actual MAPE handling: PASS" |
| Dashboard SQL comparison | `npm run verify:dashboard` | **PASS** | Current dev seed: `2026-12: PASS {total:0, male:0, female:0, today:0}`; `2026-11: PASS {total:33, male:18, female:14, today:0}`; `2026-10: PASS {total:42, male:26, female:15, today:0}`; "Dashboard verification passed for 3 months." |
| Export privacy/access | `npm run verify:export` | **PASS** | Admin CSV/PDF 200; front desk 403; anonymous 401; PDF extraction positive control PASS; CSV/PDF personal-data checks PASS; export audit rows and privacy PASS |
| Full dependency audit | `npm audit` | **PASS — 0 vulnerabilities** | Full dependency tree audited from `/se` using the existing package lockfile |
| Schema snapshot smoke test | `psql` apply of `database/schema.sql` to a temporary DB | **PASS** | Clean application; schema matches migrations 001–012 |
| Backup helper | `npm run backup -- <temp path>` | **PASS** | Wrote a custom-format `pg_dump`; no production database used |
| Repository state after reorg | `git status` | Clean | Working tree clean after commits `261add8`, `5437f55`, `a5f47b0` |

The dashboard counts above come from the **synthetic development seed** in the
local development database, not from the side-by-side deployment. The December 2026
value is 0 because the seeded random dates in that run had no December rows before
the check; this is a development-seed artifact, not a statement about deployment
activity.

### Automated suite detail

- Runner: `se/tests/run-tests.js` created an isolated `dict_logsheet_test_*`
  database, applied all 12 migrations, seeded synthetic data, ran
  `vitest run --config backend/vitest.config.js`, and dropped the temporary
  database.
- Test file: `se/tests/app.test.js`.
- Result line: `Test Files 1 passed (1)`, `Tests 51 passed (51)`.
- Coverage summary and test names are in [`test_cases.md`](test_cases.md).

### Notes on dependency audit

The full `npm audit` was run from `/se` on 2026-12-29 and reported **0
vulnerabilities** across the dependency tree. This current result supersedes the
2026-11-25 historical audit result (six high-severity development-toolchain
findings); that earlier record is retained below for traceability.

## Historical record — 2026-11-25

Source: `se/docs/TEST_RESULTS.md` (kept in the source repository with a banner).
At that date the suite had **41 tests** and the seeded dataset differed from the
current one.

| Check | Result | Historical evidence |
| --- | --- | --- |
| `npm test` | PASS | Isolated PostgreSQL DB; 41 Vitest/Supertest tests passed |
| Validation cases | PASS | Bad phone, invalid purpose, office/service mismatch, future date, honeypot returned 400 |
| Role matrix | PASS | Anonymous/front_desk/administrator statuses verified |
| Audit privacy | PASS | Create, edit, void, import, export rows written; no contact numbers or passwords in details |
| Dashboard independent SQL check | PASS | Month-end included; October 2026 comparison passed |
| Import duplicate protection | PASS | Existing and same-file duplicates skipped/reported |
| Deactivated cookie rejection | PASS | Old cookie returned 401 |
| Export privacy | PASS | CSV positive control; names, phone numbers, formula prefixes absent or neutralized |
| `verify-forecast.js` | PASS | Hand-computed model and zero-actual MAPE |
| `verify-dashboard.js` | PASS | November: 40/13/25; October: 46/24/22; September: 40/15/24 |
| `verify-export.js` | PASS | Admin 200, front desk 403, anonymous 401, PDF extraction/privacy passed |
| Public checkout flow | PASS | Cookie-free Time In 201, token start 200, completion 201, repeat 409 |
| Checkout failure handling | PASS | Wrong name/phone/closed visit same generic 404; invalid survey 400 leaves visit open |
| Checkout data integrity | PASS | `time_out_by = visitor`, `survey_completed = true`; exactly one CSM row; no visit-reference column |
| Checkout token handling | PASS | Missing/bad/expired tokens 401; token holds only visit ID and purpose claims (plus JWT timing claims) |
| Staff close and time correction | PASS | Staff close reason required and audited; front desk cannot correct times; admin corrections audited |
| Checkout rate limit | PASS | 10 attempts/15 min; next returns 429 |
| `npm audit --omit=dev` | PASS | 0 production vulnerabilities |
| Full `npm audit` | FAIL / known limitation | 6 high-severity development-toolchain findings through `picomatch`; automatic fix requires breaking Vite downgrade |
| Headless Chrome runtime checks | PASS | `/`, `/checkout/survey`, `/visitors` loaded at 360px |
| 360px responsive checks | PASS | `scrollWidth` 360px on all three checked pages; staff visitor table present |
| Client build | PASS | `npm run build`; Vite chunk-size warning only |

### Historical forecast metrics (2026-11-25 seeded data)

| Granularity | Model MAE | Model MAPE | Naive MAE | Naive MAPE |
| --- | ---: | ---: | ---: | ---: |
| Week | 2.8936 | 21.4486% | 2.7500 | 24.8529% |
| Month | 10.8333 | 33.7302% | 14.0000 | 42.8571% |

These metrics were computed from the seeded development data on 2026-11-25 with the
holdout model. They are not deployment accuracy measurements and should not be
presented as evaluation results from real visitors.

### Historical dashboard accuracy note

The historical record states that the dashboard summary API matched independent
SQL for three months including each month's final day, and that an automated
boundary test inserted a visitor on 2026-10-31 and confirmed inclusion.

## Failures / limitations observed

- No automated test failures occurred in the 2026-12-29 run.
- The only build diagnostic was the non-fatal Vite chunk-size warning for the
  front-end bundle.
- Known coverage gaps and code issues are listed in
  [`test_plan.md`](test_plan.md) and
  [`../12_issues_and_improvements/issues_and_recommendations.md`](../12_issues_and_improvements/issues_and_recommendations.md).
- Browser/UI behavior was not re-verified with a browser in the 2026-12-29 pass;
  the headless Chrome checks are historical only.
