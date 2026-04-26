# Git Recovery — Detailed Scenarios

## Scenario 1: Lost Commits

### Symptoms
- Recent commits are gone from `git log`
- You ran `git reset --hard` or `git checkout` and lost work

### Recovery
```bash
# Step 1: Find the lost commit
git reflog --oneline -30
# Output example:
# a1b2c3d HEAD@{0}: reset: moving to HEAD~2
# e5f6g7h HEAD@{1}: commit: Add user auth
# i9j0k1l HEAD@{2}: commit: Fix login bug  ← the one you want

# Step 2a: Apply the commit to current branch
git cherry-pick e5f6g7h

# Step 2b: OR reset current branch to that commit
git reset --hard e5f6g7h

# Step 2c: OR create a branch at that point
git checkout -b recovery-branch e5f6g7h
```

### Verify
```bash
git log --oneline -5   # your commit should appear
```

---

## Scenario 2: Detached HEAD

### Symptoms
- `git status` says `HEAD detached at abc1234`
- Commits you make won't be on any branch

### Recovery
```bash
# If you haven't made any commits in detached HEAD:
git checkout main   # or whatever your branch is called

# If you made commits and want to keep them:
git checkout -b my-recovery-branch   # create branch at current HEAD
git checkout main
git merge my-recovery-branch         # or git rebase
```

### Verify
```bash
git branch   # should show you're on a named branch, not detached
```

---

## Scenario 3: Accidental git reset --hard

### Symptoms
- Ran `git reset --hard HEAD~N` and lost N commits
- Working directory changes wiped out

### Recovery
```bash
# ORIG_HEAD — git sets this automatically before a reset
git reset --hard ORIG_HEAD

# If ORIG_HEAD doesn't exist or points to the wrong thing:
git reflog --oneline -10
# Find the SHA before your reset
git reset --hard <SHA-before-reset>
```

### Verify
```bash
git log --oneline -5   # your commits should be back
git status             # working directory should be clean
```

---

## Scenario 4: Committed to Wrong Branch

### Symptoms
- Commits are on `main` but should be on `feature/my-thing`
- Or vice versa

### Recovery
```bash
# Step 1: Note the SHA(s) of the commit(s) to move
git log --oneline -5

# Step 2: Switch to correct branch (create if needed)
git checkout -b feature/my-thing    # create new
# OR
git checkout feature/my-thing       # switch to existing

# Step 3: Cherry-pick the commits onto correct branch
git cherry-pick abc1234
# For multiple commits:
git cherry-pick abc1234 def5678
# For a range:
git cherry-pick abc1234^..def5678

# Step 4: Remove from wrong branch
git checkout main
git reset --hard HEAD~1    # remove 1 commit (adjust N as needed)
# If more than 1 commit:
git reset --hard HEAD~3    # remove last 3 commits
```

### Verify
```bash
git log --oneline -5   # check each branch has the right history
```

---

## Scenario 5: Bad Merge

### Symptoms
- `git merge` resulted in conflicts or wrong code
- The merged state is broken

### Recovery — merge in progress
```bash
git merge --abort    # returns to pre-merge state
```

### Recovery — merge just completed (not pushed)
```bash
git reset --hard ORIG_HEAD    # undo the merge
```

### Recovery — merge was pushed (can't rewrite history)
```bash
# Revert the merge commit (creates a new commit undoing it)
git log --oneline -5    # find the merge commit SHA
git revert -m 1 <merge-commit-SHA>
# -m 1 means "keep mainline parent #1"
git push
```

### Verify
```bash
git log --oneline -5   # check history looks right
```

---

## Scenario 6: Rebase Gone Wrong

### Symptoms
- `git rebase` is mid-way and in a broken state
- Or completed rebase broke history

### Recovery — rebase in progress
```bash
git rebase --abort    # cancels and returns to pre-rebase state
```

### Recovery — interactive rebase (rebase -i) in progress
```bash
git rebase --abort    # same — always works to cancel
```

### Recovery — rebase completed, not yet pushed
```bash
git reset --hard ORIG_HEAD    # undo the rebase
# If ORIG_HEAD is wrong:
git reflog --oneline -15
git reset --hard <SHA-before-rebase>
```

### Recovery — rebase pushed (force-pushed remote)
This is the hard case. If others have pulled:
```bash
# Option 1: Force reset their local copy
git fetch --all
git reset --hard origin/main

# Option 2: Revert the problematic commits
git revert <bad-commit-SHA>
```

### Verify
```bash
git log --oneline -10   # check expected history
```

---

## Scenario 7: Deleted Branch

### Symptoms
- Ran `git branch -d` or `git branch -D` and deleted a branch
- Can't find it anymore

### Recovery
```bash
# Find the last commit on the deleted branch
git reflog --oneline | grep "branch-name"
# OR scan through the full reflog
git reflog --oneline -50

# Recreate the branch at that commit
git checkout -b branch-name <SHA>
```

### Verify
```bash
git log branch-name --oneline -5   # check history is there
```

---

## Scenario 8: Lost Stash

### Symptoms
- Ran `git stash drop` or `git stash pop` that errored
- Stash is gone

### Recovery
```bash
# First try: list remaining stashes
git stash list

# Apply a specific stash
git stash apply stash@{2}

# Find dropped stashes (they become unreachable commits)
git fsck --unreachable | grep commit
# This lists SHAs of unreachable commits — dropped stashes are among them

# Inspect each one:
git log --oneline -1 <SHA>
git show <SHA>

# If it looks like your stash:
git stash apply <SHA>
```

### Verify
```bash
git status   # your stashed changes should appear as modifications
```

---

## Scenario 9: Pushed Secret or Large File

### Symptoms
- Committed and pushed a `.env`, API key, password, or large binary
- Need to remove it from git history

### ⚠️ Coordinate with team — this rewrites history

### Option A: BFG Repo Cleaner (recommended)
```bash
# 1. Make a fresh bare clone
git clone --mirror https://github.com/org/repo.git repo-mirror.git
cd repo-mirror.git

# 2. Run BFG (download from https://rtyley.github.io/bfg-repo-cleaner/)
java -jar bfg.jar --delete-files secret.env

# For a string (like an API key):
java -jar bfg.jar --replace-text passwords.txt  # file with one pattern per line

# 3. Clean up
git reflog expire --expire=now --all
git gc --prune=now --aggressive

# 4. Force push
git push --force
```

### Option B: git filter-repo (modern, built for this)
```bash
pip install git-filter-repo
git filter-repo --path secret.env --invert-paths
git push --force
```

### After removing:
1. **Rotate the secret immediately** — assume it's compromised
2. Add the file to `.gitignore` before next push
3. All collaborators must: `git fetch --all && git reset --hard origin/main`
4. If GitHub: contact support to clear cached views of the old commits

---

## Scenario 10: .git Directory Corruption

### Symptoms
- `fatal: loose object ... is corrupt`
- `error: object file is empty`
- `git status` hangs or crashes

### Recovery — try reflog and reset first
```bash
git fsck --full          # see scope of damage
git reflog --oneline     # see if history is still readable

# If history is accessible and you have a remote:
git fetch --all
git reset --hard origin/main    # WARNING: loses local-only commits
```

### Recovery — clone fresh (most reliable)
```bash
# 1. Save any uncommitted work
cp -r /path/to/broken-repo/src /tmp/src-backup

# 2. Clone fresh
git clone <remote-url> fresh-repo
cd fresh-repo

# 3. Copy your uncommitted work over
cp -r /tmp/src-backup/* src/

# 4. Commit
git add . && git commit -m "Restore local changes"
```

### Prevention
- Push to remote after every meaningful commit
- Corruption is rare — usually caused by disk errors or force-killing git mid-operation
