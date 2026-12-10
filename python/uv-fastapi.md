# FastAPI + PostgreSQL Setup (`uv`)

## 1. Bootstrap Commands
```powershell
uv init my-fastapi-app --app --python 3.12
cd my-fastapi-app
uv add "fastapi[standard]"
uv add sqlalchemy asyncpg "psycopg[binary]" alembic pydantic-settings python-dotenv
uv add --dev ruff pytest httpx
```

## 2. Project Structure
```text
my-fastapi-app/
├── app/
│   ├── __init__.py
│   ├── main.py          # FastAPI app & lifespan
│   ├── config.py        # Pydantic Settings (.env loader)
│   ├── database.py      # SQLAlchemy engine & session
│   ├── models.py        # ORM models
│   └── routers/         # API route modules
├── docker-compose.yml   # Local Postgres (copy from shared/postgres-docker.md)
├── .env
└── pyproject.toml
```

## 3. Run Development Server
```powershell
uv run fastapi dev app/main.py
```
