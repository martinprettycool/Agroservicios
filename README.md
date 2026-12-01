# AgroServicios — Agricultural Operations Management Prototype

**Full-stack prototype for structured agricultural inspection records**, built with Python, FastAPI, PostgreSQL, SQLAlchemy, React, and TypeScript.

> **Project status:** Independent technical prototype and learning project. It is not presented as an official government or institutional system. The repository should be evaluated as a software engineering sample, not as a production-ready regulatory platform.

## The problem

Operational inspections can involve information scattered across spreadsheets: inspection events, locations, controls, samples, field analyses, seizures, and notifications. A relational application can represent these records and their relationships more consistently than a single flat spreadsheet.

The current domain focus is **raw-milk control/inspection records**.

## What is implemented

- A FastAPI backend with relational SQLAlchemy models and Pydantic validation.
- PostgreSQL persistence and Alembic database migrations.
- Endpoints for inspection operations, controls, samples, and related records.
- Geographical relationships for provinces, cantons, and parishes.
- Automated backend tests covering key operational resources.
- A React + TypeScript frontend with an operations list, detail view, and a resumable initial registration workflow.

Some workflows remain limited or under development. See [frontend/README.md](frontend/README.md) for current interface behavior, known limitations, and verification procedures.

## Technology

| Area | Stack |
| --- | --- |
| Backend | Python, FastAPI, Pydantic |
| Database | PostgreSQL, SQLAlchemy, Alembic |
| Frontend | React, TypeScript, Vite |
| Tests | Pytest, FastAPI TestClient |

## Project structure

```text
main.py             # FastAPI application and endpoints
models.py           # SQLAlchemy domain models
dataset.py          # Database session configuration
migrations/         # Alembic migrations
tests/              # Backend tests
frontend/           # React + TypeScript application
docs/               # Domain and design notes
```

## Local development

Use a **local or disposable PostgreSQL database**, never a production or institutional database.

1. Install Python dependencies:

   ```bash
   uv sync
   ```

2. Set `DB_URL` in your local environment to a development PostgreSQL connection string. Keep credentials out of Git.

3. Apply migrations to the development database:

   ```bash
   uv run alembic upgrade head
   ```

4. Start the backend:

   ```bash
   uv run uvicorn main:app --reload
   ```

5. In a separate terminal, start the frontend:

   ```bash
   cd frontend
   npm ci
   npm run dev
   ```

   Configure `VITE_API_URL` if needed (see `frontend/.env.example`). Values prefixed with `VITE_` are public and must not contain secrets.

## Testing

Backend tests require a **disposable PostgreSQL database named `agroservicios_test`**, configured through `TEST_DB_URL`. Do not point the suite at any operational database.

```bash
uv run pytest -q -p no:cacheprovider
```

The frontend also documents build, smoke, and verification steps in [frontend/README.md](frontend/README.md). Documented commands are not a claim that every environment was tested successfully.

## Engineering considerations

- Normalize domain entities instead of copying spreadsheet columns directly.
- Use database constraints for persistent integrity rules.
- Differentiate missing results from negative results.
- Treat conflicting writes and ambiguous outcomes explicitly.
- Document incomplete flows and known concurrency limitations.

For domain context, see [docs/product_context.md](docs/product_context.md). That document contains earlier design notes; the current codebase includes features developed afterward.

## Responsible use

This is a public engineering demonstration. **Do not commit real inspection records, personal data, confidential institutional material, credentials, or third-party assets without permission.** Confirm authorization to publish the project and domain-specific material before promoting the repository commercially.

---

*Portfolio focus: FastAPI · PostgreSQL · SQLAlchemy · Domain Modeling · API Testing · React*
