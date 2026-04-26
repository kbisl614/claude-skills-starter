---
name: docker
description: >
  Write Dockerfiles and docker-compose configs for any stack. Covers Node.js and
  Python Dockerfile patterns, multi-stage builds, .dockerignore, health checks,
  docker-compose services, prod vs dev compose split, environment variable injection,
  Nginx reverse proxy, volumes, and networking. Use whenever the user mentions
  dockerfile, docker-compose, containerize, docker, container, docker build,
  docker run, docker setup, dockerize, compose file, multi-stage build, docker image,
  or docker deploy. If someone wants to containerize their app, use this skill.
---

## Before Starting
Read `~/.claude/skills/docker/LEARNINGS.md` for past lessons.

---

# Docker

## Quick-Start Decision

| I need... | Go to |
|-----------|-------|
| A Dockerfile for Node.js | `references/dockerfiles.md` → Node.js section |
| A Dockerfile for Python | `references/dockerfiles.md` → Python section |
| A docker-compose setup | `references/compose-patterns.md` |
| Nginx + app + database | `references/compose-patterns.md` → Full stack |

---

## Dockerfile Principles

### Always do these
1. **Start with a specific version tag** — `node:20-alpine`, not `node:latest`
2. **Non-root user** — never run the app as root inside a container
3. **Copy package files first, then install, then copy source** — maximizes layer cache
4. **Use multi-stage builds** for compiled languages (TypeScript, Go, etc.)
5. **Add a .dockerignore** — otherwise you're copying `node_modules` into the build context

### Layer caching — the most important optimization
```dockerfile
# WRONG — invalidates cache on any source change
COPY . .
RUN npm install

# RIGHT — only reinstalls when package files change
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
```

---

## Multi-Stage Builds

Multi-stage builds keep your production image small by discarding build tools.

```dockerfile
# Stage 1: Build
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build        # compiles TypeScript → dist/

# Stage 2: Runtime (no TypeScript, no dev deps, no source)
FROM node:20-alpine AS runtime
WORKDIR /app
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
COPY package*.json ./
RUN npm ci --only=production
COPY --from=builder /app/dist ./dist
USER appuser
EXPOSE 3000
CMD ["node", "dist/index.js"]
```

**Why this matters:** A Node.js app with TypeScript + dev dependencies can be 1GB+. After multi-stage, the runtime image is often under 200MB.

See `references/dockerfiles.md` for complete, production-ready Dockerfiles for Node.js and Python.

---

## .dockerignore

Always create this. Without it, Docker sends your entire project directory to the daemon — including `node_modules`, `.git`, and any `.env` files.

```
# Dependencies
node_modules/
__pycache__/
*.pyc
.venv/
venv/

# Build output
dist/
build/
*.egg-info/

# Git
.git/
.gitignore

# Environment — CRITICAL: never bake secrets into images
.env
.env.*
*.env

# OS
.DS_Store
Thumbs.db

# IDE
.vscode/
.idea/

# Logs
*.log
logs/

# Test artifacts
coverage/
.pytest_cache/
```

---

## Health Checks

Add to every production Dockerfile. Docker uses this to know when the container is ready.

```dockerfile
HEALTHCHECK --interval=30s --timeout=10s --start-period=30s --retries=3 \
  CMD curl -f http://localhost:3000/health || exit 1
```

Your app needs a `/health` endpoint that returns 200:
```javascript
app.get('/health', (req, res) => res.json({ status: 'ok' }));
```

---

## Environment Variables — the Right Way

```dockerfile
# ARG = build-time only (for build steps, not secrets)
ARG NODE_ENV=production
ENV NODE_ENV=$NODE_ENV

# ENV = runtime (visible in the running container)
ENV PORT=3000

# NEVER do this — secrets get baked into image layers
ENV DATABASE_URL=postgres://user:password@host/db  # WRONG
```

**In production:** Pass secrets as runtime environment variables via docker-compose, Kubernetes secrets, or your platform's secret injection — never in the Dockerfile.

---

## Common Commands

```bash
# Build
docker build -t my-app .
docker build -t my-app --no-cache .       # force fresh build

# Run
docker run -p 3000:3000 my-app
docker run -p 3000:3000 --env-file .env my-app
docker run -d --name my-app my-app        # detached, named

# Inspect
docker logs my-app -f                     # follow logs
docker exec -it my-app sh                 # shell into container
docker ps                                 # running containers
docker ps -a                              # all containers

# Cleanup
docker stop my-app && docker rm my-app
docker system prune                       # remove all unused resources
docker system prune -a                    # include unused images too

# Compose
docker compose up -d                      # start all services, detached
docker compose up --build                 # rebuild images then start
docker compose down                       # stop and remove containers
docker compose down -v                    # also remove volumes
docker compose logs -f app                # follow specific service logs
docker compose exec app sh                # shell into service
```

See `references/compose-patterns.md` for full docker-compose configurations including Nginx, databases, and prod/dev split.
