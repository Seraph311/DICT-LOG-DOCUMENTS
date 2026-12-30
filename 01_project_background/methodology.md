# Methodology

## What is documented in the repository

This document records only the development and verification activities observable
in the source repository. It does not assign a formal methodology label.

## Development process evidenced by git history

The source repository contains 57 commits on `main` at the documentation baseline
(`a5f47b0`, 2026-12-29). The commits before the documentation/reorganization work
were incremental feature commits:

| Period (from git history) | Work evidenced |
| --- | --- |
| 2026-11-11 | Project scaffold; database migrations, runner, and seed; JWT cookie authentication and roles; Zod-validated visitor log API with audit; login/role UI |
| 2026-11-17 | Dashboard summary API and page; public CSM survey; CSM summary dashboard and seed |
| 2026-11-18 | Public visitor log API/landing page; forecast API and dashboard tab; summary exports; administrator controls; legacy CSV import; hardening tests; audit filters |
| 2026-11-23 | Sectioned visitor reports; CSM date-scoped summaries; CSM labels/Other options/comments; removal of CSM email across migration, UI, API, seed, and import; validation fixes |
| 2026-11-25 – 2026-11-26 | Removal of reviewer role; visitor time tracking fields and Time In; CSM-required checkout; staff checkout controls; legacy import page and tolerant one-time import |
| 2026-12-29 | Repository reorganization and documentation-only changes (no feature logic changes) |

This pattern is consistent with incremental, feature-by-feature development with
tests added alongside features.

## Verification approach evidenced by the repository

| Activity | Artifact |
| --- | --- |
| API/integration tests | `se/tests/app.test.js`, run through `se/tests/run-tests.js` in an isolated temporary PostgreSQL database |
| Forecast hand-check | `se/tests/verification/verify-forecast.js` |
| Dashboard comparison against independent SQL | `se/tests/verification/verify-dashboard.js` |
| Export privacy/access verification | `se/tests/verification/verify-export.js` |
| Synthetic CSV fixtures | `se/tests/fixtures/sample-data/` |
| Historical verification record | `se/docs/TEST_RESULTS.md` dated 2026-11-25 |
| Current verification record | [`../07_testing/test_results.md`](../07_testing/test_results.md) dated 2026-12-29 |

## Documentation method

This documentation repository was generated from the actual source files, database
migrations/schema snapshot, tests, package manifests, and git history. Facts that
could not be verified from those sources were left as explicit TODOs rather than
filled with assumptions.
