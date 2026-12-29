# DICT Camarines Norte Logsheet Web Application — Documentation Repository

This repository contains the project documentation for the academic capstone
**DICT Camarines Norte — Logsheet Web Application**. The working source code lives
in the sibling repository [`../se`](../se/README.md) (GitHub remote
`git@github.com:Seraph311/DICT-LOG.git`).

The application is a prototype that combines the office's Google Sheets visitor
logsheet and its separate Google Form, **DICT Online Client Satisfaction
Measurement (CSM)**, into one React + Express + PostgreSQL system. It was run
**side by side** with the existing Google Sheets logsheet from **November 26, 2026
to December 13, 2026**; it did not replace DICT's production system, and the DICT
logsheet remained the official record. See
[`10_deployment/deployment_record.md`](10_deployment/deployment_record.md).

> **Documentation rule used throughout this repository:** only facts observable in
> the source code, database schema/migrations, tests, git history, or explicitly
> supplied by the project team are recorded as facts. Missing information is marked
> `TODO:` with the person or role expected to supply it. See the consolidated
> [`TODO.md`](TODO.md). No production data, `.env` values, passwords, or real
> personal information are included. All example data in the source repository is
> synthetic.

Documentation status: **2026-12-29**. Source repository baseline documented:
branch `main`, commit `a5f47b0` (57 commits in total at that time).

## Documentation map

| Folder/file | Contents |
| --- | --- |
| [`01_project_background/`](01_project_background/README.md) | Context, objectives, scope, limitations, and methodology |
| [`02_existing_system/`](02_existing_system/README.md) | Description of the existing Google Sheets logsheet and Google Form CSM |
| [`03_requirements_and_design/`](03_requirements_and_design/README.md) | Requirements, roles/use cases, architecture and UI flows |
| [`04_database/`](04_database/README.md) | ER diagram, data dictionary, migrations, and seed |
| [`05_technology/`](05_technology/README.md) | Technology stack, API reference, and forecast algorithm |
| [`06_implementation/`](06_implementation/README.md) | Implemented modules, status, and known code gaps |
| [`07_testing/`](07_testing/README.md) | Test plan, test coverage, and dated results |
| [`08_security_and_privacy/`](08_security_and_privacy/README.md) | Security controls, privacy design, and deployment consent process |
| [`09_manuals/`](09_manuals/README.md) | Public visitor, front desk, administrator, and developer guides |
| [`10_deployment/`](10_deployment/README.md) | Side-by-side deployment record and evidence TODOs |
| [`11_feedback/`](11_feedback/README.md) | Stakeholder feedback and visitor-feedback status |
| [`12_issues_and_improvements/`](12_issues_and_improvements/README.md) | Known issues, recommendations, and conclusion |
| [`assets/`](assets/README.md) | Evidence/screenshot index (no fabricated assets) |
| [`TODO.md`](TODO.md) | All remaining TODOs grouped by the input needed |

## 22-section capstone documentation outline

The following 22-section outline is the documentation index for this repository.
Each section points to the files that contain the current evidence-based content and
the TODOs for information only the team can supply.

| No. | Section | Primary files |
| --- | --- | --- |
| 1 | Project title, team, and document control | [`README.md`](README.md), [`TODO.md`](TODO.md) |
| 2 | Background and context | [`01_project_background/project_background.md`](01_project_background/project_background.md) |
| 3 | Objectives | [`01_project_background/objectives_scope.md`](01_project_background/objectives_scope.md) |
| 4 | Scope and limitations | [`01_project_background/objectives_scope.md`](01_project_background/objectives_scope.md) |
| 5 | Methodology | [`01_project_background/methodology.md`](01_project_background/methodology.md) |
| 6 | Existing system analysis | [`02_existing_system/existing_system_analysis.md`](02_existing_system/existing_system_analysis.md) |
| 7 | Requirements specification | [`03_requirements_and_design/requirements.md`](03_requirements_and_design/requirements.md) |
| 8 | Roles and use cases | [`03_requirements_and_design/use_cases.md`](03_requirements_and_design/use_cases.md) |
| 9 | System design and UI flows | [`03_requirements_and_design/system_design.md`](03_requirements_and_design/system_design.md) |
| 10 | Database design and data dictionary | [`04_database/erd.md`](04_database/erd.md), [`04_database/data_dictionary.md`](04_database/data_dictionary.md), [`04_database/migrations_and_seed.md`](04_database/migrations_and_seed.md) |
| 11 | Technology stack | [`05_technology/tech_stack.md`](05_technology/tech_stack.md) |
| 12 | API reference | [`05_technology/api_reference.md`](05_technology/api_reference.md) |
| 13 | Forecast algorithm | [`05_technology/forecast_algorithm.md`](05_technology/forecast_algorithm.md) |
| 14 | Implementation status | [`06_implementation/implementation_status.md`](06_implementation/implementation_status.md) |
| 15 | Testing and results | [`07_testing/test_plan.md`](07_testing/test_plan.md), [`07_testing/test_cases.md`](07_testing/test_cases.md), [`07_testing/test_results.md`](07_testing/test_results.md) |
| 16 | Security | [`08_security_and_privacy/security.md`](08_security_and_privacy/security.md) |
| 17 | Privacy, consent, and data handling | [`08_security_and_privacy/privacy_and_consent.md`](08_security_and_privacy/privacy_and_consent.md) |
| 18 | User manuals | [`09_manuals/`](09_manuals/README.md) |
| 19 | Deployment record | [`10_deployment/deployment_record.md`](10_deployment/deployment_record.md) |
| 20 | Feedback | [`11_feedback/stakeholder_feedback.md`](11_feedback/stakeholder_feedback.md), [`11_feedback/visitor_feedback.md`](11_feedback/visitor_feedback.md) |
| 21 | Issues, recommendations, and conclusion | [`12_issues_and_improvements/issues_and_recommendations.md`](12_issues_and_improvements/issues_and_recommendations.md) |
| 22 | References, appendices, and document control | [`12_issues_and_improvements/references_and_appendices.md`](12_issues_and_improvements/references_and_appendices.md), [`assets/README.md`](assets/README.md) |

## Quick facts

- **Existing system owner:** DICT Camarines Norte Provincial Office.
- **Existing tools:** Google Sheets logsheet (Form, Data, and Dashboard sheets with
  a Save button) and a separate Google Form named *DICT Online Client Satisfaction
  Measurement*.
- **Prototype stack:** React 19 + Vite, Node.js/Express 5, PostgreSQL, Zod, JWT
  httpOnly cookie authentication, bcrypt, Recharts, PDFKit.
- **Roles:** public visitor (write-only Time In, Time Out with CSM, standalone CSM),
  `front_desk`, and `administrator`.
- **Side-by-side deployment:** November 26, 2026 to December 13, 2026; DICT's
  Google Sheets logsheet remained the official record. A DICT employee filled the
  official logsheet, and the team asked each visitor for consent before recording
  the details in the prototype. The team reported that the minimum target of at
  least 50 visitors was met; the exact count must come from the deployment database
  ([query and TODO](10_deployment/deployment_record.md)).
- **Current verification:** on 2026-12-29, `npm run build` passed (with the existing
  Vite chunk-size warning), `npm test` passed **51/51** tests in an isolated
  database, and the forecast/dashboard/export verification scripts passed. Details
  and the earlier 2026-11-25 record are in
  [`07_testing/test_results.md`](07_testing/test_results.md).

## Known missing information

Items that cannot be derived from code or repository history are consolidated in
[`TODO.md`](TODO.md). The largest outstanding inputs are the team/adviser details,
the exact deployment visitor count (from the deployment database), stakeholder
feedback metadata and the team's decision on the Time Out feedback, visual/signed
evidence, and the license choice.
