# Docker Compose Patterns

## Base: App + Postgres + Redis

```yaml
# docker-compose.yml
services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
      target: runtime
    ports:
      - "${PORT:-3000}:3000"
    env_file:
      - .env
    environment:
      NODE_ENV: production
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    restart: unless-stopped
    networks:
      - app-network

  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: ${POSTGRES_DB:-myapp}
      POSTGRES_USER: ${POSTGRES_USER:-user}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?required}
    volumes:
      - postgres-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER:-user}"]
      interval: 10s
      timeout: 5s
      retries: 5
    restart: unless-stopped
    networks:
      - app-network

  redis:
    image: redis:7-alpine
    volumes:
      - redis-data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5
    restart: unless-stopped
    networks:
      - app-network

volumes:
  postgres-data:
  redis-data:

networks:
  app-network:
    driver: bridge
```

---

## Dev Override (docker-compose.override.yml)

This file is auto-merged with docker-compose.yml when you run `docker compose up`.

```yaml
# docker-compose.override.yml  (development extras)
services:
  app:
    build:
      target: builder       # use builder stage (has dev tools)
    volumes:
      - .:/app              # bind mount for hot reload
      - /app/node_modules   # prevent host node_modules from overwriting
    environment:
      NODE_ENV: development
    command: npm run dev    # override CMD with dev server

  postgres:
    ports:
      - "5432:5432"         # expose to host for DB clients (dev only)

  redis:
    ports:
      - "6379:6379"         # expose to host for inspection (dev only)
```

Usage:
```bash
docker compose up          # uses docker-compose.yml + docker-compose.override.yml (dev)
docker compose -f docker-compose.yml up  # production only (no override)
```

---

## Full Stack: App + Nginx + Postgres + Redis

```yaml
# docker-compose.yml
services:
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/app.conf:ro
      - ./ssl:/etc/nginx/ssl:ro      # SSL certs
    depends_on:
      - app
    restart: unless-stopped
    networks:
      - app-network

  app:
    build: .
    env_file: .env
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    restart: unless-stopped
    networks:
      - app-network
    # No ports exposed — nginx handles all external traffic

  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: myapp
      POSTGRES_USER: user
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?required}
    volumes:
      - postgres-data:/var/lib/postgresql/data
      - ./scripts/init.sql:/docker-entrypoint-initdb.d/init.sql:ro
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U user"]
      interval: 10s
      timeout: 5s
      retries: 5
    restart: unless-stopped
    networks:
      - app-network

  redis:
    image: redis:7-alpine
    command: redis-server --requirepass ${REDIS_PASSWORD:-}
    volumes:
      - redis-data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5
    restart: unless-stopped
    networks:
      - app-network

volumes:
  postgres-data:
  redis-data:

networks:
  app-network:
    driver: bridge
```

---

## Concurrency Control (single replica, zero-downtime)

```yaml
services:
  app:
    # ...
    deploy:
      replicas: 1
      restart_policy:
        condition: on-failure
        delay: 5s
        max_attempts: 3
      update_config:
        order: start-first    # start new container before stopping old
        failure_action: rollback
```

---

## node_modules Volume Trick (avoid host/container conflicts)

```yaml
services:
  app:
    volumes:
      - .:/app                    # bind mount the whole project
      - /app/node_modules         # anonymous volume shadows host node_modules
```

The anonymous volume for `node_modules` prevents the host's `node_modules` (built for macOS) from overwriting the container's `node_modules` (built for Linux).

---

## Environment Variable Priority

From lowest to highest priority in docker compose:
1. Values in the image (ENV in Dockerfile)
2. `docker-compose.yml` `environment` section
3. `env_file` (.env)
4. Shell environment variables at compose invocation time

**Recommendation:** Use `env_file: .env` for all app secrets. Use `environment:` only for non-secret config that overrides defaults.

---

## Common Commands Reference

```bash
# Start / stop
docker compose up -d                    # start all services, detached
docker compose up --build               # rebuild images, then start
docker compose down                     # stop and remove containers
docker compose down -v                  # also remove volumes (⚠️ data loss)
docker compose restart app              # restart single service

# Logs
docker compose logs -f                  # all services, follow
docker compose logs -f app              # single service, follow
docker compose logs --tail=50 app       # last 50 lines

# Execute commands
docker compose exec app sh              # shell into running container
docker compose exec app npm run migrate # run a command in container
docker compose exec postgres psql -U user myapp  # psql prompt

# Build
docker compose build                    # build all
docker compose build app                # build one service
docker compose build --no-cache app     # force full rebuild

# Status
docker compose ps                       # show running services
docker compose top                      # show processes inside containers
```
