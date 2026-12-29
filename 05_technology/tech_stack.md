# Technology Stack

Versions below are the ranges declared in the repository `package.json` files and
the resolved versions present in the documentation environment on 2026-12-29.
No runtime version is pinned with an `engines` field.

## Runtime and platform

| Component | Declared / recorded | Notes |
| --- | --- | --- |
| Node.js | `v24.21.0` in the documentation environment | ESM (`"type": "module"`); README prerequisite says Node.js 20 or newer |
| npm | `11.19.0` in the documentation environment | npm workspaces root (`frontend`, `backend`) |
| PostgreSQL | `16.15` in the documentation environment | README prerequisite says PostgreSQL 14 or newer |
| Operating system during verification | Linux | Local PostgreSQL socket or TCP URL supported |

## Front end (`se/frontend/package.json`)

| Package | Declared range | Resolved in environment | Purpose |
| --- | --- | --- | --- |
| `react` | `^19.3.1` | `19.3.1` | UI components |
| `react-dom` | `^19.3.1` | `19.3.1` | DOM renderer |
| `react-router-dom` | `^7.18.5` | `7.18.5` | Client-side routing |
| `recharts` | `^3.10.1` | `3.10.1` | Dashboard charts |
| `vite` | `^8.3.8` | `8.3.8` | Dev server and production build |
| `@vitejs/plugin-react` | `^6.3.0` | `6.3.0` | React plugin for Vite |

Vite dev server runs on port `5173` and proxies `/api` to `http://localhost:4000`.
Styling is plain CSS (`frontend/src/styles.css`), with no UI CSS framework.

## Back end (`se/backend/package.json`)

| Package | Declared range | Resolved in environment | Purpose |
| --- | --- | --- | --- |
| `express` | `^5.3.0` | `5.3.0` | HTTP API and routing |
| `pg` | `^8.23.1` | `8.23.1` | PostgreSQL client/pool |
| `zod` | `^4.6.7` | `4.6.7` | Request validation |
| `bcrypt` | `^6.0.0` | `6.0.0` | Password hashing (cost 12) |
| `jsonwebtoken` | `^9.0.3` | `9.0.3` | Session and checkout JWT signing/verification |
| `cookie-parser` | `^1.4.7` | `1.4.7` | Reading the `token` cookie |
| `cors` | `^2.8.6` | `2.8.6` | CORS with credential support for `CLIENT_ORIGIN` |
| `helmet` | `^8.3.0` | `8.3.0` | Security HTTP headers |
| `express-rate-limit` | `^8.7.4` | `8.7.4` | Rate limiting public/login endpoints |
| `multer` | `^2.5.0` | `2.5.0` | In-memory CSV upload handling |
| `pdfkit` | `^0.20.2` | `0.20.2` | PDF summary export |
| `dotenv` | `^18.0.10` | `18.0.10` | Loading root `.env` |
| `supertest` | `^7.3.2` | `7.3.2` | HTTP assertions in tests (dev) |
| `vitest` | `^5.1.0` | `5.1.2` | Test runner (dev) |
| `pdf-parse` | `^2.4.5` | `2.4.5` | Extracting PDF text in export verification (dev) |

Root dev dependency: `concurrently` `^10.0.7` (resolved `10.0.7`) for `npm run dev`.

## Database

- PostgreSQL with plain SQL migrations in `se/database/migrations/` (12 files).
- `schema_migrations` checksum ledger maintained by `backend/scripts/migrate.js`.
- `schema.sql` reference snapshot generated with `pg_dump --schema-only`.
- Seed and test fixtures use synthetic data only.
- Database access is parameterized SQL through the `pg` pool; no ORM.

## Security and middleware configuration

- `helmet()` on all responses.
- CORS allows `config.clientOrigin` (default `http://localhost:5173`) with
  credentials.
- JSON body limit `100kb`.
- JWT session cookie: `httpOnly`, `SameSite=Lax`, `secure` when
  `NODE_ENV=production`, path `/`, 8-hour expiry.
- `JWT_SECRET` must be present and at least 32 characters; `server.js` exits
  otherwise.
- Checkout token: JWT with `visit_id` and `purpose: 'checkout'`, 15-minute expiry.
- `express-rate-limit` windows: login 10/15 min, public visitor 60/15 min, public
  CSM 20/15 min, checkout start 10/15 min. Uses the default in-memory store.

## Development and verification tooling

| Tool / script | Purpose |
| --- | --- |
| `npm run dev` | Concurrent backend and frontend development servers |
| `npm run migrate` | Apply SQL migrations with checksum tracking |
| `npm run seed` | Synthetic development seed (refuses `NODE_ENV=production`) |
| `npm run build` | Vite production build of the frontend |
| `npm run backup` | `pg_dump --format=custom` backup helper |
| `npm test` | Creates temp database, migrates, seeds, runs Vitest/Supertest |
| `npm run verify:forecast` | Hand-computed forecast and MAPE edge-case check |
| `npm run verify:dashboard` | Dashboard API vs independent SQL comparison |
| `npm run verify:export` | Export privacy, access, and audit verification |

## Not present in the stack

- No TypeScript, ORM, Dockerfile, CI workflow, production web server/reverse proxy
  configuration, process manager, or cloud deployment manifest.
- No frontend component/E2E test framework is configured; the Vitest suite exercises
  the API with Supertest.
- No formal observability stack (metrics, tracing, centralized logging).

Return to the [technology index](README.md).
