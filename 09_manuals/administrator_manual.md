# Administrator Manual

Role: `administrator`. Administrators can use all front-desk visitor-log functions
plus dashboards, CSM summaries/comments, forecast, exports, legacy CSV import, user
management, lookup management, and the audit log.

## Signing in

Open `/login`, enter the administrator username and password, and click **Sign in**.
Administrators land on `/dashboard`. The top bar provides **Dashboard**, **Admin**,
**Import**, **Visitor log**, **Client Satisfaction Survey**, and **Log out**.

## Visitor log

Open `/visitors` or click **Visitor log**. The page works like the front desk
manual, with these additional abilities:

- **Backdate or change visit date** in the new-entry form or edit dialog.
- **Correct Time In / Time Out** in the edit dialog using `datetime-local` inputs
  interpreted in Asia/Manila. Time Out cannot be earlier than Time In. Corrections
  are recorded in the audit log.
- All other visitor actions (create, search, filter, edit details, void, staff
  close without survey) remain available.

## Dashboard

Open `/dashboard`. Controls at the top:

- **Summary month** — changes the monthly summary cards and sets the chart range to
  that month.
- **Chart range from / to** — sets the range for analytics, CSM summaries, and
  exports.
- **Export CSV** / **Export PDF** — downloads an aggregate summary for the current
  chart range (see below).

### Visitor activity tab

- Four summary cards for the selected **summary month**: Total visitors, Male
  visitors, Female visitors, and Today's visitors. Counts exclude voided records;
  "Today's visitors" counts active records dated today in Asia/Manila regardless of
  the selected summary month. "Others" gender is included in Total but not in
  Male/Female.
- Charts for the chart date range: **Visitors by purpose** (horizontal bars),
  **Daily trend** (line), and **Monthly trend** (line), using non-voided visits.
- Empty states appear when there are no records in the range.

### Client satisfaction responses tab

- Six bar charts for the current chart range: responses by service type, office,
  age group, region of residence, sex, and gender.
- **Comments** list shows non-blank comments with dates, service type, and office,
  paginated 10 per page. The comments endpoint returns comments across all dates,
  not only the selected chart range.
- The CSM data is separate from visitor logs and is not linked to individual
  visitors.

### Forecast tab

- Loads the **weekly** forecast from `/api/forecast?granularity=week` the first time
  the tab is opened and caches it for that page session (changing the month/range
  does not refresh the forecast; reload the page to refetch).
- Shows a line chart of observed vs forecast periods, a **Forecast accuracy** table
  (model and naive baseline MAE/MAPE), and a note. If there is not enough history
  (minimum 8 weekly periods / 4 monthly periods), an explanatory "Not enough
  history" panel appears.
- The API also supports `granularity=month`; the UI does not expose a monthly
  toggle. See [`../05_technology/forecast_algorithm.md`](../05_technology/forecast_algorithm.md).

## Exports (CSV and PDF)

Click **Export CSV** or **Export PDF** on the dashboard. The file is generated for
the current **chart range** and includes:

- Visitor totals: total, male, female, others.
- Visitors by purpose and by gender with percentages.
- Visitors per day for every date in the range (zero-filled, with weekday).
- CSM responses in the period (total and breakdowns by service type, office, age
  group, region, sex).

Exports contain **no** visitor names, contact numbers, emails, or CSM comment text.
Spreadsheet-formula prefixes are neutralized. Each export writes an `export` audit
row. Files are named `visitor-summary-<from>-to-<to>.csv` or `.pdf`.

## Administration page (`/admin`)

### Users

- **Create user:** enter username (3–50 characters, lowercase letters/digits/
  underscore after trimming/lowercasing), full name, role (`Front Desk` or
  `Administrator`), and password (8–200 characters). Click **Create user**.
- **Change role:** use the role dropdown on an existing user row.
- **Deactivate / Reactivate:** use the button on the user row. Deactivation takes
  effect on the user's next request because sessions are reloaded from the database.
- You cannot deactivate or demote your own administrator account through the API.
- **Password reset:** the API endpoint `POST /api/admin/users/:id/reset-password`
  accepts `{ "password": "..." }` (8–200 chars) and writes an audit row, but there
  is **no button/form for it in the UI**. Use an API client with an authenticated
  administrator session, or add the UI in a future change.
- There is no self-service password change page.

### Lookups

Tabs are **purposes**, **offices**, and **regions** (age groups are not available
here).

- **Add:** enter a name; for offices also choose `External/Serbisyong Panlabas` or
  `Internal/Serbisyong Panloob`. New offices cannot later change service type.
- **Deactivate / Reactivate:** toggles `active`. Inactive lookups are hidden from
  public form lookups and rejected for new visitor entries; existing records remain.
- Duplicate names return a conflict error. Changes are audited.
- Age groups are seeded and read by the public lookup endpoint but cannot be managed
  through this page or API.

### Legacy CSV import

The import panel and the `/import` link open the **Import legacy logsheet** section.
CSV only, up to 5 MB.

1. Choose type: **Visitors** or **CSM responses**.
2. Choose a `.csv` file and click **Run dry run**. No records are written during a
   dry run.
3. Review counts (Accepted, Rejected, Duplicates, Mapped) and the first 10 preview
   rows. If columns are missing, select the matching CSV column for each missing
   field and click **Re-run dry run with mapping**.
4. Click **Download rejected rows** if there are rejected rows (CSV with row number
   and reason).
5. Click **Confirm import** when ready.
   - For visitor imports, if a previous visitor import exists, you must tick the
     confirmation checkbox acknowledging the date of the previous import before
     confirming.
   - If required fields are still unmapped, confirmation is blocked.
6. On success, a message shows the batch number. `import_batches` stores filename,
   uploader, counts, and status; an `import` audit row is written.

Recognized columns include common Google Sheets/Form headings (date, name, gender,
purpose, purpose of visit, contact number/mobile/phone, age, sex, region, type of
service, office, external/internal office). Email and timestamp columns are ignored.
Legacy visitor purposes that do not match an active purpose are stored as `Others`
with the original text as description and counted as mapped. CSM import maps the
survey fields excluding comments; comments are not imported by this tool.

### Audit log

- Dropdown filters by action: all, `create`, `edit`, `void`, `import`, `export`.
- The table shows when, user (or "Public"), action, entity, and JSON details for the
  **first 50 rows** (no pagination controls in the UI).
- The API supports more filters (`user`, `from`, `to`, `page`, `pageSize` up to 100)
  and redacts sensitive keys from details; use the API directly for those.

## Role and security notes for administrators

- Create separate accounts for staff; do not share the administrator account.
- Deactivate accounts promptly when staff leave; existing cookies stop working on
  the next request. Changing a password does **not** revoke an already-issued
  session cookie; deactivate/reactivate if immediate revocation is needed.
- Review audit entries after imports, exports, voids, and time corrections.
- Keep demo passwords and `.env` secrets out of production; see
  [`../10_deployment/README.md`](../10_deployment/README.md) and
  [`../08_security_and_privacy/security.md`](../08_security_and_privacy/security.md).
