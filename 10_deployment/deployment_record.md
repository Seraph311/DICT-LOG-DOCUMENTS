# Deployment Record

## Summary of team-provided facts

| Item | Recorded fact |
| --- | --- |
| Trial type | **Local side-by-side trial** with the existing DICT Google Sheets logsheet; not a full production deployment or replacement of DICT's system |
| Period | **November 26, 2026 to December 13, 2026** |
| Hosting/data location | The application and PostgreSQL database were hosted locally for the trial; the database is named `dict_logsheet` |
| Reason for side-by-side | The project was not authorized to replace or operate as DICT's production system |
| Official record | DICT's existing Google Sheets logsheet remained the official record |
| Data-entry process | A DICT employee entered the official logsheet record. While this was happening, the project team verbally asked each visitor for consent to also record their information in the local prototype; only consented information was entered |
| Recorded visitors | **50** records in the locally hosted `dict_logsheet` database |
| Visitor feedback | None collected; visitors did not directly use the system (employee-mediated data entry) |
| Source baseline relation | The last feature commit before the deployment window was `a49e147` on 2026-11-26. No feature commits exist after 2026-11-26 through the documentation baseline `a5f47b0` (2026-12-29). Whether the deployed build exactly matched `a49e147` is TODO. |

```mermaid
timeline
    title Prototype timeline evidenced by git history and team record
    2026-11-11 : Initial scaffold, migrations, auth, visitor log API/UI
    2026-11-17 : Dashboard and public CSM survey
    2026-11-18 : Public Time In, forecast, exports, admin, CSV import
    2026-11-23 : CSM labels/Other/comments and email removal
    2026-11-25 : Time tracking, checkout with CSM, reviewer role removal
    2026-11-26 : Tolerant one-time legacy import (last feature commit)
    2026-11-26 to 2026-12-13 : Local side-by-side trial; Google Sheets remained official
    2026-12-29 : Repository reorganization and documentation baseline
```

## Side-by-side operating procedure (as reported)

1. A visitor arrives at the DICT Camarines Norte Provincial Office.
2. A DICT employee fills out the official Google Sheets logsheet as before.
3. While the employee enters the visitor's information, the project team
   verbally asks the visitor for consent to also record those details in the
   local prototype.
4. Only when the visitor consents does the project team also record the details
   in the prototype.
5. The official Google Sheets logsheet remains the authoritative record.
6. The prototype ran locally. Its records are supplementary trial data for the
   capstone, not production records of the office.

Exact daily procedure, staff/team member names, shift coverage, device/hardware,
network setup, and the local host's network address are not recorded in the
repository:

- TODO: Confirm the exact local host/device, network address, and access method if these
  details are required in the final report.
- TODO: Device/browser used for the deployment and any offline fallback (to be
  supplied by the team).
- TODO: Names/roles of team members and DICT personnel who performed deployment
  (to be supplied by the team).
- TODO: Date/author of the deployment account above and any deployment logbook
  (to be supplied by the team).

## Recorded visitor count

The locally hosted `dict_logsheet` database contains **50 recorded visitors**.

## Deployment evidence

The available UI captures document the local prototype and are not proof that those
screens were captured during the side-by-side trial. No user acceptance test
records or written consent records were supplied for this documentation update;
consent during the trial was requested verbally.

- TODO: Aggregate count of visitors who declined verbal consent, if available;
  do not include personal details.
- TODO: Any deployment incident log or downtime notes (to be supplied by the team).
- TODO: Exact deployed build/version/commit and environment configuration summary
  without secrets (to be supplied by the team).

## Post-deployment status

- No production cutover occurred: the prototype did not replace DICT's production
  system and remains an academic prototype.
- The source at HEAD still implements the original Time Out flow requiring name,
  contact number, and CSM survey before public Time Out. Stakeholder feedback
  suggested removing or simplifying Time Out, but no code change implementing that
  feedback exists in the git history through 2026-12-29. See
  [`../11_feedback/stakeholder_feedback.md`](../11_feedback/stakeholder_feedback.md).
- The deployment database is hosted locally and is not included in the source or
  documentation repositories.

## Technical deployment notes for future operation

These are repository-derived operational notes, not a record of what was done during
the side-by-side deployment.

- **Environment:** run the API with `NODE_ENV=production`, a strong `JWT_SECRET`
  (≥32 chars, generated and stored outside git), explicit `CLIENT_ORIGIN`, and an
  appropriate `TRUST_PROXY` value for the reverse proxy topology. Use the root
  `.env.example` as a template; never commit the real `.env`.
- **Build:** `npm run build` outputs static front-end files in `frontend/dist`.
- **Serving:** the repository contains no reverse proxy, TLS, process manager, or
  static-server configuration. A production deployment would need to serve the
  built front end and proxy `/api` to the Express API over TLS on the same origin
  (the session cookie is `SameSite=Lax` and `Secure` in production).
- **Database:** apply migrations with `npm run migrate`; do not run the synthetic
  seed in production (`NODE_ENV=production` guard). Use a least-privilege database
  role and protected backups. `npm run backup` creates custom-format dumps; restore
  automation is not included.
- **CORS/cookies:** set `CLIENT_ORIGIN` to the deployed front-end origin. If the
  front end and API are on different sites, verify cookie/CORS behavior; the default
  Vite dev proxy assumes same-origin `/api`.
- **Rate limits:** the current implementation uses the default in-memory store; for
  multiple API processes, configure a shared rate-limit store (not implemented).
- **Data handling:** prepare an appropriate notice for any future direct-public
  use, and define retention, backup, and access procedures before handling real
  records.
- **Monitoring:** none is configured; add health checks (`GET /api/health` exists),
  logging, and backup verification before production use.
