---
name: focus
description: >
  Reads and updates FOCUS.md — shows today's priorities, auto-archives yesterday's
  items, and lets you set new focus. Run with "/focus" to view, "/focus <items>" to update.
argument-hint: "[optional: new focus items to set for today, or 'archive' to move today→yesterday]"
allowed-tools:
  - Read
  - Edit
  - Bash
---

# /focus — Daily Focus Manager

## Purpose

View and manage daily focus priorities in `~/.claude/FOCUS.md`.

## Execution

### No argument — Show current focus
1. Read `~/.claude/FOCUS.md`
2. Display the **Today** section contents
3. If "Last updated" date is not today, warn: "Focus hasn't been updated today."

### With argument — Update focus
1. Read current FOCUS.md
2. If "Last updated" date is before today:
   - Move current **Today** contents → **Yesterday** (replace existing Yesterday contents)
   - Clear **Today** section
3. Update "Last updated" to today's date
4. Set **Today** → `**Working on:**` followed by the user's items (as bullet list)
5. Show the updated file

### "archive" argument
1. Move **Today** contents → **Yesterday**
2. Clear **Today** section
3. Update the date

## File Location
`~/.claude/FOCUS.md`

If the file doesn't exist yet, create it with this template:
```markdown
# Focus
Last updated: YYYY-MM-DD

## Today
**Working on:**
- 

## Yesterday

## Come Back To

## Blocked On

## Pending Decisions
```

## Rules
- Never delete **Come Back To**, **Blocked On**, or **Pending Decisions** sections
- Always preserve existing content in those sections
- Only modify **Today**, **Yesterday**, and the date line
