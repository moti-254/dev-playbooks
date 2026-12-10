# PostgreSQL + Docker Compose Setup

## 1. `docker-compose.yml`
```yaml
services:
  postgres:
    image: postgres:17-alpine
    container_name: local_postgres
    restart: unless-stopped
    environment:
      POSTGRES_USER: ${POSTGRES_USER:-devuser}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:-devpass}
      POSTGRES_DB: ${POSTGRES_DB:-appdb}
    ports:
      - "${POSTGRES_PORT:-5432}:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER:-devuser} -d ${POSTGRES_DB:-appdb}"]
      interval: 5s
      timeout: 5s
      retries: 5

volumes:
  postgres_data:
```

## 2. Connection Strings (`.env`)
```env
POSTGRES_USER=devuser
POSTGRES_PASSWORD=devpass
POSTGRES_DB=appdb
POSTGRES_PORT=5432

# Standard / Prisma / Express
DATABASE_URL="postgresql://devuser:devpass@localhost:5432/appdb?schema=public"

# Python SQLAlchemy Async
ASYNC_DATABASE_URL="postgresql+asyncpg://devuser:devpass@localhost:5432/appdb"
```

## 3. Lifecycle Commands
```powershell
# Start database in background
docker compose up -d

# Stop database (keeps data)
docker compose down

# Stop and wipe database volume
docker compose down -v
```
