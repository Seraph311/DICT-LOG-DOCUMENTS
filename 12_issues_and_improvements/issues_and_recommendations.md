# Issues, Recommendations, and Conclusion

## Issue log

Severity is an assessment for planning, not a formal risk rating. Code issues below
were observed during documentation and were **not silently fixed**; the source
baseline is `a5f47b0` (2026-12-29). "Open" means no fix exists at HEAD.

| ID | Area | Issue / evidence | Effect | Recommendation | Status |
| --- | --- | --- | --- | --- | --- |
| ISS-01 | Requirements / stakeholder | Stakeholder said Time Out is not needed and is unnecessarily complex; source at HEAD still requires name + contact number + CSM for public Time Out | Requested simplification not delivered; behavior may not match stakeholder expectation | Obtain explicit decision; if removing/simplifying Time Out, update requirement, UI, API, schema migration, and tests (including checkout/data-integrity tests) as one deliberate change | Open; decision TODO |
| ISS-02 | Security / UI | Visitor honeypot input in `VisitorForm.jsx` is uncontrolled and payload hardcodes `website: ''` | UI honeypot does not capture bot-filled value; server-side honeypot still validates direct API requests, CSM honeypot is controlled | Bind the input to state or read it from the form and send its value; add a UI/E2E test | Open |
| ISS-03 | Validation / timezone | Client `todayISO()` in `frontend/src/lib/csm.js` and `DashboardPage.currentMonth()` use UTC `toISOString()`, while server uses Asia/Manila | Default CSM date/summary month can be off around Manila midnight (00:00–08:00 local); client CSM validator lacks future-date check (server rejects) | Centralize Asia/Manila date helpers on the client; mirror server date checks | Open |
| ISS-04 | Seed / timezone | `seed.js` calls local `setHours(0,0,0,0)` and local date methods after building an Asia/Manila date string | Seed dates/forecast data can shift on non-Manila host timezones | Build dates using explicit UTC/Asia-Manila arithmetic; add a seed determinism check | Open |
| ISS-05 | UI consistency | `VisitorTable` purpose filter uses static `PURPOSES` from `frontend/src/lib/validation.js` instead of `/api/lookups` | Newly added active purposes do not appear in filter dropdown; filter by new purpose impossible from UI | Load active purposes from `/api/lookups` like the entry form | Open |
| ISS-06 | Admin UI coverage | Password reset exists only as API; audit UI only action filter and fixed first 50 rows; comments list is not scoped by chart date range; age groups not manageable | Administrators cannot perform some supported operations from the UI | Add reset-password control, audit pager/user/date filters, clarify or filter comments range, decide whether age-group management is needed | Open |
| ISS-07 | UI copy | `ForbiddenPage` says role does not include visitor log access even for admin-only routes | Misleading authorization message | Use generic role-forbidden copy or route-specific message | Open |
| ISS-08 | Forecast correctness | Forecast SQL returns only dates with rows; zero-visit days/periods are omitted from period building and seasonality | Gaps distort minimum-history checks, moving averages, and weekday seasonality; forecasts may be biased when there are no-visit days | Generate complete date/week/month series with zero counts before forecasting; add tests for gaps | Open |
| ISS-09 | Session security | Password reset updates hash but existing JWT cookie remains valid until 8-hour expiry; `requireAuth` does not check a password/token version | A compromised session survives password reset unless the account is deactivated | Add token version / password-changed-at claim or server-side session invalidation; consider shorter session lifetime | Open |
| ISS-10 | Security / scaling | Rate limits use express-rate-limit's default in-memory store | Limits are per process, reset on restart, and do not coordinate across multiple API instances | Configure a shared store for production; document single-instance assumption otherwise | Open |
| ISS-11 | Deployment prerequisites | No production server/TLS/Docker/CI configuration; manual backup only, no restore automation; no monitoring | Not production-ready as shipped | Add deployment/runbook automation, backup schedule/restore test, monitoring/logging | Open / future work |
| ISS-12 | Privacy notice | No consent checkbox or visitor-log privacy notice in public visitor UI; deployment consent was manual | Future direct public use may need an on-screen notice/consent step | Confirm institutional/DICT requirement; add notice and optional consent capture if required; document retention | Open; requirement TODO |
| ISS-13 | Import coverage | CSM import field list excludes `comment` | Legacy CSM comments cannot be imported through the provided tool | Add optional comment column mapping/aliases if historical comments are needed; validate privacy handling | Open |
| ISS-14 | Test coverage | No automated frontend component/E2E/accessibility tests in repo; browser checks historical only; password reset/user/lookup UI untested | UI regressions and accessibility issues can go undetected | Add component/E2E tests for public, checkout, staff, admin flows and basic accessibility checks | Open |
| ISS-15 | Documentation drift | Historical `docs/TEST_RESULTS.md` records 41 tests and 6 high dev audit findings (2026-11-25); current record has 51 tests and fresh install reported 0 vulnerabilities | Readers may cite stale numbers | Keep dated records separate (done here); rerun `npm audit` before final submission and update current record with command/date | Partially addressed by dated docs; audit rerun TODO |
| ISS-16 | API validation edge | Audit `from`/`to` and several patch routes rely on regex/route checks without full semantic date validation; invalid calendar dates can reach PostgreSQL casts | Malformed query may produce server error rather than 400 | Use shared real-date validation for audit filters; add API tests for invalid dates | Open |
| ISS-17 | Deployment evidence | Exact deployment visitor count, deployment URL/build, consent evidence, approval artifacts, screenshots, stakeholder metadata are absent | Manuscript/deployment chapter incomplete | Collect from team/deployment database using queries in this documentation; never invent | Open; TODOs in `TODO.md` |

## What works / strengths evidenced by code and tests

- Clear public/staff/admin separation with API-enforced roles.
- Server-side validation and database constraints for core fields; phone regex and
  CSM office/service consistency.
- Transactional checkout combining CSM insertion and visitor closure; generic
  lookup errors reduce enumeration.
- CSM separated from visitor logs; email removed; aggregate-only exports verified
  for privacy; formula-injection neutralization.
- Audit trail tied to the same transaction for writes; sensitive keys redacted on
  read.
- Isolated test harness with real migrations on a temporary database; 51 passing
  tests and three verification scripts on 2026-12-29.
- Migration checksum runner, guarded synthetic seed, backup helper, and clear
  README documentation.

## Recommendations (prioritized)

### Immediate / before final manuscript or demonstration

1. Resolve stakeholder Time Out feedback with an explicit documented decision
   (ISS-01); do not claim a change that is not implemented.
2. Obtain the exact deployment visitor count from the deployment database using
   the aggregate query in
   [`../10_deployment/deployment_record.md`](../10_deployment/deployment_record.md#exact-deployment-visitor-count),
   plus deployment metadata/evidence and stakeholder feedback metadata.
3. Complete team/adviser/license/references placeholders in [`../TODO.md`](../TODO.md).
4. Rerun `npm audit` and record the current output with date in
   [`../07_testing/test_results.md`](../07_testing/test_results.md).

### Short-term code improvements (if the team continues development)

5. Fix the public visitor honeypot binding and add UI tests (ISS-02).
6. Unify client date handling on Asia/Manila and add the client future-date check
   (ISS-03); stabilize seed date construction (ISS-04).
7. Load purpose filter options from `/api/lookups` (ISS-05).
8. Generate zero-filled calendar periods before forecasting and add gap tests
   (ISS-08).
9. Invalidate sessions on password reset or document the limitation; add shared
   rate-limit store if multi-instance (ISS-09, ISS-10).
10. Add admin UI controls for password reset/audit pagination or explicitly
    document API-only features; fix Forbidden page copy (ISS-06, ISS-07).

### Before any production or direct-public deployment

11. Define consent/privacy notice, retention/disposal, access, backup/restore, and
    monitoring procedures (ISS-11, ISS-12).
12. Add deployment automation/TLS/reverse-proxy configuration and security review.
13. Add frontend/E2E/accessibility test coverage and a formal UAT with actual users.

## Conclusion

The source repository delivers a coherent academic prototype that covers the
existing Google Sheets logsheet and CSM fields, adds server/client validation,
role-based access, an audit trail, checkout with CSM, dashboards, a forecast,
aggregate exports, and legacy CSV import. It was verified on 2026-12-29 with 51
passing automated API tests, passing verification scripts for forecast, dashboard
SQL agreement, and export privacy, and a successful front-end build.

The prototype was not a production replacement. Its deployment was a consented
side-by-side trial (November 26 – December 13, 2026) in which a DICT employee
performed data entry while the official Google Sheets logsheet remained the record
of truth. The exact deployment visitor count, consent records, deployment
environment details, visitor feedback (none collected), and stakeholder feedback
metadata remain to be supplied by the team. Known code-level gaps—especially the
unresolved Time Out feedback, visitor honeypot binding, client/server timezone
inconsistencies, and forecast handling of zero-visit periods—are documented here
for the team to address transparently.
