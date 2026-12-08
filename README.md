# LedgerLines

A personal finance tracker. Log income, expenses and refunds, see a monthly summary, and see where your money goes by category.

A learning project for backend engineering: how data moves through a web app, data pipelines, CI/CD and security.

![The Overview page in dark mode, showing October's earned, spent and left-over totals, a daily income and spending chart, recent transactions, and spending and income by category](docs/overview.png)

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Local Setup](#local-setup)
- [Environment Variables](#environment-variables)
- [Database](#database)
- [Running the App](#running-the-app)
- [API Overview](#api-overview)
- [Authentication](#authentication)
- [Security Decisions](#security-decisions)
- [Data Models](#data-models)
- [Development Workflow](#development-workflow)
- [Testing](#testing)
- [Deployment](#deployment)
- [Roadmap](#roadmap)
- [Known Limitations](#known-limitations)
- [License](#license)

---

## Overview

LedgerLines lets a user:
- Sign up and log in (JWT access token plus a refresh token in an httpOnly cookie)
- Record transactions as `CREDIT` (income), `DEBIT` (spending) or `REFUND` (money back on a purchase)
- Use built-in categories or create their own
- Pick any month and see its total earned, total spent and net
- See that month's daily or weekly income and spending, and where the money went by category

The backend is **FastAPI** with **PostgreSQL**. The frontend is **React + Tailwind**, built with Vite. It is a solo learning project by a B.Tech CSE student focused on backend development and cybersecurity.

---

## Features

### Current

- **Auth:** signup, login, `/auth/me`, silent refresh, and logout that revokes the refresh token and ends issued access tokens
- **Rate limiting:** signup 2/minute, login 5/minute per IP (slowapi)
- **Transactions:** create, list, get, partial update, delete
  - Amounts stored as `Numeric(10, 2)`, never `float`
  - Each listed transaction gets a per-user sequence number (`seq_number`, from `ROW_NUMBER()`)
- **Categories:** system defaults (Food, Rent, Travel, Utilities, Other) plus custom categories, unique per user ignoring case. Custom categories can be deleted if no transaction uses them.
- **Monthly summary:** total earned, total spent and net for one calendar month in IST (the current month unless `year` and `month` are given) (`Asia/Kolkata`, set by `REPORTING_TIMEZONE` in `core/config.py`), in one SQL query
- **Analytics:** spending by category and income by category, for one IST calendar month or all time, biggest first, with stable ordering for ties, plus a daily or weekly income and spending trend for one IST calendar month
- **Refunds:** a `REFUND` reduces spending in the summary and the category breakdown, and is not counted as income
- **Frontend:** two pages, Overview and Transactions, with a sidebar on desktop and a bottom bar on phones, and one month picker that drives every number. Overview has the month's earned, spent and left-over totals, a daily or weekly income and spending chart, recent rows, and spending and income by category. Transactions groups the month by day, with search, type and category filters. Adding or editing happens in a bottom sheet on phones (with inline category creation) and deleting asks first. Dark first with a light theme, works from 390px wide, and passes an axe-core WCAG 2.1 AA scan. Design: [design/build-plan.md](design/build-plan.md).

### Planned

See [ROADMAP.md](ROADMAP.md). Next up: deployment and CI/CD (Phase 2), then data pipelines (Phase 3): bank statement CSV import and scheduled jobs. Refund linking and a multi-month trend are deferred to "Later".

---

## Tech Stack

### Backend
| Component | Choice |
|---|---|
| Framework | FastAPI |
| Database | PostgreSQL |
| ORM | SQLAlchemy 2.0 |
| Validation | Pydantic v2, pydantic-settings |
| Auth | JWT (`PyJWT`), password hashing (`pwdlib` with `bcrypt==4.3.0`), refresh tokens stored as SHA-256 digests (`hashlib`) |
| Rate limiting | slowapi (in-memory) |
| Migrations | Alembic |
| Server | Uvicorn |

### Frontend
| Component | Choice |
|---|---|
| Framework | React 19 |
| Styling | Tailwind CSS 4 |
| Charts | Recharts |
| Build tool | Vite 8 |

### Planned Hosting
| Layer | Provider |
|---|---|
| Frontend | Vercel |
| Backend | Render |
| Database (production) | Supabase |
| Database (local dev) | Local PostgreSQL |

---

## Project Structure

```
LedgerLines/
├── backend/
│   ├── app/
│   │   ├── main.py                  # App entrypoint, CORS, limiter, routers
│   │   ├── api/routes/
│   │   │   ├── auth.py              # signup, login, me, refresh, logout
│   │   │   ├── transaction.py       # Transaction CRUD + monthly summary
│   │   │   ├── category.py          # List, create, delete categories
│   │   │   └── analytics.py         # Category totals and the trend
│   │   ├── auth/security.py         # Password hashing, JWTs, current user, refresh token checks
│   │   ├── core/
│   │   │   ├── config.py            # Settings from env / .env, production checks
│   │   │   ├── errors.py            # Validation errors without the rejected values
│   │   │   └── limiter.py           # Shared slowapi Limiter
│   │   ├── db/session.py            # Engine, session, get_db
│   │   ├── models/                  # user, transaction, category, refresh_token
│   │   ├── schemas/                 # user, transaction, category, analytics
│   │   └── services/
│   │       ├── analytics.py         # Category aggregation queries
│   │       ├── category.py          # Category access checks
│   │       ├── period.py            # Shared month rules and IST month ranges
│   │       └── transaction.py       # Transaction list with seq_number
│   ├── alembic/versions/            # Migrations
│   ├── tests/                       # pytest suite (conftest, factories, test_*.py)
│   ├── alembic.ini
│   ├── pytest.ini
│   ├── requirements.txt
│   ├── requirements-dev.txt         # requirements.txt + pytest, httpx
│   └── .env.example
├── frontend/
│   ├── src/
│   │   ├── api.js                   # API client, 401 refresh interceptor
│   │   ├── format.js                # Money and IST date formatting
│   │   ├── hooks.js                 # Page hash, theme, count-up and other shared hooks
│   │   ├── index.css                # Design tokens (Tailwind @theme), dark and light
│   │   ├── main.jsx                 # Entry, font imports
│   │   ├── App.jsx                  # Auth gate, page and month state
│   │   └── components/
│   │       ├── Shell.jsx            # Sidebar, top tabs and bottom bar
│   │       ├── AccountMenu.jsx      # Email, theme switch, log out
│   │       ├── MonthPicker.jsx
│   │       ├── OverviewPage.jsx     # Totals, recent rows, category bars
│   │       ├── TrendCard.jsx        # Daily/weekly income and spending chart
│   │       ├── TransactionsPage.jsx # Day groups, search and filters
│   │       ├── TxRow.jsx            # One transaction row (shared)
│   │       ├── TransactionForm.jsx  # Add/edit bottom sheet or dialog
│   │       ├── ConfirmDialog.jsx
│   │       ├── Toast.jsx
│   │       ├── Auth.jsx             # Login and sign up
│   │       └── icons.jsx
│   ├── package.json
│   └── vite.config.js
├── design/                          # Mockups and the frontend build plan
├── docs/                            # README images
├── ROADMAP.md
└── README.md
```

---

## Prerequisites

- **Python:** 3.14, pinned in `.python-version`. Other versions, including 3.15, are untested.
- **Node.js:** `^20.19.0` or `>=22.12.0` (required by Vite 8)
- **PostgreSQL:** 15 or newer (the category index uses `NULLS NOT DISTINCT`). Developed against PostgreSQL 18.
- **Git**
- Commands below are for Windows PowerShell. On macOS or Linux, use `python3.14 -m venv venv` and `source venv/bin/activate` instead of `py -3.14 -m venv venv` and `.\venv\Scripts\Activate.ps1`, `cp` instead of `Copy-Item`, and `/` instead of `\` in paths.

---

## Local Setup

### 1. Clone

```powershell
git clone https://github.com/yughpatel/LedgerLines.git
cd LedgerLines
```

### 2. Backend

```powershell
cd backend
py -3.14 -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

`py -3.14` picks the pinned version explicitly. Plain `python` or `py` may use whatever version is newest on the machine.

### 3. Frontend

```powershell
cd ..\frontend
npm install
```

---

## Environment Variables

Copy the example and fill in real values. `backend/.env` is git-ignored.

```powershell
cd backend
Copy-Item .env.example .env
```

| Variable | Purpose |
|---|---|
| `DATABASE_URL` | PostgreSQL connection string |
| `SECRET_KEY` | Signs access tokens |
| `ALGORITHM` | JWT algorithm, e.g. `HS256` |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | Access token lifetime |
| `REFRESH_TOKEN_SECRET_KEY` | Signs refresh tokens (separate from `SECRET_KEY`) |
| `REFRESH_TOKEN_EXPIRE_DAYS` | Refresh token lifetime |
| `ENVIRONMENT` | Optional: `development` (default), `test` or `production`; anything else fails at startup. `production` makes the refresh cookie `Secure` and refuses to start with secrets under 32 characters, the two secrets equal, or `CORS_ORIGINS` that are `*` or not `https://`. |
| `CORS_ORIGINS` | Optional, comma-separated, defaults to `http://localhost:3000`. Origins allowed to call the API directly from a browser. The frontend's `/api` proxy is same-origin and needs no entry, so production can leave it empty. |
| `REFRESH_COOKIE_PATH` | Optional, defaults to `/api/auth`: the auth routes as the browser sees them through the `/api` proxy. Use `/auth` only if the browser calls the API directly. |

Names are not case sensitive (pydantic-settings default).

---

## Database

### Create the local database

```powershell
psql -U postgres
CREATE DATABASE ledgerlines;
\q
```

### Run migrations

```powershell
cd backend
.\venv\Scripts\Activate.ps1
alembic upgrade head
```

Alembic reads `DATABASE_URL` from settings, not from `alembic.ini`.

### New migration

```powershell
alembic revision --autogenerate -m "describe the change"
alembic upgrade head
```

Review autogenerated migrations before applying. Things autogenerate misses here include enum values and data backfills.

---

## Running the App

### Backend

```powershell
cd backend
.\venv\Scripts\Activate.ps1
uvicorn app.main:app --reload
```

- API: `http://localhost:8000`
- Swagger UI: `http://localhost:8000/docs`
- ReDoc: `http://localhost:8000/redoc`

### Frontend

In a second terminal:

```powershell
cd frontend
npm run dev
```

- App: `http://localhost:3000` (fixed port)
- The app calls the API at `/api`, and the Vite dev server forwards those calls to `http://localhost:8000` without the `/api` prefix, the same way Vercel will in production. So the browser only ever talks to one origin and the refresh cookie (`Path=/api/auth`) is first-party. Set `API_PROXY_TARGET` to forward somewhere else, or `VITE_API_BASE_URL` (see `frontend/.env.example`) to skip the proxy.

---

## API Overview

Protected endpoints need `Authorization: Bearer <access token>`. Full schemas are in `/docs`.

### Auth

| Method | Endpoint | Description |
|---|---|---|
| POST | `/auth/signup` | Create an account (201). 409 if the email exists. Limit 2/minute. |
| POST | `/auth/login` | Returns an access token and sets the `refresh_token` cookie. Limit 5/minute. |
| GET | `/auth/me` | Current user (`id`, `email`) |
| POST | `/auth/refresh` | Rotates the refresh cookie, returns a new access token |
| POST | `/auth/logout` | Revokes the refresh token, ends the user's access tokens and clears the cookie |

### Transactions

| Method | Endpoint | Description |
|---|---|---|
| GET | `/transactions` | List your transactions, newest date first, with `seq_number` |
| POST | `/transactions` | Create (201) |
| GET | `/transactions/summary` | `year`, `month`, `total_earned`, `total_spent`, `net` for one IST calendar month. Query: `year` + `month` (both or neither, default current month, 2020 onward, not in the future). |
| GET | `/transactions/{id}` | Get one (404 if missing or not yours) |
| PUT | `/transactions/{id}` | Partial update |
| DELETE | `/transactions/{id}` | Delete (204) |

### Categories

| Method | Endpoint | Description |
|---|---|---|
| GET | `/categories` | System defaults plus yours, alphabetical |
| POST | `/categories` | Create (201). 409 on a duplicate name, ignoring case. |
| DELETE | `/categories/{id}` | Delete your own category (204). 404 for system defaults or other users' categories, 409 if transactions use it. |

### Analytics

| Method | Endpoint | Description |
|---|---|---|
| GET | `/analytics/spending-by-category` | DEBIT minus REFUND per category. All-time, or one IST calendar month with `year` + `month` (same rules as the summary). All-time leaves out categories at zero or below; one month leaves out only zero, so a refund for an earlier month's purchase shows as a negative total and the categories add up to the summary's `total_spent`. |
| GET | `/analytics/income-by-category` | CREDIT per category. All-time, or one IST calendar month with `year` + `month`. |
| GET | `/analytics/trend` | Income and spending per `day` or `week` for one IST calendar month. Query: `year` + `month` (both or neither, default current month, 2020 onward, not in the future), `bucket` (default `day`). |

The two category endpoints return `category_id`, `category_name` and `total`, sorted by total (desc), then name, then id. `total` is a decimal string such as `"800.00"`.

`/analytics/trend` returns one row per bucket with `start`, `end` (exclusive), `income` and `spending`, oldest first, with `"0.00"` for empty buckets. Weeks start on Monday and are clipped to the month, so the first and last week can be shorter than 7 days. Spending can be negative when refunds outweigh debits in a bucket.

---

## Authentication

- Passwords are hashed with bcrypt (`pwdlib`). Signup requires 8 to 20 characters with an uppercase letter, a digit and a special character.
- **Access token:** JWT signed with `SECRET_KEY`, contains `sub` (user id), `type: "access"` and `ver` (the user's `token_version`), expires after `ACCESS_TOKEN_EXPIRE_MINUTES`. The frontend keeps it in `localStorage` and sends it as a Bearer token.
- **Refresh token:** JWT signed with `REFRESH_TOKEN_SECRET_KEY`, `type: "refresh"`, a random `jti`, expires after `REFRESH_TOKEN_EXPIRE_DAYS`. Only its SHA-256 digest is stored, in `refresh_tokens` (unique, looked up directly by index).
- **Cookie:** `refresh_token`, `httpOnly`, `SameSite=Lax`, `Path=/api/auth` (set by `REFRESH_COOKIE_PATH`; the browser reaches `/auth/*` through the `/api` proxy), `Secure` only when `ENVIRONMENT=production`.
- **Refresh flow:** on a 401, the frontend calls `POST /auth/refresh` once (shared between parallel requests) and retries the request with the new access token. If refresh fails, the user is logged out.
- **Rotation:** each `/auth/refresh` revokes the presented token and sets a new one in the cookie, keeping the original expiry, so a session ends `REFRESH_TOKEN_EXPIRE_DAYS` after login. The row is locked while it's read, so two refreshes of the same token take turns.
- **Reuse detection:** a rotated token presented again more than 10 seconds later means someone else has a copy, so every refresh token of that user is revoked and `token_version` is incremented. Within 10 seconds (two tabs sharing one cookie), it gets an access token and no new cookie, but only while its replacement is still active, so it can't undo a logout. A token revoked by logout just gets a 401.
- **Logout:** marks the stored refresh token as revoked, increments the user's `token_version` and clears the cookie. Every request checks `ver` against `token_version`, so access tokens issued before the logout get a 401 on all devices. Other devices still hold valid refresh tokens, so they get a new access token silently.

---

## Security Decisions

- **404 for both "not found" and "not yours":** transaction and category lookups filter by owner, so other users' ids are not revealed.
- **Category delete uses the database:** the transactions foreign key is `ON DELETE RESTRICT`, and the relationship uses `passive_deletes="all"` so the ORM does not null out `category_id` before Postgres can refuse the delete.
- **SQLSTATE 23001 and 23503:** PostgreSQL 18 raises 23001 for RESTRICT, older versions raise 23503. Both map to 409. Any other integrity error is re-raised as a 500.
- **Rate limiting:** signup and login are limited per client IP with slowapi.
- **Hashed refresh tokens:** the database stores only a SHA-256 digest of each refresh token, and logout revokes it server side. Not bcrypt: the tokens are long and random, so slow hashing adds nothing, and bcrypt only reads the first 72 bytes, which made tokens for the same user collide. A random `jti` keeps two logins in the same second from producing identical tokens.
- **Separate token secrets and a type claim:** refresh and access tokens use different secrets, and `get_current_user` rejects a refresh token used as an access token.
- **Update cannot change ownership:** `PUT /transactions/{id}` drops `id` and `user_id` from the update.
- **Validation errors don't repeat what was sent:** FastAPI's default 422 body includes each rejected value, which for signup and login meant the plaintext password. The app's handler keeps only `type`, `loc` and `msg`, so the client still learns what's wrong.
- **Quiet client logs:** a failed request logs only its method, path and status to the browser console, never the response body.
- **Production checks at startup:** with `ENVIRONMENT=production` the API refuses to start with short or matching secrets, or with CORS origins that are `*` or not `https://`.

---

## Data Models

### User
- `id`, `email` (unique), `hashed_password`, `token_version` (default 0, incremented on logout)
- Has many transactions, categories and refresh tokens

### Transaction
- `id`, `user_id`, `transaction_date` (timezone-aware), `type` (`CREDIT` / `DEBIT` / `REFUND`), `amount` (`Numeric(10, 2)`, positive for all types; enforced by the API schema, not a database constraint), `category_id` (`ON DELETE RESTRICT`), `description`, `created_at`

### Category
- `id`, `name` (max 50), `user_id` (null for system defaults, `ON DELETE CASCADE`)
- Unique on `(user_id, lower(name))` with `NULLS NOT DISTINCT`

### RefreshToken
- `id`, `user_id` (`ON DELETE CASCADE`), `token_hash`, `expires_at`, `created_at`, `revoked`, `replaced_at` and `replaced_by_id` (set on rotation; `replaced_by_id` points at the new row, `ON DELETE SET NULL`)

Planned for expense splitting: `Friend`, `Split`, `SplitParticipant` (see [ROADMAP.md](ROADMAP.md)).

---

## Development Workflow

- **Authorship:** all backend design decisions are mine. Some backend code was written with AI assistance, and every line was reviewed and tested before it was committed.
- **Commit convention:** [Conventional Commits](https://www.conventionalcommits.org/)
  - `feat:` new feature
  - `fix:` bug fix
  - `refactor:` restructuring without behavior change
  - `docs:` documentation only
  - `chore:` tooling, config, dependencies
- Enum values (for example `TransactionType.CREDIT`) are used instead of raw strings in the backend.
- Routes that use the sync SQLAlchemy session are plain `def`, so FastAPI runs them in its threadpool.

---

## Testing

Backend tests use pytest against a real PostgreSQL database (no mocks). They cover:

- **Auth:** signup and login, refresh token storage, rotation and reuse detection, expired token cleanup, and `token_version` logout
- **Money:** the monthly summary, category analytics, the trend endpoint, refunds and IST date bucketing
- **Safety:** ownership between users, settings and production checks, the cookie path and CORS, and validation errors that don't echo input

One-time setup:

```powershell
# As a Postgres superuser (pgAdmin or psql)
CREATE DATABASE ledgerlines_test OWNER ledgerlines_user;
```

```powershell
cd backend
.\venv\Scripts\Activate.ps1
pip install -r requirements-dev.txt
pytest
```

- The suite uses `ledgerlines_test` on the same server as `DATABASE_URL`, or `TEST_DATABASE_URL` if set. It refuses to run against a database whose name doesn't end in `_test`, or one that isn't on localhost.
- Migrations run once per session. Each test runs inside a transaction that is rolled back, so nothing is left behind.
- Tests use fixed dates; "today" is pinned with the `freeze_now` fixture.
- The frontend has no automated tests.

---

## Deployment

Not deployed yet. Phase 2 in [ROADMAP.md](ROADMAP.md) deploys it to learn how a request travels through real hosting and how a CI/CD pipeline ships code:

- Frontend on Vercel, backend on Render, database on Supabase
- The frontend reaches the API through a Vercel rewrite of `/api/*`, so the refresh cookie stays first-party (`*.vercel.app` and `*.onrender.com` are different sites, and a `SameSite=Lax` cookie wouldn't cross between them)
- Before going live: real client IPs for rate limiting behind the proxy, the Vercel rewrite, secrets in each platform's settings, basic monitoring, and deploys that run only after CI passes

---

## Roadmap

Full list with checkboxes in [ROADMAP.md](ROADMAP.md).

0. **Security and stability:** done
1. **Category analytics and graphs:** done
2. **Deployment and CI/CD** (Render + Supabase + Vercel)
3. **Data pipelines** (bank statement CSV import, scheduled jobs)
4. **Expense splitting**
5. **AI analysis** (stretch, deferred)

---

## Known Limitations

- No frontend tests, and no backend tests yet for transaction CRUD or category create/delete
- Not deployed; runs locally only
- Refunds aren't linked to a purchase (accepted on purpose for v1). A refund larger than the purchase isn't caught and can make spending negative, and one filed under a different category than the purchase skews per-category spending
- Expired `refresh_tokens` rows are deleted only when that user logs in again
- The access token is stored in `localStorage`, so an XSS bug could read it
- Rate limits cover only signup and login, are in-memory and are per process
- All dates are bucketed in one fixed timezone (`Asia/Kolkata`), not per user
- One account per user, so there is no "amount cannot exceed balance" check

---

## License

No license yet, so all rights are reserved for now.
