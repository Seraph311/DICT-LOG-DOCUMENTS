# System Design

## Architecture

The application is a three-tier web system: React SPA, Express REST API, and
PostgreSQL. In development, Vite serves the front end on port 5173 and proxies
`/api` to Express on port 4000. A production serving topology is not defined in the
repository.

```mermaid
flowchart TB
    subgraph Client[Browser]
        SPA[React 19 SPA<br/>React Router + Recharts]
        LS[Checkout token in React state]
        SPA --- LS
    end

    subgraph Server[Node.js 24 / Express 5 API :4000]
        MW[Helmet · CORS · JSON 100kb · cookie-parser]
        API[Route handlers]
        AUTH[JWT httpOnly cookie + requireAuth/requireRole]
        VAL[Zod validation + HttpError]
        AUD[Audit writer in DB transaction]
        FC[Forecast module]
        MW --> API
        API --> AUTH
        API --> VAL
        API --> AUD
        API --> FC
    end

    subgraph Data[PostgreSQL 16]
        DB[(dict_logsheet)]
    end

    SPA -->|HTTP fetch /api credentials include| MW
    API -->|pg Pool parameterized SQL| DB
    AUD --> DB
    FC --> DB
    SPA -. Vite dev proxy to port 4000 .-> Server
```

### Design characteristics

- **Single-page front end:** React with function components, hooks, and context
  (`AuthContext`) for the current user. Styling is plain CSS in
  `frontend/src/styles.css`.
- **REST API:** Express routers under `/api/*`; JSON request/response bodies,
  except CSV/PDF downloads and multipart CSV import.
- **Authentication:** JWT signed with `JWT_SECRET`, delivered as an httpOnly
  `token` cookie (SameSite=Lax, Secure in production, 8-hour expiry). The API
  reloads the user row on every authenticated request so deactivation and role
  changes apply immediately.
- **Validation:** Zod schemas on the server; parallel client validation helpers for
  immediate feedback. Database CHECK/FK constraints provide a final guard.
- **Transactions:** Visitor creation, edits, voids, closures, checkout completion,
  imports, and admin writes use explicit PostgreSQL transactions; audit rows are
  written with the same client.
- **Public write-only boundary:** Public users can create visitor logs and CSM
  responses and perform Time Out with a signed token, but cannot read, edit, or
  void visitor records.

## Backend module breakdown

| Module | Responsibilities |
| --- | --- |
| `src/app.js` | Express app, security middleware, router mounting, 404 and error handling |
| `src/server.js` | Enforces `JWT_SECRET` length ≥32, starts HTTP listener |
| `src/config.js` | Loads `.env` from repository root; exports port, origins, DB settings, demo password |
| `src/db/pool.js` | PostgreSQL pool from URL or local socket settings; DATE parser returns strings |
| `src/middleware/auth.js` | JWT cookie creation/clearing, DB-backed `requireAuth`, `requireRole` |
| `src/validation/*.js` | Zod schemas for visitors, CSM, dashboard ranges, forecast |
| `src/lib/validate.js` | Converts Zod errors to `HttpError` with field messages |
| `src/lib/http-error.js` | `HttpError` and async route wrapper |
| `src/lib/audit.js` | Writes audit rows in the caller's transaction |
| `src/routes/auth.js` | Login rate limit, bcrypt compare, session cookie, logout, `/me` |
| `src/routes/visitors.js` | Public Time In, staff list/create/edit/close/void |
| `src/routes/checkout.js` | Public Time Out start token and CSM+closure transaction |
| `src/routes/csm.js` | Public CSM submit, admin summary and comments |
| `src/routes/dashboard.js` | Admin monthly summary and range analytics |
| `src/routes/forecast.js` | Admin forecast endpoint |
| `src/routes/export.js` | Admin CSV/PDF aggregate report generation |
| `src/routes/import.js` | Admin CSV import dry run/confirm and status |
| `src/routes/admin.js` | Admin users, lookups, audit viewer |
| `src/routes/lookups.js` | Public active lookup values grouped for forms |
| `src/forecast.js` | Moving-average + weekday-seasonality forecast and metrics |
| `src/import/csv.js` | CSV parser and rejection CSV builder |
| `src/import/legacy.js` | Legacy column aliases, date/phone normalization, row preparation |

## Frontend routes and pages

| Route | Component | Access | Notes |
| --- | --- | --- | --- |
| `/` | `PublicVisitorPage` | Public | Time In/Time Out toggle; shows survey link after Time In |
| `/survey` | `SurveyPage` | Public | Standalone CSM |
| `/checkout/survey` | `SurveyPage` with checkout token | Public with in-memory token | Redirects to `/` if token absent (e.g., page reload) |
| `/login` | `LoginPage` | Public | Redirects authenticated users by role |
| `/staff` | `StaffHome` | Any authenticated user | Administrator → dashboard; front desk → `/visitors` |
| `/visitors` | `VisitorLogPage` | `front_desk`, `administrator` | New entry, table, edit modal |
| `/dashboard` | `DashboardPage` | `administrator` | Summary, analytics, CSM, forecast, exports |
| `/admin` | `AdminPage` | `administrator` | Users, lookups, import, audit |
| `*` | `NotFoundPage` | Public | 404 page |

Unauthenticated access to protected pages redirects to `/login`; an authenticated
user with the wrong role sees `ForbiddenPage`.

## Key request flows

### Public Time In

```mermaid
sequenceDiagram
    actor V as Visitor
    participant UI as React Landing Page
    participant API as POST /api/visitors/public
    participant DB as PostgreSQL
    V->>UI: Fill form, Save
    UI->>API: JSON details (no client time_in)
    API->>API: Rate limit, Zod validation, purpose active check
    API->>DB: BEGIN; INSERT visitor_logs (source='public', time_in=now()); INSERT audit_log; COMMIT
    DB-->>API: id
    API-->>UI: 201 {ok:true}
    UI-->>V: Confirmation + survey link
```

### Public Time Out with CSM

```mermaid
sequenceDiagram
    actor V as Visitor
    participant UI as React Landing Page / Survey
    participant API as Express API
    participant DB as PostgreSQL
    V->>UI: Enter name + contact number
    UI->>API: POST /api/checkout/start
    API->>DB: Find exactly one open non-voided visit today matching name/phone
    API-->>UI: {token} (15 min JWT) or generic 404
    UI->>API: POST /api/checkout/complete {token, CSM fields}
    API->>API: Verify token + validate CSM
    API->>DB: BEGIN; lock visit; INSERT csm_responses; UPDATE visitor_logs SET time_out=now(), time_out_by='visitor', survey_completed=true; INSERT audit_log; COMMIT
    API-->>UI: 201 {response_id, time_out}
```

### Administrator export

```mermaid
sequenceDiagram
    actor A as Administrator
    participant UI as Dashboard
    participant API as GET /api/export/summary.csv or .pdf
    participant DB as PostgreSQL
    A->>UI: Click Export
    UI->>API: from, to + session cookie
    API->>DB: Aggregate visitor and CSM queries (no PII)
    API->>DB: INSERT audit_log action='export'
    API-->>UI: CSV/PDF attachment
```

## Database access and consistency

- Queries use `pg` placeholders; lookup table names/fields are chosen from a fixed
  in-code map (`LOOKUPS`), never directly from user input.
- Admin PATCH endpoints dynamically build `SET` clauses only from allow-listed
  fields.
- Updates to visitor logs use `SELECT ... FOR UPDATE` inside a transaction to
  prevent concurrent double-closing/editing.
- Import confirmation is transactional; a failed row or constraint aborts the
  batch.
- Audit rows use the same transaction so they commit/roll back with the action.

## Error handling

- API errors use the shape `{ "error": { "message": "...", "fields": { ... } } }`.
- Validation failures return 400 with per-field messages.
- 401 for missing/invalid session or checkout token; 403 for role denial; 404 for
  not found (and generic checkout lookup miss); 409 for conflicts such as duplicate
  username, voided edits, already closed visits; 429 for rate limits.
- 5xx errors return a generic `Internal server error` message; server logs the
  error when status ≥ 500.
- JSON body limit is 100 KB; CSV upload limit is 5 MB.

## Design decisions and trade-offs

| Decision | Reason |
| --- | --- |
| CSM is not linked to a visitor row | Privacy separation; checkout still closes the visit atomically without storing a join key |
| Void instead of delete | Preserves log history and auditability |
| JWT in httpOnly cookie + DB reload | Avoids tokens in JS-accessible storage and allows immediate deactivation/role changes |
| Time Out requires CSM for public users | Enforces the business rule that a public visit may not be closed without a survey; staff can close without survey only with a reason |
| Admin-only analytics/exports/import/audit | Least privilege for sensitive or bulk operations |
| Aggregate-only exports | Avoids exporting visitor names, contact numbers, or free-text CSM comments |
| Optional separate admin time corrections | Front desk can fix typo fields without silently altering official timestamps; corrections remain audited |

## Known design limitations

See [`../12_issues_and_improvements/issues_and_recommendations.md`](../12_issues_and_improvements/issues_and_recommendations.md)
for concrete code-level issues found during documentation, including the visitor
honeypot binding, timezone differences, static purpose filter, incomplete admin UI
coverage, and forecast handling of zero-visit periods.
