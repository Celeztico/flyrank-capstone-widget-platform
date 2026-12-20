# Lead-Capture Platform

A configurable lead-capture platform with an embeddable website widget. This project is being developed as part of the FlyRank Backend Engineering Internship.

## Project Status

All implementation phases (0–8) are complete. The platform is ready for internship submission review.

See `AGENTS.md` for engineering standards and `BUILDLOG.md` for the honest build record.

## Overview

The platform lets users create and manage lead-capture widgets, embed them on external websites, collect submissions, and review captured leads through an owner dashboard.

## Completed Features

- User authentication and workspace management (JWT-based)
- Create, view, update, and manage widgets
- Embeddable JavaScript widget
- Public widget configuration and lead-submission APIs
- Store and review lead submissions
- Input validation and consistent API errors
- Tenant isolation and security controls
- Geolocation enrichment with provider fallback
- Optional email notifications and webhook delivery (stubbed)
- Background jobs with retries and failure visibility
- Analytics and summary endpoints
- Automated tests and deployment setup

## Tech Stack

- **Language:** Python 3.11+
- **API framework:** FastAPI
- **Database:** PostgreSQL
- **ORM and migrations:** SQLAlchemy and Alembic
- **Local development:** Docker / Docker Compose
- **Testing:** pytest and HTTPX
- **Widget:** Vanilla JavaScript
- **Linting:** ruff
- **Type checking:** mypy

## Project Structure

```
lead-capture-platform/
├── AGENTS.md
├── README.md
├── BUILDLOG.md
├── capstone.yaml
├── EVIDENCE.md
├── docs/
│   ├── architecture.md
│   ├── domain_models.md
│   ├── database_schema.md
│   ├── api_contracts.md
│   ├── widget_contract.md
│   ├── submission_flow.md
│   ├── security_spec.md
│   ├── event_spec.md
│   └── decisions/
├── app/                      # Application code
│   ├── api/v1/               # HTTP routes (public, widgets, dashboard, health)
│   ├── core/                 # Config, database, security, rate limiting
│   ├── middleware/           # CORS, cache, correlation ID, logging
│   ├── models/               # SQLAlchemy models
│   ├── repositories/         # Persistence layer
│   ├── schemas/              # Pydantic schemas
│   └── services/             # Business logic
├── migrations/               # Alembic migrations
├── scripts/                  # Utility scripts (seed, worker)
├── static/widget/v1/         # Embeddable widget JavaScript
├── tests/                    # Automated tests
├── docker-compose.yml        # Local services (db, api, worker)
├── Dockerfile                # Application image
├── .env.example              # Example configuration
├── .gitignore
└── pyproject.toml            # Python project configuration
```

## Getting Started

### Prerequisites

- Python 3.11+
- Docker and Docker Compose (for PostgreSQL and the worker)
- Git

### Installation

```bash
# Clone the repository
git clone <repository-url>
cd lead-capture-platform

# Create virtual environment and install dependencies
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -e ".[dev]"

# Copy environment template
cp .env.example .env
# Edit .env with your settings (at minimum DATABASE_URL and SECRET_KEY)
```

### Configuration

Configuration is managed through environment variables. Copy `.env.example` to `.env` and adjust:

```bash
cp .env.example .env
```

Required variables:
- `DATABASE_URL` — PostgreSQL connection string (e.g., `postgresql+asyncpg://postgres:postgres@localhost:5432/leadcapture`)
- `SECRET_KEY` — JWT signing secret (generate with `openssl rand -hex 32`)
- `JWT_ALGORITHM` — Default `HS256`
- `JWT_EXPIRE_MINUTES` — Default `30`

See `.env.example` for all available options.

### Run Locally (Development)

**Option 1: With Docker Compose (recommended — includes PostgreSQL)**

```bash
# Start all services (PostgreSQL, API, and background worker)
docker compose up -d

# Run database migrations (against the dev database)
alembic upgrade head

# Seed demo data (optional)
python scripts/seed.py

# The API is available at http://localhost:8000
# The background worker processes outbox jobs automatically
```

**Option 2: Without Docker (if you have PostgreSQL running locally)**

```bash
# Ensure PostgreSQL is running and DATABASE_URL in .env points to it
alembic upgrade head
python scripts/seed.py

# Start the API server
uvicorn app.main:app --reload --port 8000

# In a separate terminal, start the worker (requires PYTHONPATH)
PYTHONPATH=/app python scripts/worker.py
```

The API will be available at `http://localhost:8000`
- API docs: `http://localhost:8000/docs`
- Health check: `http://localhost:8000/api/v1/health/live`
- Readiness check: `http://localhost:8000/api/v1/health/ready`

### Docker Compose Services

| Service | Container | Purpose |
|---------|-----------|---------|
| `db` | `leadcapture-db` | PostgreSQL 16 database |
| `api` | `leadcapture-api` | FastAPI application (port 8000) |
| `worker` | `leadcapture-worker` | Background outbox job processor |

The worker requires `PYTHONPATH=/app` to import the `app` package when running `python scripts/worker.py`. This is set in `docker-compose.yml`.

## API Endpoints

### Authenticated Owner API (`/api/v1`)

All endpoints require `Authorization: Bearer <token>` JWT.

- `POST /api/v1/widgets` — Create widget
- `GET /api/v1/widgets` — List workspace widgets
- `GET /api/v1/widgets/{widget_id}` — Get one widget
- `PATCH /api/v1/widgets/{widget_id}` — Update widget
- `DELETE /api/v1/widgets/{widget_id}` — Delete widget
- `GET /api/v1/widgets/{widget_id}/embed` — Embed snippet
- `GET /api/v1/widgets/{widget_id}/submissions` — Widget submissions
- `GET /api/v1/submissions` — Workspace submissions
- `GET /api/v1/analytics/summary` — Workspace analytics

### Public Widget API (`/public/v1`)

No authentication required.

- `GET /public/v1/widgets/{public_id}/config` — Widget config (with ETag/cache headers)
- `POST /public/v1/widgets/{public_id}/submissions` — Lead submission

### Widget Asset

- `GET /widget/v1/widget.js` — Embeddable widget JavaScript

### Health

- `GET /api/v1/health/live` — Liveness probe
- `GET /api/v1/health/ready` — Readiness probe (DB check)

## Authentication

Authentication uses JWT (HS256) bearer tokens. There is **no public registration or login endpoint**; tokens are generated server-side for testing via `app.core.security.create_access_token`. Every widget/dashboard request is scoped to the authenticated user's workspace, and cross-workspace access returns `404` (not `403`) to avoid leaking resource existence.

## CORS Configuration

Two path-scoped CORS policies are used:

- **Management API (`/api`)**: `ALLOWED_ORIGINS` with full methods (GET, POST, PATCH, DELETE, OPTIONS)
- **Public widget endpoints (`/public`, `/widget`)**: `ALLOWED_WIDGET_ORIGINS` with GET/OPTIONS only (plus POST preflight for submissions)

The public widget policy permits the `Idempotency-Key` header for idempotent submission retries.

## Background Worker

The worker processes outbox jobs (geolocation enrichment, email notifications, webhook delivery) using `FOR UPDATE SKIP LOCKED` for safe concurrent claiming. Failed jobs are retried with exponential backoff (5s, 15s, 45s, 120s, 300s) and dead-lettered after 5 attempts. Stale locks from crashed workers are recovered after 300 seconds.

## Public Widget Integration

1. Create a widget via the authenticated API
2. Get the embed snippet from `GET /api/v1/widgets/{widget_id}/embed`
3. Place the snippet on your external website
4. The widget loads `/widget/v1/widget.js` from your API host
5. Visitors submit leads via `POST /public/v1/widgets/{public_id}/submissions`
6. Submissions appear in the dashboard and analytics

The embed snippet uses `PUBLIC_BASE_URL` (not the request Host header) to construct the script URL.

## Run Tests

```bash
# Run all tests (requires running PostgreSQL)
python -m pytest tests/ -v

# Integration tests only (requires running PostgreSQL)
docker compose up -d
alembic upgrade head
python -m pytest tests/ -v

# Unit tests only (no database required)
python -m pytest tests/unit -v
```

Code quality checks:
```bash
# Linting
ruff check .

# Type checking
mypy app/
```

## Configuration and Secrets

- Never commit real API keys, passwords, tokens, or production credentials.
- Keep `.env` files containing local secrets out of version control.
- Maintain `.env.example` with placeholder values for required settings.
- Validate configuration at application startup where appropriate.

## Known Limitations

- **No public registration/login endpoint**: Tokens are generated server-side for testing only.
- **Email/webhook are stubs**: Always succeed and log-only; no real SMTP/HMAC delivery.
- **In-memory rate limiter**: Single-process only; multi-worker deployments need Redis.
- **Wildcard CORS fallback**: If `ALLOWED_WIDGET_ORIGINS` is empty, the public widget policy falls back to `["*"]`.
- **Offset-based pagination only**: `next_cursor` is always `None`.
- **Expired idempotency records not reclaimed**: Old keys remain until cleaned up by a future sweep job.
- **Geo enrichment failure marks job succeeded**: Deliberate — optional work must not block capture.

## Roadmap

- [x] Initialize the application and development environment (Phase 0)
- [x] Design decisions and documentation alignment (Phase 1)
- [x] Add database persistence and migrations (Phase 2)
- [x] Implement widget management and public submission (Phases 3-5)
- [x] Add validation, security, and reliability controls (Phases 3-6)
- [x] Add asynchronous processing and integrations (Phase 6)
- [x] Add analytics, deployment, and operational checks (Phases 7-8)

## License

_To be decided._
