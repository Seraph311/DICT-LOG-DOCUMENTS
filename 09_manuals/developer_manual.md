# Developer Manual

The detailed repository setup is maintained in
[`../../se/README.md`](../../se/README.md). This manual summarizes the developer
workflow and points to documentation.

## Prerequisites

- Node.js 20 or newer (tested with v24.21.0) and npm (tested with 11.19.0).
- PostgreSQL 14 or newer (tested with 16.15), with permission to create databases
  for the isolated test run.
- Optional: `pg_dump`/`psql` for backup and schema checks.

## First-time setup

From the source repository root (`se/`):

```bash
npm install
createdb dict_logsheet
cp .env.example .env
# Edit .env: set a random JWT_SECRET (32+ chars) and database connection settings.
npm run migrate
npm run seed
npm run dev
```

Development URLs:

- Front end: `http://localhost:5173`
- API: `http://localhost:4000`
- Health check: `GET http://localhost:4000/api/health`

`npm run dev` uses `concurrently` to start the backend (`node --watch src/server.js`)
and Vite. Vite proxies `/api` to port 4000 (`frontend/vite.config.js`).

`scripts/setup.sh` automates dependency install, `.env` check, migrate, and seed;
on first run it copies `.env.example` and exits so you can edit `.env`.

### Database connection modes

- **TCP:** set `DATABASE_URL=postgresql://user:password@host:5432/dict_logsheet`.
- **Local socket/peer auth:** leave `DATABASE_URL` empty and set
  `DATABASE_SOCKET`, `DATABASE_NAME`, and optionally `DATABASE_USER`.
- `DATABASE_URL` takes precedence when set.

### Environment variables

All variables are listed in `se/.env.example`: `PORT`, `CLIENT_ORIGIN`,
`NODE_ENV`, `TRUST_PROXY`, `JWT_SECRET`, `DATABASE_URL`, `DATABASE_SOCKET`,
`DATABASE_NAME`, `DATABASE_USER`, `SEED_DEMO_PASSWORD`, `API_ORIGIN` (optional for
verification scripts). Never commit `.env`.

### Demo accounts (development seed only)

The seed creates `frontdesk` (front desk) and `admin` (administrator) with password
`SEED_DEMO_PASSWORD` (default `Demo#2026`). The seed refuses to run when
`NODE_ENV=production`. Override the password and use demo accounts only locally.

## Common commands

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start API + front end |
| `npm run dev:backend` / `npm run dev:frontend` | Start one side |
| `npm run build` | Production build into `frontend/dist` |
| `npm run start` | Start API with plain `node` |
| `npm run migrate` | Apply pending migrations with checksum tracking |
| `npm run seed` | Seed synthetic lookups/users/visitor logs/CSM |
| `npm run backup` | Create custom-format PostgreSQL dump in `backups/` |
| `npm test` | Isolated temporary DB + migrations + seed + Vitest/Supertest |
| `npm run verify:forecast` | Hand-computed forecast check (no DB/API) |
| `npm run verify:dashboard` | Dashboard API vs independent SQL (needs running API + seeded DB) |
| `npm run verify:export` | Export access/privacy/audit check (needs running API + seeded DB) |

`API_ORIGIN` overrides the base URL used by dashboard/export verification scripts
(default `http://localhost:${PORT}`). They log in with the demo admin account using
`SEED_DEMO_PASSWORD`.

## Database changes

- Add a new SQL file in `se/database/migrations/` with the next numeric prefix.
- Do not edit an applied migration: the runner checks SHA-256 checksums and fails if
  a recorded file changes.
- Run `npm run migrate`.
- Update `se/database/schema.sql` when the schema changes (it is a reference
  snapshot, not the migration source of truth).
- Keep seed data synthetic.

## Tests and verification

- `npm test` creates a unique temporary database, applies migrations and seed, runs
  `tests/app.test.js` with Vitest, and drops the database.
- Start `npm run dev` (or only backend) against the seeded development database
  before running the dashboard/export verification scripts.
- Current results and the historical 2026-11-25 record are in
  [`../07_testing/test_results.md`](../07_testing/test_results.md).

## Code organization pointers

- API route definitions: `se/backend/src/routes/`; validation in
  `se/backend/src/validation/`; auth middleware in `se/backend/src/middleware/auth.js`.
- Import normalization and CSV parsing: `se/backend/src/import/`.
- Forecast: `se/backend/src/forecast.js`; documented in
  [`../05_technology/forecast_algorithm.md`](../05_technology/forecast_algorithm.md).
- Frontend routes: `se/frontend/src/App.jsx`; pages in `se/frontend/src/pages/`.
- Database schema: [`../04_database/`](../04_database/README.md).
- Known issues are listed in
  [`../12_issues_and_improvements/issues_and_recommendations.md`](../12_issues_and_improvements/issues_and_recommendations.md).

## Troubleshooting

- **Server exits with `FATAL: JWT_SECRET is missing or shorter than 32 characters`**
  — set a strong `JWT_SECRET` in `.env`.
- **`npm test` fails creating a database** — the DB user needs `CREATEDB`/admin
  rights (or adjust local PostgreSQL role); temporary databases from a hard-killed
  test run may need manual cleanup (`DROP DATABASE ... WITH (FORCE)`).
- **`verify:dashboard`/`verify:export` cannot connect or login fails** — start the
  API, run `npm run seed`, and confirm `SEED_DEMO_PASSWORD`/`PORT`/`API_ORIGIN`.
- **Vite chunk-size warning** — non-fatal; build still succeeds.
- **Changes to `.env` not picked up by tests** — `tests/run-tests.js` overrides
  database name and `NODE_ENV`; restart processes after changing `.env`.

## Production

No production server, TLS, Docker, or CI configuration is included. The source
README provides deployment notes only; operational evidence and missing deployment
details are in [`../10_deployment/`](../10_deployment/README.md).
