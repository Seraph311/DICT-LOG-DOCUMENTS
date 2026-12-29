# References, Appendices, and Document Control

## References (repository evidence)

No external literature, standards, or web citations are stored in the source
repository. The following local sources were used to produce this documentation:

| Ref | Source | Use |
| --- | --- | --- |
| R1 | `se/README.md` | Project overview, setup, scripts, deployment notes, privacy note, team/license TODOs |
| R2 | `se/AGENTS.md` | Existing-system fields, roles, rules, architecture intent |
| R3 | `se/package.json`, `se/backend/package.json`, `se/frontend/package.json`, `package-lock.json` | Declared and resolved dependency versions, workspace scripts |
| R4 | `se/database/migrations/001`–`012` and `se/database/schema.sql` | Final database schema, constraints, migration history |
| R5 | `se/database/seeds/seed.js` | Synthetic seed data and demo accounts |
| R6 | `se/backend/src/routes/*.js`, `validation/*.js`, `middleware/auth.js`, `lib/audit.js`, `forecast.js`, `import/*.js` | Implemented behavior, API contract, forecast algorithm, security controls |
| R7 | `se/frontend/src/App.jsx`, `pages/*.jsx`, `components/*.jsx`, `lib/*.js` | UI routes, flows, client validation and issues |
| R8 | `se/tests/app.test.js`, `se/tests/run-tests.js`, `se/tests/verification/*`, `se/tests/fixtures/sample-data/` | Test coverage, verification procedures, synthetic fixtures |
| R9 | `se/docs/TEST_RESULTS.md` | Historical record dated 2026-11-25 (41 tests, historical metrics and audit findings) |
| R10 | Source git history on `main` (57 commits at baseline `a5f47b0`) | Feature timeline, deployment-relevant dates, absence of post-2026-11-26 feature changes |
| R11 | Team-provided project facts carried in the documentation brief | Existing system description, deployment dates/process/consent, stakeholder feedback, requirement to document truthfully |

- TODO: Formal references/literature review and citation style required by the
  course (to be supplied by the team). Do not add citations that were not actually
  used/read.

## Appendices

| Appendix | Contents | Location |
| --- | --- | --- |
| A | Entity-relationship diagram | [`../04_database/erd.md`](../04_database/erd.md) |
| B | Full data dictionary | [`../04_database/data_dictionary.md`](../04_database/data_dictionary.md) |
| C | Migration list and seed description | [`../04_database/migrations_and_seed.md`](../04_database/migrations_and_seed.md) |
| D | REST API reference | [`../05_technology/api_reference.md`](../05_technology/api_reference.md) |
| E | Forecast algorithm and response shape | [`../05_technology/forecast_algorithm.md`](../05_technology/forecast_algorithm.md) |
| F | Test coverage and dated results | [`../07_testing/test_cases.md`](../07_testing/test_cases.md), [`../07_testing/test_results.md`](../07_testing/test_results.md) |
| G | Security and privacy details | [`../08_security_and_privacy/`](../08_security_and_privacy/README.md) |
| H | User manuals | [`../09_manuals/`](../09_manuals/README.md) |
| I | Deployment query and result record | [`../10_deployment/deployment_record.md`](../10_deployment/deployment_record.md) |
| J | Consolidated TODO list | [`../TODO.md`](../TODO.md) |
| K | Evidence/screenshot index | [`../assets/README.md`](../assets/README.md) |

## Document control

| Version | Date | Author | Change |
| --- | --- | --- | --- |
| 1.0 | 2026-12-29 | Documentation prepared from repository at `a5f47b0` | Initial documentation repository: background, existing system, requirements/design, database, API/forecast, implementation status, testing, security/privacy, manuals, deployment record, feedback, issues, appendices, TODO list |

Open document-control fields:

- TODO: Team member names and documentation responsibilities (to be supplied by the team).
- TODO: Adviser/course/institution and submission date (to be supplied by the team).
- TODO: Version/change log entries for future revisions (to be maintained by the team).

## Source repository baseline

- Repository: `se/` (remote `git@github.com:Seraph311/DICT-LOG.git`), branch `main`.
- Baseline commit: `a5f47b0` (`docs: document forecast, validation, roles, audit, and checkout logic`), 2026-12-29.
- Total commits at baseline: 57.
- Recent commits: `261add8` repository reorganization; `5437f55` README/env/docs pointer; `a5f47b0` non-behavioral comments.
- Documentation repository remote: TODO (if the team publishes `se_doc` to GitHub, add remote URL and commit hash).
