---
name: handoff
description: >
  Prepares a session handoff folder so the next Claude session starts at
  full intelligence with zero context rot. Creates a timestamped folder in
  ~/.claude/handoffs/ with 12 structured files covering cold start, next steps,
  decisions, blockers, data, tools, progress, and session arc.
  Run before context runs out or when ending a session.
  Triggers on: "handoff", "/handoff", "end session", "prepare handoff", "update handoff", "session end".
argument-hint: "[optional: project name override]"
allowed-tools:
  - Read
  - Edit
  - Write
  - Bash
  - Glob
---

# Handoff — Session State Capture

Creates a per-session folder with 12 specialized files so the next Claude session starts at full intelligence. Run at the end of every session.

## Output Structure

```
~/.claude/handoffs/YYYY-MM-DD_HH-MM_[project-name]/
├── index.md                  ← cold start, summary, git state
├── next-steps.md             ← prioritized numbered list
├── decisions.md              ← key decisions + reasoning
├── blockers.md               ← open blockers only
├── data/
│   ├── ids.md                ← workflow IDs, resource IDs, ephemeral IDs
│   └── env.md                ← env vars needed (keys, not values)
├── tools/
│   ├── mcps.md               ← active MCPs this session + what they did
│   ├── apis.md               ← external APIs called + endpoints
│   └── integrations.md       ← third-party platform references
├── progress/
│   ├── current-state.md      ← live build status
│   ├── what-worked.md        ← confirmed working — do not rebuild
│   └── what-failed.md        ← tried and abandoned — do not retry
└── context/
    └── arc.md                ← session narrative (goal vs actual, pivots)
```

---

## Execution Steps

### Step 1 — Detect project name + output path

```bash
# Try git remote first
git remote get-url origin 2>/dev/null | sed 's/.*\///' | sed 's/\.git//'
# Fall back to pwd basename
basename $(pwd)
```

If an argument was provided (e.g. `/handoff my-project`), use that as the project name.

Output path: `~/.claude/handoffs/YYYY-MM-DD_HH-MM_[project-name]/`

### Step 2 — Read previous handoff (for context)

```bash
ls -td ~/.claude/handoffs/*[project-keyword]*/ 2>/dev/null | head -3
```

If a previous handoff folder exists for this project, read:
- `[folder]/progress/what-worked.md` — don't re-document what's already confirmed
- `[folder]/blockers.md` — carry forward unresolved blockers only

### Step 3 — Read FOCUS.md (if it exists)

```bash
cat ~/.claude/FOCUS.md 2>/dev/null | head -60
```

Use to populate `context/arc.md` — what was planned vs what actually happened.

### Step 4 — Read Tasks.md for next steps (if it exists)

```bash
grep -i -A5 "[project-keyword]" ~/.claude/Tasks.md 2>/dev/null | head -40
grep -n "^\- \[ \]" ~/.claude/Tasks.md 2>/dev/null | head -15
```

### Step 5 — Capture git state

```bash
git status --short 2>/dev/null
git diff --name-only HEAD 2>/dev/null
git log --oneline -5 2>/dev/null
git stash list 2>/dev/null
```

### Step 6 — Detect MCPs

```bash
cat ~/.claude/settings.json 2>/dev/null | grep -A2 '"mcpServers"' | head -30
```

### Step 7 — Create folder + write all 12 files

```bash
mkdir -p ~/.claude/handoffs/YYYY-MM-DD_HH-MM_[project]/data
mkdir -p ~/.claude/handoffs/YYYY-MM-DD_HH-MM_[project]/tools
mkdir -p ~/.claude/handoffs/YYYY-MM-DD_HH-MM_[project]/progress
mkdir -p ~/.claude/handoffs/YYYY-MM-DD_HH-MM_[project]/context
```

Write each file using the templates below. Be specific — not "updated some files" but "updated `app/dashboard/page.tsx` line 42 to fix the auth token injection".

### Step 8 — Confirm

Report the full folder path. Print the Cold Start Protocol from `index.md` as a preview so the user can verify the first task is unambiguous.

---

## File Templates

### index.md

```markdown
# HANDOFF — [project name]
# Folder: ~/.claude/handoffs/YYYY-MM-DD_HH-MM_[project]/
# Written: [full timestamp]
# START HERE. Latest folder: ls -td ~/.claude/handoffs/*/ | head -1

---

## Cold Start Protocol
**Read in this order:**
1. `progress/current-state.md` — what exists and its state
2. `next-steps.md` — ordered task list
3. `blockers.md` — what's in the way

**Verify environment:**
```bash
[relevant check — e.g., git status, node --version, which python]
```

**First task:** [one sentence — file path, line number, what to do — no ambiguity]

---

## Last Session Summary
**Date:** YYYY-MM-DD
**Goal:** [what we set out to do]
**What happened:** [1-2 sentences — honest summary including pivots]

---

## Project Phase
**Current Phase:** [phase name]
**Overall Status:** [on track / blocked / completed phase N]

---

## Git State at Handoff
**Branch:** [branch]
**Uncommitted:** [list or "none"]
**Staged:** [list or "none"]
**Stashes:** [list or "none"]
**Last 5 commits:**
[git log --oneline -5 output]

---

## Context That Would Be Lost
- [specific URLs, IDs, names, env state not captured elsewhere in this folder]
```

---

### next-steps.md

```markdown
# Next Steps — [project]
# Priority order — do not skip. Cross-reference progress/current-state.md before starting any item.
# Move completed items to ## Done — do not delete them.

1. [step — specific file path, what to do, success criteria]
2. [step]
3. [step]

---

## Done (moved here as completed)
- ✅ [step] — completed [YYYY-MM-DD]
```

---

### decisions.md

```markdown
# Decisions — [project]
# These are settled. Do not re-litigate without a strong reason.

## [Decision title] — [YYYY-MM-DD]
**Decision:** [what was decided]
**Why:** [constraint, tradeoff, or requirement driving it]
**Governs:** [what code/area/behavior this applies to]
```

---

### blockers.md

```markdown
# Blockers — [project]
# Current blockers only. Delete when resolved — add a brief resolution note first.

## [Blocker title]
**Blocking:** [what work is stopped]
**Details:** [exact error, missing dep, or required decision]
**Tried:** [what was attempted — prevents duplicate attempts]
**Needs:** [what must happen to unblock]
```

---

### data/ids.md

```markdown
# Ephemeral IDs — [project]
# IDs that change per-session or per-environment. Update each session.

| Name | Value | Where Used | Notes |
|------|-------|------------|-------|
| [Resource Name] | | | |
```

---

### data/env.md

```markdown
# Environment — [project]
# Key names only — never store values here.

## Required Env Vars
- `VAR_NAME` — [purpose] — [where to get the value]

## .env Location
[path]

## Runtime State
[node version / active venv / docker status / anything relevant to reproduce the environment]
```

---

### tools/mcps.md

```markdown
# MCP Servers — [project]
# Which MCPs were active and what they did this session.

| MCP | Used For | Status |
|-----|----------|--------|
| [name] | [what it did] | active / idle / not used |

## Configured (from ~/.claude/settings.json)
[paste grep output here]
```

---

### tools/apis.md

```markdown
# External APIs — [project]

## [API Name]
**Base URL:** [url]
**Auth method:** [API key / OAuth / bearer token]
**Endpoints used this session:** [list]
**Rate limits:** [if relevant]
**Notes:** [any gotchas]
```

---

### tools/integrations.md

```markdown
# Integrations — [project]
# Third-party platform references used this session.

## [Platform Name]
- **Resource:** [name] — ID: [id] — Status: [active / draft]
```

---

### progress/current-state.md

```markdown
# Current State — [project]
# Last updated: [timestamp]

## In Progress
- [ ] [item] — [exact state: "half-written at file:line", "failing on error X"]

## Confirmed Working ✅
- [item] — verified [date] — [how verified]

## Not Started
- [ ] [item]

## Deferred
- [item] — [reason — revisit when X]
```

---

### progress/what-worked.md

```markdown
# What Worked — [project]
# Verified this session. Do NOT rebuild — read this before implementing anything.

## [Feature / Component] — [YYYY-MM-DD]
**What:** [what was built]
**Key approach:** [pattern or technique used]
**Verified by:** [test run / manual check / error resolved]
**Files:** [relevant paths]
```

---

### progress/what-failed.md

```markdown
# What Failed — [project]
# Tried and abandoned. Read before attempting similar approaches.

## [Approach] — [YYYY-MM-DD]
**What we tried:** [description]
**Why it failed:** [root cause]
**Do not retry:** [specific thing to avoid]
**What worked instead:** [if known]
```

---

### context/arc.md

```markdown
# Session Arc — [project]
# Narrative of what happened. Read to understand the shape of the session.

## [YYYY-MM-DD] Session
**Goal:** [what we planned]
**What actually happened:** [honest summary]
**Pivots:** [direction changes and why]
**Time went to:** [where the session energy actually went]
**Left unresolved:** [what's still hanging]
```

---

## Rules for a Good Handoff

- **Cold Start Protocol is mandatory.** The next Claude must know what to read and do in the first 60 seconds.
- **First task must be unambiguous.** Not "continue the dashboard" — "Open `app/dashboard/page.tsx` and implement the leads table component per the spec at line 47 of `docs/spec.md`."
- **Be specific.** "Updated the workflow" is bad. "Fixed XML parsing in workflow node 3 — now uses regex instead of xml2js" is good.
- **Document what failed.** Approaches tried and abandoned belong in `progress/what-failed.md`.
- **Snapshot git state.** What's staged, what's not, any stashes.
- **Remove resolved blockers.** `blockers.md` should only have current blockers.
- **Never summarize away detail.** The whole point is to preserve what compression loses.
