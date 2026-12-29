# Privacy, Consent, and Data Handling

## Data inventory

Columns below are present in the final schema (`se/database/schema.sql`). No real
records are included in either repository; syntax and behavior are described from
code and the team-provided deployment account.

| Dataset / table | Personal or sensitive data | Operational data | Purpose |
| --- | --- | --- | --- |
| Visitor log (`visitor_logs`) | `name`, `contact_number`, `gender` | `visit_date`, `purpose`, `purpose_other`, `source`, `created_by` (staff user id or null), `time_in`, `time_out`, `time_out_by`, `survey_completed`, `close_reason`, timestamps, `voided` | Office visitor record, visit duration, reporting |
| CSM (`csm_responses`) | `age_group`/`age_other`, `sex`, `gender`/`gender_other`, `region`, optional free-text `comment` (respondents are instructed not to include name/contact details) | `response_date`, `service_type`, `office`, timestamps | Client satisfaction measurement; aggregate reporting and comments review |
| Staff accounts (`users`) | `full_name`, `username`, `password_hash` | `role`, `is_active`, timestamps | Authentication and role-based access |
| Audit log (`audit_log`) | Actor user reference for staff actions; public actions have null actor | Action, entity, entity id, redacted/limited JSON details, timestamp | Accountability and traceability |
| Import batches (`import_batches`) | Uploader user id; filename | Row/success/error/duplicate counts, status, timestamp | Import tracking |
| Lookup tables (`purposes`, `offices`, `regions`, `age_groups`) | None | Active labels and ordering | Form choices and validation |
| `schema_migrations` | None | Migration version/checksum/time | Schema management |

Notes:

- Email was removed from CSM (`010_remove_csm_email.sql`; commits on 2026-11-23);
  there is no CSM email column, and the server ignores a submitted email key.
- `csm_responses` has **no visitor reference**. This prevents linking a satisfaction
  response to an individual visitor row, including for checkout.
- Public visitor Time In has no user account; `created_by` is `NULL` and
  `source = 'public'`. Public CSM creates an audit row with `actor_id = NULL`.
- Contact numbers are available to authenticated front desk/administrator users in
  the staff visitor log. They are not included in dashboards, CSV/PDF exports, or
  audit details.
- CSM comments are visible only to administrators in the comments list; comments are
  excluded from CSV/PDF exports and aggregate endpoints.

## Side-by-side deployment consent process (team-provided facts)

The following is the account supplied by the project team for the deployment period
**November 26 – December 13, 2026**:

1. The prototype could not replace DICT's production system, so it was run **side
   by side** with DICT's existing Google Sheets visitor logsheet.
2. A DICT employee filled out the official logsheet.
3. While the visitor's information was being entered, the project team **asked each
   visitor for consent** to record that information in the new system.
4. Information was entered into the new system **only when the visitor consented**.
5. The DICT logsheet remained the official record.

This process is reported by the team; no signed consent forms, consent script,
recording log, or consent counts are included in either repository.

- TODO: Consent script/notice wording actually used (to be supplied by the team).
- TODO: Whether consent was verbal or written, how refusals were recorded, and where
  consent evidence is stored (to be supplied by the team).
- TODO: Date/participant/ethics approval details for the deployment, if required by
  the institution (to be supplied by the team).

## Consent and notice in the application

- The standalone and checkout CSM page displays the confidentiality text supplied
  from the existing CSM process in English and Filipino, plus contact points for
  ARTA, PACe, and the CSE Contact Center ng Bayan, and notes that the comment field
  should not include name or contact details.
- The public visitor Time In and Time Out forms do not contain an explicit consent
  checkbox or a visitor-log privacy notice in the UI. During deployment, consent
  was obtained through the team's manual process before encoding. For any future
  direct public deployment, the team should determine whether an on-screen notice
  and/or consent step is required and implement it.

Exact English confidentiality notice in `frontend/src/pages/SurveyPage.jsx`:

> This Client Satisfaction Measurement (CSM) survey aims to track the client
> experience of government offices. Your answers will enable this office to provide
> a better service. For privacy and security, rest assured that all the information
> that you will share shall remain confidential.

## Data minimization and purpose limitation

- Only fields required by the existing logsheet/CSM process and operational
  reporting are stored; CSM email was removed.
- Contact numbers support the public Time Out lookup (matching name and contact
  number) and visitor-log operations; they are excluded from reporting exports.
- Voiding preserves records instead of deleting them; no public or staff API hard
  deletes visitor logs or CSM responses.
- No advertising, profiling, or third-party analytics code is present in the
  application.

## Access and disclosure

| Data | Public | Front desk | Administrator |
| --- | --- | --- | --- |
| Visitor names/contact numbers | Own submitted details only during form entry; no read API | Read/list/edit in staff visitor log | Read/list/edit; corrections |
| CSM responses (individual) | No read access | No access | Comments list (date, service type, office, comment) and aggregates |
| Aggregated summaries | No | No | Dashboard, forecast, CSV/PDF export |
| Audit log | No | No | Yes |

## Retention, backups, and disposal

- No retention period, purge job, anonymization process, or deletion workflow is
  defined in the code or repository.
- `npm run backup` creates manual custom-format PostgreSQL dumps; retention and
  secure storage of backups are not specified.
- `voided` visitor rows remain in the database.
- TODO: Records retention and disposal schedule (to be supplied by the team/DICT).
- TODO: Backup retention, access control, and secure disposal procedure (to be
  supplied by the team).
- TODO: Data subject request/contact procedure for privacy inquiries (to be
  supplied by the team).

## Repository privacy safeguards

- Both repositories contain synthetic data only. The seed uses fabricated names,
  phone numbers, comments, and `example.invalid` emails in test fixtures; demo
  passwords are development-only defaults overridable by `SEED_DEMO_PASSWORD`.
- `.gitignore` excludes `.env`, key/pem files, logs, uploads, backups, and
  `real-data/`/`private-data/` directories.
- The seed exits when `NODE_ENV=production`.
- Verification scripts use seeded synthetic records for privacy checks and assert
  exports contain no names, phone patterns, `@`, or CSM comments.

## Compliance and formal privacy documentation

No privacy impact assessment, data-sharing agreement, DICT approval letter, or
formal compliance statement is present in either repository. The team should avoid
claiming certification or full legal compliance without supporting documents.

- TODO: Institutional/DICT privacy approval or memorandum references (to be
  supplied by the team).
- TODO: Whether a Data Privacy Act impact assessment or office privacy notice is
  required for the capstone and for any future deployment (to be confirmed by the
  team/adviser).
