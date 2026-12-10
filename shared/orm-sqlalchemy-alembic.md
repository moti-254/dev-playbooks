# SQLAlchemy 2.0 (Async) + Alembic Setup (`uv`)

## 1. Install & Initialize Migrations
```powershell
uv add sqlalchemy asyncpg psycopg[binary] alembic pydantic-settings
uv run alembic init -t async alembic
```

## 2. Database Session (`app/database.py`)
```python
import os
from collections.abc import AsyncGenerator

from dotenv import load_dotenv
from sqlalchemy.ext.asyncio import AsyncSession, async_sessionmaker, create_async_engine
from sqlalchemy.orm import DeclarativeBase

load_dotenv()

DATABASE_URL = os.getenv(
    "ASYNC_DATABASE_URL",
    "postgresql+asyncpg://devuser:devpass@localhost:5432/appdb",
)

engine = create_async_engine(DATABASE_URL, echo=False)
AsyncSessionLocal = async_sessionmaker(engine, expire_on_commit=False)


class Base(DeclarativeBase):
    pass


async def get_db() -> AsyncGenerator[AsyncSession, None]:
    async with AsyncSessionLocal() as session:
        yield session
```

## 3. Wire Alembic (`alembic/env.py`)
In `alembic/env.py`, import your `Base` and models, and override the URL from `.env`:
```python
from app.database import DATABASE_URL, Base
from app import models  # noqa: F401 - ensures models are registered

config.set_main_option("sqlalchemy.url", DATABASE_URL)
target_metadata = Base.metadata
```

## 4. Migration Commands
```powershell
# Auto-generate migration from model changes
uv run alembic revision --autogenerate -m "create initial tables"

# Apply migrations to PostgreSQL
uv run alembic upgrade head
```
