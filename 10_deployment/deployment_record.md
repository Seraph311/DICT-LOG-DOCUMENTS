# Deployment Record

## Summary of team-provided facts

| Item | Recorded fact |
| --- | --- |
| Deployment type | **Side-by-side** with the existing DICT Google Sheets logsheet; **not** a replacement of DICT's production system |
| Period | **November 26, 2026 to December 13, 2026** |
| Reason for side-by-side | The prototype could not replace DICT's production system |
| Official record | DICT's existing Google Sheets logsheet remained the official record |
| Data-entry process | A DICT employee filled out the official logsheet; while the information was being entered, the project team asked each visitor for consent to record it in the new system and entered it only when the visitor consented |
| Minimum target | The team reported that the minimum target of **at least 50 visitors** was met. The exact count is not recorded here; see the query and TODO below. |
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
    2026-11-26 to 2026-12-13 : Side-by-side deployment with Google Sheets official
    2026-12-29 : Repository reorganization and documentation baseline
```

## Side-by-side operating procedure (as reported)

1. A visitor arrives at the DICT Camarines Norte Provincial Office.
2. A DICT employee fills out the official Google Sheets logsheet as before.
3. While the visitor's information is being entered, the project team asks the
   visitor for consent to record the same details in the new system.
4. Only when the visitor consents are the details entered into the prototype.
5. The official Google Sheets logsheet remains the authoritative record.
6. The prototype records are considered supplementary deployment data for the
   capstone, not production records of the office.

Exact daily procedure, staff/team member names, shift coverage, device/hardware,
network setup, and where the server ran are not recorded in the repository:

- TODO: Deployment location/hosting (local laptop, office server, cloud, URL) and
  access method (to be supplied by the team).
- TODO: Device/browser used for the deployment and any offline fallback (to be
  supplied by the team).
- TODO: Names/roles of team members and DICT personnel who performed deployment
  (to be supplied by the team).
- TODO: Date/author of the deployment account above and any deployment logbook
  (to be supplied by the team).
- TODO: Consent script, consent recording method, and the number of visitors who
  declined consent (to be supplied by the team; aggregate count only, no personal
  details).

## Exact deployment visitor count

**Status: TODO — not present in either repository.** The local development database
available during documentation contains only synthetic seed/development data and is
not the deployment database; its counts were deliberately not reported as
deployment participation. No deployment database backup or aggregate count export is
stored in the repositories.

- TODO: Run the query below against the **actual deployment database or deployment
  backup** (or retrieve the equivalent aggregate from the team's deployment records)
  and record the result here with the query date and data source. To be supplied by
  the team/operator who holds the deployment database.

### Query (aggregate only; do not select names or contact numbers)

Confirm first that the database/backup is the deployment data source and not a
development seed database. If the database mixes seed/demo rows with deployment
rows, agree and document an exclusion rule before using the result; `source` alone
cannot distinguish deployment rows from synthetic staff/public rows.

```sql
-- Deployment window: 2026-11-26 through 2026-12-13 (inclusive).
SELECT
  count(*) AS active_visit_entries,
  count(DISTINCT (lower(btrim(name)), contact_number)) AS distinct_name_phone_pairs,
  min(visit_date) AS first_visit_date,
  max(visit_date) AS last_visit_date,
  count(*) FILTER (WHERE source = 'public') AS from_public,
  count(*) FILTER (WHERE source = 'staff') AS from_staff,
  count(*) FILTER (WHERE source = 'import') AS from_import
FROM visitor_logs
WHERE voided = false
  AND visit_date BETWEEN DATE '2026-11-26' AND DATE '2026-12-13';
```

Notes on interpreting the result:

- `active_visit_entries` counts non-voided visit rows. `distinct_name_phone_pairs`
  approximates unique visitors by name + contact number; it is not a perfect person
  identifier (two visitors could share a name/phone, or one person could use
  different details).
- Confirm whether the reported target "at least 50 visitors" means visit entries or
  distinct visitors; record which metric is being used.
- Also record voided rows and source/date breakdown only as aggregate counts if
  needed; voided rows are excluded from active totals.
- Do not copy raw visitor rows or contact numbers into this repository.

### Result record

| Field | Value |
| --- | --- |
| Data source (deployment DB / backup filename / report) | TODO |
| Date query was run | TODO |
| Executed by | TODO |
| Metric definition used (visit entries or distinct visitors) | TODO |
| Active visitor count | TODO |
| Distinct name + phone pairs | TODO |
| First / last visit date in data | TODO |
| Excluded non-deployment rows rule (if any) | TODO |
| Notes | TODO |

## Deployment evidence

No deployment screenshots, signed forms, DICT approval letters, user acceptance
test records, or consent records are present in either repository. Do not fabricate
them.

- TODO: Deployment screenshots/photo evidence (to be supplied by the team; add to
  `../assets/` with a caption, date, and source).
- TODO: DICT approval/acceptance letter or memorandum (if any) (to be supplied by
  the team).
- TODO: Consent records summary (procedure and aggregate counts, not personal
  details) (to be supplied by the team).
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
- The local development seed is not deployment data. No post-deployment real data is
  committed.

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
- **Data and privacy:** obtain any required DICT approvals and privacy review,
  prepare a consent/privacy notice for direct public use, and define retention,
  backup, and access procedures before handling real records. See
  [`../08_security_and_privacy/privacy_and_consent.md`](../08_security_and_privacy/privacy_and_consent.md).
- **Monitoring:** none is configured; add health checks (`GET /api/health` exists),
  logging, and backup verification before production use.
