# 12 — Undo Things — Revert vs Reset vs Checkout

> There are 3 ways to undo in git.  
> They do completely different things.  
> Using the wrong one can destroy your work or your teammates'.

---

## The Three Undo Commands at a Glance

| Command | What it undoes | Rewrites history? | Safe on shared branches? |
|---|---|---|---|
| `git revert` | Creates a NEW commit that undoes a past commit | ❌ No | ✅ Yes |
| `git reset` | Moves HEAD backward, removing commits | ✅ Yes | ❌ No |
| `git checkout` / `git restore` | Discards uncommitted changes in files | N/A | ✅ Yes |

---

## git revert — The Safe Undo

`git revert` doesn't remove a commit. It creates a **new commit** that does the opposite of the target commit. History stays intact — it just gets a new "undo" entry added.

```bash
# Find the commit you want to undo
git log --oneline
# abc1234 feat: bad change
# def5678 feat: good change

# Revert the bad commit
git revert abc1234
# Opens editor for a commit message (default is fine)
# Creates: "Revert 'feat: bad change'"

git push origin main   # no force push needed ✅
```

**When to use revert:**
- On shared/protected branches (main, develop)
- When the bad commit is already merged and others have pulled it
- When you want a clear record that something was undone

---

## git reset — The Powerful Undo

`git reset` moves HEAD backward. It rewrites history. Three modes:

### --soft (safest)
```bash
git reset --soft HEAD~1
# Undoes the last commit
# Files stay STAGED (ready to re-commit)
# Nothing lost
```

Use when: you committed too early and want to re-stage and recommit.

### --mixed (default)
```bash
git reset HEAD~1
# or
git reset --mixed HEAD~1
# Undoes the last commit
# Files go back to UNSTAGED (modified but not staged)
# Nothing lost
```

Use when: you want to uncommit and re-add files selectively.

### --hard (destructive)
```bash
git reset --hard HEAD~1
# Undoes the last commit
# Files are DELETED from working directory
# ⚠️ Uncommitted changes are GONE
```

Use when: you want to completely throw away the last commit AND the changes.

---

## Resetting Multiple Commits

```bash
git reset --soft HEAD~3    # undo last 3 commits, keep files staged
git reset HEAD~3           # undo last 3, files unstaged
git reset --hard HEAD~3    # undo last 3, files gone ⚠️
```

---

## Edge Case 1 — Reset After Wrong git pull

```bash
git pull origin main   # accidentally merged wrong stuff
git reset --hard ORIG_HEAD   # go back to exactly before the pull ✅
```

`ORIG_HEAD` is automatically set by git during pulls and merges.

---

## Edge Case 2 — Undo a Reset --hard (Recovery)

You ran `git reset --hard` and lost commits. They're recoverable via reflog:

```bash
git reflog
# Find the commit hash from before the reset
# abc1234 HEAD@{2}: commit: the work you lost

git reset --hard abc1234   # go back to it ✅
```

Reflog stores this for 90 days. Act fast.

---

## Edge Case 3 — Revert a Merge Commit

Merge commits have two parents. You need to specify which parent is "mainline":

```bash
git log --oneline
# abc1234 Merge branch 'feat/feature' into main  ← merge commit
# def5678 commit on main before merge
# ghi9012 last commit on feat/feature

git revert -m 1 abc1234
# -m 1 means "revert to first parent" (main before the merge)
```

---

## Edge Case 4 — Undo Changes to a Specific File (Not a Commit)

You modified a file and want to throw your changes away — go back to what's committed:

```bash
# Discard changes to one file
git restore src/app.js
# or older syntax:
git checkout -- src/app.js

# Discard ALL uncommitted changes (everything)
git restore .
# or
git checkout -- .
```

⚠️ This is permanent. The changes are gone. No recovery via reflog.

---

## Edge Case 5 — Unstage a File (Undo git add)

You added a file you didn't mean to:

```bash
git restore --staged src/wrong-file.js
# or older syntax:
git reset HEAD src/wrong-file.js

# Unstage everything
git restore --staged .
```

The file stays modified in your working directory — it's just removed from staging.

---

## Edge Case 6 — Revert a Specific File to a Past Commit's Version

```bash
# Go back to how a file looked 3 commits ago
git checkout HEAD~3 -- src/app.js
# or
git restore --source HEAD~3 src/app.js

# Go back to how it looked in a specific commit
git checkout abc1234 -- src/app.js
```

---

## Decision Tree — Which Undo to Use

```
Did you commit yet?
├── No → git restore src/file.js     (discard file changes)
│         git restore --staged file   (unstage)
└── Yes → Is the commit already on a shared/remote branch?
          ├── Yes → git revert <hash>  (safe, creates new commit)
          └── No  → git reset --soft HEAD~  (undo commit, keep files)
                    git reset HEAD~          (undo commit, unstage files)
                    git reset --hard HEAD~   (undo commit + delete files ⚠️)
```

---

## Quick Reference

```bash
git revert <hash>                    # safe undo — creates new commit
git revert -m 1 <merge-hash>        # revert a merge commit
git reset --soft HEAD~1              # undo commit, keep staged
git reset HEAD~1                     # undo commit, unstage files
git reset --hard HEAD~1              # undo commit + delete changes ⚠️
git reset --hard ORIG_HEAD           # undo last pull/merge
git restore src/file.js              # discard uncommitted file changes
git restore --staged src/file.js     # unstage a file
git restore .                        # discard ALL uncommitted changes ⚠️
git checkout <hash> -- src/file.js   # restore file to past version
```
