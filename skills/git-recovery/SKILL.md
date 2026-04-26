---
name: git-recovery
description: >
  Recover from git disasters fast. Covers lost commits, detached HEAD, accidental
  reset, bad merge, rebase gone wrong, deleted branch, stash recovery, pushed secrets,
  and .git corruption. Use whenever the user says lost commit, detached HEAD,
  git disaster, undo git, wrong branch, git recovery, accidental reset, git reflog,
  bad merge, rebase gone wrong, deleted branch, git stash lost, pushed secret,
  git undo, or "how do I get back". If someone sounds panicked about git, use this skill.
---

## Before Starting
Read `~/.claude/skills/git-recovery/LEARNINGS.md` for past lessons.

---

# Git Recovery

**First: don't panic.** Git almost never permanently deletes data. The reflog retains 90 days of history. You can almost always get back to where you were.

## Diagnose First

Run these before anything else:
```bash
git status                    # what state is the repo in right now?
git log --oneline -10         # what does recent history look like?
git reflog --oneline -20      # what have you done recently?
```

Then see `references/scenarios.md` for the specific recovery steps.

---

## Scenario Quick-Reference

| Situation | Go to |
|-----------|-------|
| Lost a commit | [Lost Commits](#lost-commits) |
| Detached HEAD | [Detached HEAD](#detached-head) |
| Did `git reset --hard` by accident | [Accidental Reset](#accidental-reset) |
| Committed to the wrong branch | [Wrong Branch](#wrong-branch) |
| Bad merge | [Bad Merge](#bad-merge) |
| Rebase went sideways | [Rebase Gone Wrong](#rebase-gone-wrong) |
| Deleted a branch | [Deleted Branch](#deleted-branch) |
| Lost a stash | [Stash Recovery](#stash-recovery) |
| Pushed a secret or large file | [Pushed Secret/Large File](#pushed-secretlarge-file) |
| `.git` corruption | [Corruption](#git-corruption) |

---

## Lost Commits

The reflog is your best friend. Every commit you've ever made is there for 90 days.

```bash
git reflog --oneline -30
# Output looks like:
# abc1234 HEAD@{0}: reset: moving to HEAD~1
# def5678 HEAD@{1}: commit: the commit you lost
# ...

# Once you find the SHA:
git checkout def5678           # inspect it in detached HEAD
git cherry-pick def5678        # apply it to current branch
# OR
git reset --hard def5678       # move current branch to that commit
```

**Verify:** `git log --oneline -5` — your commit should be back.

---

## Detached HEAD

You're in detached HEAD when `git status` says `HEAD detached at abc1234`. Your work is safe, you're just not on a branch.

```bash
# If you haven't made commits in detached HEAD:
git checkout main              # just go back to your branch

# If you made commits in detached HEAD and want to keep them:
git checkout -b my-recovery-branch   # creates a branch at current HEAD
git checkout main
git merge my-recovery-branch
```

**Verify:** `git branch` shows you're on a named branch.

---

## Accidental Reset

Just ran `git reset --hard HEAD~1` or similar and lost commits:

```bash
# ORIG_HEAD is set automatically before a reset — use it first
git reset --hard ORIG_HEAD

# If ORIG_HEAD doesn't work, use reflog
git reflog --oneline -10
# find the commit SHA before your reset, then:
git reset --hard <SHA>
```

**Verify:** `git log --oneline -5` shows your commits are back.

---

## Wrong Branch

Committed to `main` when you meant `feature/my-thing`:

```bash
# 1. Note the commit SHA(s) you need to move
git log --oneline -3

# 2. Create/switch to the correct branch
git checkout -b feature/my-thing   # if branch doesn't exist
# OR
git checkout feature/my-thing      # if it exists

# 3. Cherry-pick the commit(s) onto the correct branch
git cherry-pick <SHA>

# 4. Go back to main and remove the accidental commit
git checkout main
git reset --hard HEAD~1            # removes last commit, keeps it safe in reflog
```

**Verify:** `git log --oneline -3` on each branch shows correct history.

---

## Bad Merge

**If merge is still in progress:**
```bash
git merge --abort
```

**If merge just completed (not yet pushed):**
```bash
git reset --hard ORIG_HEAD
```

**If merge was pushed to remote (need to undo publicly):**
```bash
# DON'T reset — revert instead to preserve history
git revert -m 1 <merge-commit-SHA>
git push
```

**Verify:** `git log --oneline -5` shows clean history.

---

## Rebase Gone Wrong

**If rebase is in progress:**
```bash
git rebase --abort    # returns to state before rebase started
```

**If rebase just completed (not yet pushed):**
```bash
git reset --hard ORIG_HEAD
```

**If interactive rebase (rebase -i) went wrong:**
```bash
# During the rebase:
git rebase --abort

# After completing but before pushing:
git reflog --oneline -10    # find HEAD before rebase started
git reset --hard <SHA>
```

**Verify:** `git log --oneline -10` matches what you expected.

---

## Deleted Branch

```bash
# 1. Find the last commit on the deleted branch
git reflog --oneline | grep "branch-name"
# OR scroll through reflog looking for the last commit

# 2. Recreate the branch at that commit
git checkout -b branch-name <SHA>
```

**Verify:** `git log --oneline -5` on the restored branch.

---

## Stash Recovery

**List stashes:**
```bash
git stash list
```

**Apply a stash:**
```bash
git stash pop              # apply most recent, remove from stash list
git stash apply stash@{2}  # apply specific stash, keep in list
```

**Recover a dropped stash** (more work, but usually possible):
```bash
# Find dangling commits (includes dropped stashes)
git fsck --unreachable | grep commit | awk '{print $3}' | xargs git log --oneline

# Once you find the SHA:
git stash apply <SHA>
```

---

## Pushed Secret/Large File

This requires rewriting history — coordinate with your team first.

**Option 1: BFG Repo Cleaner (recommended, faster)**
```bash
# Download BFG from https://rtyley.github.io/bfg-repo-cleaner/
java -jar bfg.jar --delete-files secret.env --no-blob-protection
git reflog expire --expire=now --all
git gc --prune=now --aggressive
git push --force
```

**Option 2: git filter-branch (built-in, slower)**
```bash
git filter-branch --force --index-filter \
  "git rm --cached --ignore-unmatch path/to/secret.env" \
  --prune-empty --tag-name-filter cat -- --all
git push --force
```

**Also do:**
- Rotate the exposed secret immediately — assume it's compromised
- Add the file to `.gitignore` before pushing the cleaned history
- All collaborators must re-clone or do `git fetch --all && git reset --hard origin/main`

---

## .git Corruption

**Symptoms:** "fatal: loose object ... is corrupt", "error: object file is empty"

```bash
# Diagnose
git fsck --full

# Try to repair with a clone
git clone --mirror <remote-url> repo-backup
# Compare your local objects with the backup

# If you have a remote backup:
git fetch --all
git reset --hard origin/main
# This will lose local-only commits — check reflog on backup first

# Last resort: clone fresh
git clone <remote-url> fresh-repo
# Manually copy any uncommitted changes from the broken repo
```

**Prevention:** Push to remote regularly. Corruption is rare but happens with disk errors or force kills during operations.
