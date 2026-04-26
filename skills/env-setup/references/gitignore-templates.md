# .gitignore Templates

## Universal — Add to Every Project
```gitignore
# Secrets — NEVER commit these
.env
.env.local
.env.*.local
*.pem
*.key
*.p12
*.pfx
secrets.json
credentials.json

# OS
.DS_Store
.DS_Store?
._*
.Spotlight-V8
.Trashes
ehthumbs.db
Thumbs.db
desktop.ini

# Editor
.vscode/
!.vscode/extensions.json
!.vscode/settings.json.example
.idea/
*.swp
*.swo
*~
```

---

## Node.js / TypeScript
```gitignore
# Dependencies
node_modules/
.npm
.yarn/cache
.yarn/unplugged
.yarn/build-state.yml
.pnp.*

# Build output
dist/
build/
.next/
.nuxt/
out/
.svelte-kit/
.vercel/
.netlify/

# Runtime
*.log
logs/
npm-debug.log*
yarn-debug.log*
yarn-error.log*
pnpm-debug.log*
lerna-debug.log*

# Test
coverage/
.nyc_output/
*.lcov

# TypeScript
*.tsbuildinfo

# Misc
.cache/
.parcel-cache/
.turbo/
```

---

## Python
```gitignore
# Virtual environments
.venv/
venv/
env/
ENV/
.env/

# Bytecode
__pycache__/
*.py[cod]
*$py.class
*.so

# Distribution
dist/
build/
*.egg-info/
*.egg
.eggs/
MANIFEST

# Testing
.pytest_cache/
.coverage
htmlcov/
.tox/
.nox/
coverage.xml

# Type checking
.mypy_cache/
.dmypy.json
.pytype/
.pyre/

# Jupyter
.ipynb_checkpoints
*.ipynb_checkpoints/

# Poetry
# (usually commit poetry.lock — it's intentionally not gitignored)

# pyenv
.python-version
```

---

## Go
```gitignore
# Binaries
*.exe
*.exe~
*.dll
*.so
*.dylib

# Test binary
*.test

# Output
*.out

# Module cache (don't ignore go.sum — commit it)
# vendor/    # uncomment if not using vendor mode
```

---

## Docker Projects
```gitignore
# Docker build context
.dockerignore

# Docker data volumes (if mounted locally)
docker-data/
postgres-data/
redis-data/
```

---

## Full Stack (Node + Docker + Common Tools)
```gitignore
# ─── Secrets ────────────────────────────────────────────
.env
.env.local
.env.*.local
*.pem
*.key

# ─── Node.js ────────────────────────────────────────────
node_modules/
dist/
build/
.next/
out/
*.log
coverage/
.turbo/
.cache/

# ─── Python ─────────────────────────────────────────────
__pycache__/
*.pyc
.venv/
*.egg-info/
.pytest_cache/

# ─── OS ─────────────────────────────────────────────────
.DS_Store
Thumbs.db

# ─── Editor ─────────────────────────────────────────────
.vscode/
.idea/
*.swp

# ─── Docker ─────────────────────────────────────────────
docker-data/

# ─── Testing ────────────────────────────────────────────
coverage/
.nyc_output/
```

---

## Always Check Before First Commit
```bash
# Verify your .gitignore is catching the right files
git check-ignore -v .env          # should output: .gitignore:X:.env  .env
git check-ignore -v node_modules  # should output: .gitignore:X:...

# List what git WILL track (to spot anything sensitive)
git ls-files
```
