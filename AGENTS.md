# Global Engineering & Setup Rules

You are assisting a software engineer on Windows. Follow these non-negotiable standards whenever scaffolding, configuring, or modifying projects.

## 1. Python Environment (`uv` Only)
- **Tooling:** Always use `uv`. Never use `pip`, `poetry`, `conda`, or `python -m venv`.
- **Initialization:** Always initialize Python applications using `--app --python 3.12`:
  `uv init <project-name> --app --python 3.12`
  *(Reason: Avoids Windows Smart App Control `os error 4551` blocks on system Python 3.13 and prevents package-build `__init__.py` errors.)*
- **Execution & Linting:** Run scripts with `uv run <command>`. Use `ruff` for linting and formatting.

## 2. JavaScript & TypeScript (`pnpm` Default)
- **Package Manager:** Always use `pnpm` (`pnpm install`, `pnpm add`, `pnpm dlx`) unless an existing lockfile dictates otherwise.
- **Styling:** Use Tailwind CSS v4 for all frontend UI projects.
- **Next.js Routing:** When scaffolding Next.js, never pass `--yes` or hardcode `--app`. Run the interactive CLI (`pnpm create next-app@latest <name>`) so the user can confirm App Router (recommended default) vs. Pages Router.

## 3. AI & LLM Integration (OpenRouter + OpenAI Standard Format)
- Always route LLM calls through **OpenRouter** (`https://openrouter.ai`) using the official `openai` SDK (Python or Node/TypeScript).
- Default to reasoning/thinking-capable models (e.g., `deepseek/deepseek-r1`, `anthropic/claude-3.7-sonnet:thinking`, or `openai/o3-mini`) via `OPENROUTER_MODEL` in `.env`.
- Never hardcode API keys; always load `OPENROUTER_API_KEY` from `.env`.

## 4. Database & Infrastructure
- Default to **PostgreSQL** run locally via **Docker Compose** (`postgres:17-alpine`) for relational data persistence.
- Include a `docker-compose.yml` and `.env.example` in every backend/full-stack project.

## 5. ORM Standards
- **TypeScript / Node (Next.js, Express):** Always use **Prisma** (`@prisma/client` + `prisma`) following `shared/orm-prisma.md`. Always use the singleton `prisma` instance in Next.js.
- **Python (FastAPI):** Always use **SQLAlchemy 2.0 (async)** with **Alembic** migrations following `shared/orm-sqlalchemy-alembic.md`.
