# Actors, Roles, and Use Cases

## Actors

| Actor | Description | Authentication |
| --- | --- | --- |
| Public visitor | Anonymous person using the landing page for Time In/Time Out or submitting the standalone CSM survey | None; write-only public endpoints |
| Front desk | DICT staff who records and maintains visitor logs | Username/password session (`front_desk`) |
| Administrator | DICT staff with full analytics, administration, export, import, and audit access | Username/password session (`administrator`) |
| System scheduler / operator | Person running migrations, seed, backup, and deployment tasks | Local/operator access; no UI |

## Use-case diagram

```mermaid
flowchart LR
    V((Public visitor))
    F((Front desk))
    A((Administrator))

    subgraph Public[Public use cases]
        UC1[Time In: submit visitor details]
        UC2[Time Out: find open visit]
        UC3[Complete CSM survey for Time Out]
        UC4[Submit standalone CSM survey]
    end

    subgraph Staff[Staff use cases]
        UC5[Log in/out]
        UC6[Create staff visitor entry]
        UC7[Search, filter, and paginate visitor logs]
        UC8[Edit visitor details]
        UC9[Void visitor log]
        UC10[Time out without survey with reason]
        UC11[Correct visit date and times]
    end

    subgraph Admin[Administrator use cases]
        UC12[View dashboard summary and analytics]
        UC13[View CSM summaries and comments]
        UC14[View weekly/monthly forecast]
        UC15[Export CSV/PDF summary]
        UC16[Manage users and reset passwords via API]
        UC17[Manage purposes, offices, regions]
        UC18[Import legacy visitors/CSM CSV]
        UC19[View and filter audit log]
    end

    V --> UC1
    V --> UC2
    UC2 --> UC3
    V --> UC4
    F --> UC5
    F --> UC6
    F --> UC7
    F --> UC8
    F --> UC9
    F --> UC10
    A --> UC5
    A --> UC6
    A --> UC7
    A --> UC8
    A --> UC9
    A --> UC10
    A --> UC11
    A --> UC12
    A --> UC13
    A --> UC14
    A --> UC15
    A --> UC16
    A --> UC17
    A --> UC18
    A --> UC19
```

## Permission matrix

Legend: `✓` allowed; `—` denied; `public` unauthenticated; `own` only current user
restrictions.

| Function / endpoint | Public | Front desk | Administrator |
| --- | --- | --- | --- |
| `GET /api/health` | ✓ | ✓ | ✓ |
| `GET /api/lookups` | ✓ | ✓ | ✓ |
| `POST /api/visitors/public` | ✓ (rate-limited) | ✓ | ✓ |
| `POST /api/checkout/start` | ✓ (rate-limited) | ✓ | ✓ |
| `POST /api/checkout/complete` | ✓ (token required) | ✓ (token required) | ✓ (token required) |
| `POST /api/csm` | ✓ (rate-limited) | ✓ | ✓ |
| Login / logout / own session | login/logout public; `/me` authenticated | ✓ | ✓ |
| `POST /api/visitors` (staff entry) | — | ✓ (date forced today) | ✓ (may backdate) |
| `GET /api/visitors` | — | ✓ | ✓ |
| `PATCH /api/visitors/:id` details | — | ✓ | ✓ |
| Change `visit_date` on edit | — | — (403 if changed) | ✓ |
| Correct `time_in` / `time_out` | — | — (403) | ✓ |
| `POST /api/visitors/:id/close` | — | ✓ (reason required) | ✓ (reason required) |
| `POST /api/visitors/:id/void` | — | ✓ | ✓ |
| `GET /api/dashboard/summary`, `/analytics` | — | — (403) | ✓ |
| `GET /api/csm/summary`, `/comments` | — | — (403) | ✓ |
| `GET /api/forecast` | — | — (403) | ✓ |
| `GET /api/export/summary.csv`, `.pdf` | — | — (403) | ✓ |
| `/api/admin/users*` | — | — (403) | ✓ (self-deactivation/demotion blocked) |
| `/api/admin/lookups/*` | — | — (403) | ✓ |
| `GET /api/admin/audit` | — | — (403) | ✓ |
| `/api/import/*` | — | — (403) | ✓ |

The API role checks were verified by the automated role-matrix tests on 2026-11-25
(historical record) and remain covered by `se/tests/app.test.js` on 2026-12-29.

## Detailed use cases

### UC-01 Public Time In

1. Visitor opens `/`.
2. Selects **Time In (log my visit)**.
3. Enters name, gender, purpose, optional Others description, contact number. The
   date is set by the server to today in Asia/Manila; `time_in` is set by the
   server using `now()`.
4. On success, the visit is inserted with `source = 'public'` and audited; the page
   shows a confirmation and a link to the satisfaction survey.
5. Failure cases: missing/invalid field (400 with field errors), honeypot/rate limit
   rejection, server error.

### UC-02 and UC-03 Public Time Out with CSM

1. Visitor selects **Time Out (leaving)**.
2. Enters the same name and contact number as the open visit.
3. Server checks for exactly one non-voided, open visit today matching trimmed
   lower-case name and contact number. If zero or multiple matches, returns a
   generic 404 message without revealing which detail failed.
4. On success, server issues a 15-minute signed token containing the visit ID and
   purpose `checkout`.
5. Browser navigates to `/checkout/survey` (token held in React state; reloading
   loses it and redirects to `/`).
6. Visitor completes the CSM survey. The server verifies the token and CSM, then
   in one transaction inserts the CSM response, sets the visit's `time_out`,
   `time_out_by = 'visitor'`, and `survey_completed = true`, and writes an audit
   row.
7. Failure cases: invalid/expired token (401), visit already closed/voided (409),
   invalid survey (400, visit remains open), rate limit on start (429).

### UC-04 Standalone CSM

1. Visitor opens `/survey` (or the top-bar link).
2. Fills date, age group, sex, gender, region, service type, office, optional
   comment; Other age/gender requires a description.
3. Server validates against allow-lists and inserts a `csm_responses` row; no
   visitor link is stored. Audited as `create` with actor null.

### UC-05 to UC-10 Staff visitor-log operations

- Login via `/login`; front desk lands at `/visitors`, administrator at
  `/dashboard` or can navigate to `/visitors`.
- Staff create entries; front-desk entries are dated today. Pressing Enter submits
  the form; the required field validation runs on client and server.
- Table filters: name search (debounced), from/to date, purpose, show voided,
  still inside; 25 rows per page.
- Edit modal allows changing visitor details. Only administrators see/edit date,
  time in, and time out fields.
- Void is irreversible from the UI and keeps the row; optional reason accepted by
  the API (UI sends no reason). Voided rows cannot be edited, closed, or voided
  again.
- Staff closure requires a non-empty reason of at most 200 characters and is
  audited.

### UC-11 Administrator time corrections

- Administrator edits a visit record and adjusts `visit_date`, `time_in`, or
  `time_out`. The API converts ISO timestamps, rejects `time_out < time_in`, stores
  the change, updates `updated_at`, and writes an `edit` audit row with time
  changes.

### UC-12 to UC-19 Administrator operations

- Dashboard: summary month, chart date range, export buttons, three tabs (Visitor
  activity, CSM responses, Forecast). Forecast tab requests weekly granularity once
  and reuses the cached response.
- CSM summary/comments: filtered by chart date range for summaries; comments are
  paginated (10 per page in UI) across all dates.
- Admin page: user create/update role/active; lookups add/activate/deactivate for
  purposes, offices, regions; legacy import panel; audit panel (action filter only).
- Password reset and audit user/date/pagination filtering are API-only in the UI.

## Business rules and edge cases

- A visitor must have a valid active purpose at creation; inactive lookups are
  rejected for new entries but existing rows remain visible.
- Changing a visitor's purpose from `Others` to another value clears
  `purpose_other`; selecting `Others` requires a description.
- An administrator can backdate a visit, but future dates are rejected by validation.
- The public checkout token is not tied to a browser cookie and is valid for 15
  minutes; completing closes the visit exactly once.
- CSM and visitor logs are not linked by a foreign key or stored join key.
- Audit `details` redaction strips `email`, `contact_number`, `password`, and
  `password_hash` keys on read; writes avoid those fields.
