# QA Admin Portal: Full-Stack TypeScript App (React + Fastify + PostgreSQL)

[![ci](https://github.com/binfengke/qa-admin-portal-automation/actions/workflows/ci.yml/badge.svg)](https://github.com/binfengke/qa-admin-portal-automation/actions/workflows/ci.yml)

A small but complete admin portal, built end to end: a React front end, a Fastify + Prisma API on PostgreSQL, cookie-based JWT auth with role-based access, and a Docker Compose stack that runs the whole thing with one command. It also carries the tests a production team would expect (unit, integration, contract, end-to-end, accessibility and load), wired into CI.

## Full stack at a glance

| Layer | What is in it |
| --- | --- |
| Front end (`apps/web`) | React 19, Vite 6, React Router 7. Login, Users and Projects pages; an `AuthContext` holds the session; a typed API client (`src/api`); admin-only actions are hidden from viewers. |
| API (`apps/api`) | Fastify 5 with zod-validated input. Users and projects CRUD with search, paging and sorting; `requireAuth` and `requireRole("admin")` guards; one shared error format. |
| Auth | JWT in an `httpOnly`, `SameSite=Lax` cookie; bcrypt password hashes; seeded admin and viewer accounts. |
| Data | PostgreSQL through Prisma 6 (`User`, `Project`), with versioned migrations. |
| Contract | OpenAPI file in `contracts/`, checked against the running API in integration tests. |
| Delivery | Docker Compose: Postgres, the API, and Nginx serving the built web app and proxying `/api`. GitHub Actions runs the tests, starts the stack and posts a release report on each PR. |

## Try it

```bash
docker compose up -d --build
```

Open `http://localhost:8080` and sign in as `admin@example.com` / `admin123` (full access) or `viewer@example.com` / `viewer123` (read only) to see role-based access in the UI and the API.

## Quality built in

- Contract testing: explicit OpenAPI contract artifact + provider verification in Vitest for key endpoints
- Layered test strategy: unit tests, API integration tests, provider contract verification, DB validation, Playwright smoke, accessibility smoke, and performance sample
- Realistic QA surface area: cookie auth, RBAC, Dockerized app stack, seeded test users, and CI-ready automation
- Release readiness governance: CI turns Playwright artifacts into a QA Release Cockpit go/no-go report, job summary, PR comment, and downloadable evidence bundle

## What this demonstrates

- End-to-end setup: `docker compose up` → app is usable + tests can run in CI
- API automation: auth, RBAC negative tests, and Zod-based schema assertions
- DB validation: Playwright API flow verifies the persisted Postgres record after user creation
- Contract testing: explicit OpenAPI provider contract verification for key endpoints in Vitest integration tests
- UI automation: stable selectors (`data-testid`), role-based UI visibility checks, and axe-based accessibility smoke
- Release governance: Playwright JSON is evaluated by [QA Release Cockpit](https://github.com/binfengke/qa-release-cockpit) with explicit thresholds in `qarc.config.json`
- Test ergonomics: tagging (`@smoke`), HTML/JSON reports, trace/video on failure (CI)

## Quality Notes (SDET)

- Test pyramid: API unit + integration (Vitest) → E2E smoke (Playwright API + UI)
- CI: `pnpm test:api` → `docker compose up -d --build` → `pnpm test:smoke` → QA Release Cockpit go/no-go report
- Flaky policy: stable locators (`data-testid` / role / label), no hard sleeps, isolate test data (API-based setup when possible)
- Accessibility smoke: Playwright + `@axe-core/playwright` on the main admin list pages
- Performance: JMeter plan `tests/perf/jmeter/admin-portal-api.jmx` (authenticated API read load) + HTML report in `tests/perf/results/html/`
- DB validation (Postgres examples):
  - `SELECT "role","status",COUNT(*) AS cnt FROM "User" GROUP BY 1,2 ORDER BY 1,2;`
  - `SELECT "key",COUNT(*) AS cnt FROM "Project" GROUP BY 1 HAVING COUNT(*)>1;`

## Tech stack

- **API**: Fastify + Prisma + Postgres
- **Web**: React + Vite (served by Nginx in Docker), `/api` reverse-proxied to API
- **Automation**: Playwright (`@playwright/test`) for **API + UI**

## Architecture (high-level)

```mermaid
flowchart TB
  subgraph Compose["Docker Compose"]
    DB[(Postgres)]
    API[Fastify API]
    WEB["Web (React) + Nginx"]
    WEB -->|/api reverse proxy| API
    API --> DB
  end

  subgraph Automation["Automation"]
    Vitest["Vitest<br/>(API unit + integration)"]
    PW["Playwright<br/>(API + UI smoke)"]
    JMeter["JMeter<br/>(perf)"]
  end

  Vitest --> API
  PW --> API
  PW --> WEB
  JMeter --> API
  PW --> Artifacts["Artifacts<br/>playwright-report/ + test-results/"]
```

## Quick start (Docker)

```bash
docker compose up -d --build
```

- Web: `http://localhost:8080` (override with `WEB_HOST_PORT`)
- API: `http://localhost:3000` (override with `API_HOST_PORT`)
- DB: `localhost:5432` (override with `DB_HOST_PORT`)

If you already have ports 3000/8080 in use:

```bash
WEB_HOST_PORT=18080 API_HOST_PORT=13000 docker compose up -d --build
```

If you also need to move Postgres for local DB validation:

```bash
WEB_HOST_PORT=18080 API_HOST_PORT=13000 DB_HOST_PORT=15432 docker compose up -d --build
```

Seeded users:

- `admin@example.com` / `admin123`
- `viewer@example.com` / `viewer123`

## Run tests (local)

Prereqs: Node 20+ and `pnpm` (recommended via corepack).

```bash
corepack enable
corepack pnpm install
docker compose up -d --build
corepack pnpm -F @qa-sample/e2e exec playwright install chromium
corepack pnpm -F @qa-sample/e2e test:smoke
```

API unit + integration tests (Vitest):

```bash
corepack pnpm test:api
```

This includes:

- unit tests for auth guards
- integration tests for auth / RBAC / pagination
- provider contract verification for key API endpoints
- DB validation against the real Postgres record for created users

Accessibility smoke (Playwright UI):

- `tests/e2e/tests/ui/admin.spec.ts`
- Covers `/users` and `/projects`
- Runs axe against the rendered page after the smoke navigation succeeds

## Contract Testing

This repo includes a minimal **provider contract testing** layer for core API endpoints:

- Contract artifact: `contracts/admin-api.openapi.yaml`
- Provider verification: `apps/api/test/integration/contract.auth.test.ts`
- Provider verification: `apps/api/test/integration/contract.me.test.ts`
- Provider verification: `apps/api/test/integration/contract.users.test.ts`

What is verified:

- `POST /auth/login`
- `GET /me`
- `GET /users`

The contract is intentionally small and stable. It locks down:

- response status codes
- required response fields
- field types / enums
- shared error envelope

It does **not** lock down volatile details like JWT contents or the exact cookie string.

If you changed Docker ports via `WEB_HOST_PORT` / `API_HOST_PORT`, set:

- `WEB_BASE_URL` (default `http://localhost:8080`)
- `API_BASE_URL` (default `http://localhost:3000`)
- `DATABASE_URL` (default `postgresql://postgres:postgres@localhost:5432/qa_admin_portal?schema=public`)

Example:

```bash
$env:WEB_BASE_URL="http://localhost:18080"
$env:API_BASE_URL="http://localhost:13000"
corepack pnpm -F @qa-sample/e2e test:smoke
```

## Performance testing (JMeter)

This repo includes a basic JMeter test plan for **authenticated API read load**:

- Test plan: `tests/perf/jmeter/admin-portal-api.jmx`
- Output: `tests/perf/results/`

Run:

```bash
docker compose up -d --build
corepack pnpm perf:jmeter
```

Tune load (examples):

```bash
corepack pnpm perf:jmeter -- -Jthreads=25 -JrampUp=10 -Jduration=120
corepack pnpm perf:jmeter -- -JthinkMs=100
```

Report:

- HTML: `tests/perf/results/html/index.html`
- Raw: `tests/perf/results/results.jtl`

## Key endpoints (API)

- `POST /auth/login` (sets `access_token` cookie)
- `POST /auth/logout`
- `GET /me`
- `GET /users` (auth required; list/search/paging)
- `POST /users` / `PATCH /users/:id` / `DELETE /users/:id` (admin only)
- `GET /projects`
- `POST /projects` / `PATCH /projects/:id` / `DELETE /projects/:id` (admin only)

## Repo structure

```text
apps/api    # Fastify + Prisma API
apps/web    # React UI
contracts   # OpenAPI contract used for provider verification
tests/e2e   # Playwright API + UI tests (one runner)
```

## CI

GitHub Actions workflow: `.github/workflows/ci.yml`

- Builds and starts services via Docker Compose
- Runs API unit + integration tests first, including provider contract verification
- Installs Playwright Chromium
- Runs `pnpm test:smoke` after API verification passes
- Uploads `playwright-report/` and `test-results/` artifacts

## Troubleshooting

- Ports in use: set `WEB_HOST_PORT` / `API_HOST_PORT` before `docker compose up`
- Reset DB: `docker compose down -v` (removes the docker volume)
- HTML report: `corepack pnpm -F @qa-sample/e2e exec playwright show-report`
