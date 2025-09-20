AI Travel Assistant — FastAPI Backend
====================================

Overview
--------
- FastAPI backend exposing health and sample endpoints.
- PostgreSQL-ready stack via SQLAlchemy (async) + asyncpg + Alembic.
- Run locally with Uvicorn or in Docker.

Prerequisites
-------------
- Python 3.11 (or 3.10+)
- pip and venv
- Optional: Docker 24+, Docker Desktop

Project Layout
--------------
- `app/main.py` — FastAPI app factory and CORS, `/health` route.
- `app/api/v1/routes.py` — Versioned API router with `/ping`.
- `requirements.txt` — Production/runtime dependencies.
- `requirements.dev.txt` — Development-only tools (tests, lint, types).
- `app/.dev.env` — Local environment variables (not required to run).
- `Dockerfile` — Container image definition.

Local Setup
-----------
- Create venv: `python -m venv .venv`
- Activate venv (macOS/Linux): `source .venv/bin/activate`
- Upgrade pip: `python -m pip install --upgrade pip`
- Install deps (prod only): `pip install -r requirements.txt`
- Or install with dev tools: `pip install -r requirements.txt -r requirements.dev.txt`

Environment Variables
---------------------
- Copy or edit `app/.dev.env` for local values. Example keys:
  - `DATABASE_URL=postgresql+asyncpg://user:pass@localhost:5432/ai_travel`
  - `ALLOWED_ORIGINS=http://localhost:3000`
- For local runs, optionally load with `python-dotenv` or export them in shell.

Run Locally
-----------
- Start dev server: `uvicorn app.main:app --reload --port 8000`
- Open docs: `http://127.0.0.1:8000/docs`
- Health check: `http://127.0.0.1:8000/health`
- Sample API: `http://127.0.0.1:8000/api/v1/ping`

PostgreSQL (Optional, Local)
----------------------------
- Run Postgres via Docker: `docker run --name pg -e POSTGRES_PASSWORD=postgres -e POSTGRES_USER=postgres -e POSTGRES_DB=ai_travel -p 5432:5432 -d postgres:16`
- Set `DATABASE_URL=postgresql+asyncpg://postgres:postgres@localhost:5432/ai_travel` in `app/.dev.env`.
- Alembic (migrations) quickstart:
  - Initialize (once): `alembic init -t async migrations`
  - Configure URL in `alembic.ini` or env var; create revisions and upgrade as needed.

Docker
------
- Build image: `docker build -t ai-travel-api .`
- Run container: `docker run --rm -p 8000:8000 --env-file app/.dev.env ai-travel-api`
- Verify:
  - Health: `http://127.0.0.1:8000/health`
  - Docs: `http://127.0.0.1:8000/docs`

Note on Dockerfile
------------------
- The `Dockerfile` currently contains `COPY pyproject.toml requirements.txt* /app/`.
- If `pyproject.toml` is not present, Docker build may fail. Two options:
  - Create a `pyproject.toml` later (e.g., for tooling), or
  - Update the COPY line to only include requirements files: `COPY requirements.txt* /app/`

Common Dev Tasks
----------------
- Lint: `ruff check .`
- Format: `black .`
- Type check: `mypy app`
- Test: `pytest -q`

Endpoints
---------
- `GET /health` → `{"status":"ok"}`
- `GET /api/v1/ping` → `{"message":"pong"}`

