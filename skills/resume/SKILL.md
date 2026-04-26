---
name: resume
description: Use when starting a new session to continue previous work. Reads the most recent handoff document, checks git state and tasks, verifies all referenced paths, and surfaces a ready-to-go status before any work begins. Triggers on: "resume", "/resume", "continue where we left off", "what were we working on", "pick up from last session", "catch me up", "what's the state", "start where we left off".
argument-hint: "[optional: project name or specific handoff date like 2026-04-09]"
allowed-tools:
  - Read
  - Bash
  - Glob
  - Grep
---

# Resume

## Overview
Cold-start protocol. Reads the latest handoff, checks git state and Tasks.md, verifies every path, and surfaces a ready-to-go status before any work begins.

**Token discipline:** grep before read. Only read what you need.

---

## Steps

### 1. Find the most recent handoff

```bash
ls -td ~/.claude/handoffs/*/ 2>/dev/null | head -5
```

If an argument was provided (e.g. "2026-04-09" or "my-project"), filter by that.

### 2. Read the handoff fully

Read these 4 files from the folder identified in Step 1:
1. `[folder]/index.md` — cold start + last session summary
2. `[folder]/next-steps.md` — ordered task list
3. `[folder]/progress/current-state.md` — live build state
4. `[folder]/blockers.md` — open blockers

### 3. Extract project keyword

From the handoff filename and title, extract a short keyword (e.g. `my-app`, `api`, `dashboard`). This drives all subsequent searches.

### 4. Check for sibling handoffs (same project, same day)

```bash
ls -td ~/.claude/handoffs/*/ 2>/dev/null | grep "<keyword>"
```

If multiple exist for the same project, note them but do NOT read them — just list the filenames.

### 5. Check git state

Extract the repo path from the handoff. Run:
```bash
git -C <repo-path> status --short 2>&1
git -C <repo-path> log --oneline -3 2>&1
```

Surface any uncommitted changes — these may represent work from a crashed session.

### 6. Check Tasks.md (if it exists)

```bash
grep -i -A1 "<keyword>" ~/.claude/Tasks.md 2>/dev/null | head -20
grep -n "^\- \[ \]" ~/.claude/Tasks.md 2>/dev/null | head -10
```

### 7. Verify paths from handoff

Extract all paths from the handoff (lines with `~/`, `/Users/`, `./`). For each:
```bash
ls <path> 2>&1
```

If missing, search:
```bash
find ~ -name "<filename>" -maxdepth 6 2>/dev/null | head -5
```

### 8. Output status report

Format exactly:

```
## Session Resume — [handoff title] ([X days/hours ago])

**Last session goal:** [one-line from handoff]
**Confirmed Working:** [from progress/what-worked.md]
**Current State:** [from progress/current-state.md — in-progress items]
**Next Action:** [item 1 from next-steps.md — verbatim]
**Blockers:** [from blockers.md, or "None"]

### Git State — [repo path]
[output of git status --short, or "Clean" if nothing]
[last 3 commits oneline]

### Pending Tasks (keyword: [keyword])
[matched tasks from Tasks.md, or "None found"]

### Environment Check
✅ [path] — exists
❌ [path] — NOT FOUND
   └─ Suggested fix: [find result]

### Ready to proceed? (confirm before starting work)
```

### 9. Wait for user confirmation

Do NOT begin any work until the user explicitly says to proceed.

---

## Fallback: No Handoff Found

If no handoff exists:
1. Check current directory git state: `git log --oneline -5`
2. Check for any Tasks.md: `cat ~/.claude/Tasks.md 2>/dev/null | head -30`
3. Report what you can find and note that no handoff was found — session context may be incomplete

---

## When Paths Are Broken

If `find` returns a result:
> "The path `[old]` appears to have moved to `[new]`. Want me to update the reference before we start?"

If nothing found:
> "I couldn't locate `[path]`. It may have been deleted or moved outside the search scope. Should we skip this or investigate further?"
