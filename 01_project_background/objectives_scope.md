# Objectives, Scope, and Limitations

## Objectives

The project goal recorded in the repository working notes is to replace the
Google Sheets visitor logsheet and separate Google Form CSM with one web app while
preserving the existing fields and functions, and adding validation, roles, an
audit log, analytics, forecasting, export, and import.

Derived from implemented code and team-provided records, the objectives are:

| ID | Objective | Status in source baseline |
| --- | --- | --- |
| OBJ-01 | Digitalize the visitor logsheet fields (date, name, gender, purpose, optional purpose description, Philippine mobile number) in a web form | Implemented |
| OBJ-02 | Provide a public Time In / Time Out flow with server-recorded timestamps | Implemented |
| OBJ-03 | Integrate the CSM survey as a standalone public form and as the required survey before public Time Out | Implemented |
| OBJ-04 | Add server-side and client-side validation with allow-listed lookup values | Implemented |
| OBJ-05 | Add role-based access (`front_desk`, `administrator`) and account management | Implemented; password-reset API exists without a UI |
| OBJ-06 | Maintain an audit trail for create, edit, void, import, and export actions | Implemented |
| OBJ-07 | Provide weekly/monthly visitor summaries, charts, CSM summaries, and comments to administrators | Implemented; UI forecast is weekly only |
| OBJ-08 | Provide a simple visitor-volume forecast with accuracy metrics | Implemented as a moving-average/seasonality model |
| OBJ-09 | Provide aggregate-only CSV and PDF summary exports | Implemented |
| OBJ-10 | Provide a legacy CSV import path with dry run, mapping, duplicate checks, and rejection reporting | Implemented for visitors and CSM; CSM comment mapping is not exposed |
| OBJ-11 | Run the prototype locally beside the official Google Sheets logsheet and obtain consent before recording visitor details | Local side-by-side trial November 26 – December 13, 2026; no production deployment or cutover |
| OBJ-12 | Document remaining gaps, issues, and recommendations | This documentation repository |

## Scope

### In scope (implemented in source)

- Public landing page with Time In, Time Out, and links to the standalone CSM.
- Visitor identification and visit metadata for logging.
- CSM fields: date, age group (with Other), sex, gender (with Other), region of
  residence, service type, office, and optional comment; confidentiality notice and
  contact points.
- Time In and Time Out tracking, including staff closure without a survey when a
  reason is supplied.
- Visitor log search, filtering, pagination, editing, voiding, and role-restricted
  corrections.
- Administrator dashboard, CSM summary/comments, weekly forecast UI, monthly
  forecast API, exports, user management, lookup management (purposes, offices,
  regions), audit log viewing, and CSV import.
- PostgreSQL schema, migrations, synthetic seed, and backup helper.

### Out of scope / not implemented

- Replacement of DICT's production systems or integration with official DICT
  databases/APIs.
- Production hosting, domain, TLS, reverse proxy, process manager, container, or
  CI/CD configuration (none is included in the repository).
- Real production data in the repositories.
- Self-service password change or password-reset screen.
- CSM response editing/deletion, or public visitor read/update/delete endpoints.
- Email collection in the CSM survey (explicitly removed).
- Automated browser/UI test suite in the repository (historical manual headless
  Chrome checks are recorded in the 2026-11-25 test record).
- Age-group management in the admin UI/API.
- A formal privacy impact assessment, retention schedule, or signed consent forms
  in the repository.

## Delimitations and limitations

- The project was not authorized to replace DICT's production system. The
  prototype was run locally beside it; the DICT Google Sheets logsheet remained
  the official system of record.
- Visitors did not directly use the prototype during the local trial. A DICT
  employee entered the official logsheet information while the project team
  verbally asked each visitor for consent to also record their information in
  the prototype. The recorded data reflects employee-mediated entry, not a
  direct public self-service trial.
- The locally hosted deployment database contains 50 recorded visitors; see the
  deployment record.
- The existing Google Sheets/Google Form files, exports, and production backups are
  not included in either repository.
- Forecast accuracy depends on the available history and the seeded development
  dataset; no claim is made that the model is accurate for real deployment demand.
- The prototype uses a single-server in-memory rate-limit store, which is suitable
  for the academic setup but not a multi-instance production configuration.
- Browser/device support was not formally specified or tested beyond the historical
  checks recorded for 2026-11-25.
