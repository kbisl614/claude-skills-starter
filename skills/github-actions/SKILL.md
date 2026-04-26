---
name: github-actions
description: >
  Write GitHub Actions workflows for CI/CD pipelines, secrets management, caching,
  matrix builds, reusable workflows, environment deployments, and artifact handling.
  Use whenever the user mentions github actions, CI/CD, pipeline, .github/workflows,
  github workflow, continuous integration, continuous deployment, deploy workflow,
  github CI, action workflow, automate deploy, run tests on push, github secrets,
  or workflow yaml. If someone needs to automate builds, tests, or deploys, use this skill.
---

## Before Starting
Read `~/.claude/skills/github-actions/LEARNINGS.md` for past lessons.

---

# GitHub Actions

## File Location
All workflows live in `.github/workflows/*.yml`. Each file is one workflow.

## Workflow Structure

```yaml
name: CI                              # displayed in GitHub UI

on:                                   # when to run
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:                               # job ID (used for dependencies)
    runs-on: ubuntu-latest            # runner
    steps:
      - uses: actions/checkout@v4     # always first
      - name: Run tests
        run: npm test
```

---

## Trigger Events

```yaml
on:
  push:
    branches: [main, develop]
    paths: ['src/**', 'package.json']   # only run when these change

  pull_request:
    types: [opened, synchronize, reopened]

  schedule:
    - cron: '0 9 * * 1-5'            # 9am UTC, Mon–Fri

  workflow_dispatch:                  # manual trigger
    inputs:
      environment:
        description: 'Target environment'
        required: true
        type: choice
        options: [staging, production]

  workflow_call:                      # reusable workflow trigger
    inputs:
      environment:
        type: string
        required: true
    secrets:
      deploy-key:
        required: true
```

---

## Secrets

### Adding secrets
1. Repo Settings → Secrets and variables → Actions → New repository secret
2. For environment-scoped: Settings → Environments → [env name] → Add secret

### Using secrets in workflows
```yaml
env:
  DATABASE_URL: ${{ secrets.DATABASE_URL }}

steps:
  - name: Deploy
    env:
      STRIPE_KEY: ${{ secrets.STRIPE_SECRET_KEY }}
    run: ./scripts/deploy.sh
```

**GITHUB_TOKEN** is auto-provided — use it for pushing to the repo, creating releases, commenting on PRs:
```yaml
- name: Create release
  uses: softprops/action-gh-release@v1
  with:
    token: ${{ secrets.GITHUB_TOKEN }}
```

**Never** echo secrets or pass them via command-line arguments — they appear in logs. Pass via environment variables.

---

## Caching

### Node.js — cache `node_modules`
```yaml
- uses: actions/setup-node@v4
  with:
    node-version: '20'
    cache: 'npm'             # built-in cache for npm/yarn/pnpm

# OR manual cache (more control)
- uses: actions/cache@v4
  with:
    path: ~/.npm
    key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}
    restore-keys: |
      ${{ runner.os }}-node-
```

### Python — cache pip
```yaml
- uses: actions/setup-python@v5
  with:
    python-version: '3.11'
    cache: 'pip'
```

### Cache key strategy
- Key = OS + language + **hash of lockfile**
- Cache invalidates automatically when lockfile changes
- `restore-keys` provides fallback to older cache on cache miss

---

## Matrix Builds

Test across multiple versions or OS:

```yaml
jobs:
  test:
    runs-on: ${{ matrix.os }}
    strategy:
      fail-fast: false              # don't cancel all if one fails
      matrix:
        os: [ubuntu-latest, macos-latest]
        node: [18, 20, 22]
        exclude:
          - os: macos-latest
            node: 18               # skip this combination

    steps:
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node }}
```

---

## Common Workflow Patterns

### CI — lint, test, build
```yaml
name: CI

on:
  pull_request:
    branches: [main]

jobs:
  ci:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'

      - run: npm ci
      - run: npm run lint
      - run: npm test
      - run: npm run build
```

### CD — build and deploy
```yaml
name: Deploy

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production          # requires environment protection rules
    concurrency:
      group: production-deploy       # only one deploy at a time
      cancel-in-progress: false      # don't cancel in-progress deploys

    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci && npm run build

      - name: Deploy
        env:
          DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
        run: ./scripts/deploy.sh
```

See `references/workflows.md` for complete CI, CD, and release workflow templates.

---

## Reusable Workflows

Extract repeated workflow logic into a shared file:

```yaml
# .github/workflows/deploy.yml (reusable)
on:
  workflow_call:
    inputs:
      environment:
        type: string
        required: true
    secrets:
      deploy-key:
        required: true

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: ${{ inputs.environment }}
    steps:
      - uses: actions/checkout@v4
      - name: Deploy to ${{ inputs.environment }}
        env:
          DEPLOY_KEY: ${{ secrets.deploy-key }}
        run: ./scripts/deploy.sh ${{ inputs.environment }}
```

```yaml
# .github/workflows/staging.yml (caller)
on:
  push:
    branches: [develop]

jobs:
  deploy-staging:
    uses: ./.github/workflows/deploy.yml
    with:
      environment: staging
    secrets:
      deploy-key: ${{ secrets.STAGING_DEPLOY_KEY }}
```

---

## Artifacts

Share files between jobs or download after a run:

```yaml
jobs:
  build:
    steps:
      - run: npm run build
      - uses: actions/upload-artifact@v4
        with:
          name: build-output
          path: dist/
          retention-days: 7

  deploy:
    needs: build
    steps:
      - uses: actions/download-artifact@v4
        with:
          name: build-output
          path: dist/
```

---

## Expressions and Contexts

```yaml
# Conditional steps
- name: Only on main
  if: github.ref == 'refs/heads/main'

- name: Only on PR
  if: github.event_name == 'pull_request'

- name: Only if previous step succeeded
  if: steps.tests.outcome == 'success'

# Useful context values
${{ github.sha }}               # full commit SHA
${{ github.ref }}               # refs/heads/main
${{ github.event_name }}        # push, pull_request, etc.
${{ github.actor }}             # username who triggered
${{ runner.os }}                # Linux, macOS, Windows
${{ steps.<step-id>.outputs.value }}  # output from a step
```

---

## Common Gotchas

| Issue | Fix |
|-------|-----|
| `git log` only shows 1 commit | Add `fetch-depth: 0` to checkout |
| Can't push to repo | Add `permissions: contents: write` to job |
| Two deploys running simultaneously | Use `concurrency` groups |
| Workflow times out | Add `timeout-minutes: 15` to job |
| Secret shows as `***` in output | Expected — GitHub masks secrets automatically |
| `workflow_dispatch` not showing in UI | Must be on the default branch to appear |

```yaml
# checkout with full history
- uses: actions/checkout@v4
  with:
    fetch-depth: 0

# permissions for pushing
permissions:
  contents: write
  pull-requests: write

# concurrency — cancel stale PR runs, don't cancel deploys
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: ${{ github.ref != 'refs/heads/main' }}
```
