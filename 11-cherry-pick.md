# 11 — Cherry-Pick — Take Just One Commit

> You made a bug fix on a feature branch.  
> You need that fix on main RIGHT NOW.  
> You don't want to merge the entire feature branch.  
> Cherry-pick is the answer.

---

## What Cherry-Pick Does

Cherry-pick takes a **specific commit** from anywhere in git history and applies it on top of your current branch — without taking any of the commits around it.

```
Branch A:   [M] --- [N] --- [O] --- [P]
                             ↑
                        the fix you need

Branch B:   [X] --- [Y]

After cherry-pick O onto Branch B:
Branch B:   [X] --- [Y] --- [O']   ✅
                             ↑
                    copy of O, new hash, same code
```

---

## Basic Usage

```bash
# Step 1 — Find the commit hash you want
git log --oneline feat/other-branch
# abc1234 the fix you need  ← this one
# def5678 other stuff
# ghi9012 more stuff

# Step 2 — Go to your target branch
git checkout main   # or wherever you want the commit

# Step 3 — Cherry-pick it
git cherry-pick abc1234

# Step 4 — Push
git push origin main
```

---

## Cherry-Picking Multiple Commits

### Separate, non-consecutive commits:
```bash
git cherry-pick abc1234 def5678 ghi9012
# Applies all three in the order you specify
```

### A consecutive range (from oldest to newest):
```bash
git cherry-pick abc1234..ghi9012
# Applies every commit FROM abc1234 UP TO ghi9012
# ⚠️ abc1234 itself is NOT included (exclusive start)
```

### A range INCLUDING the first commit:
```bash
git cherry-pick abc1234^..ghi9012
# The ^ means "include this commit too" (inclusive start)
# Applies abc1234, then everything up to ghi9012
```

---

## When to Use Cherry-Pick

| Situation | Use cherry-pick? |
|---|---|
| Hotfix exists on feature branch, need it on main now | ✅ Yes |
| You committed to the wrong branch | ✅ Yes |
| One useful commit buried in a messy branch | ✅ Yes |
| Need a dependency commit before full PR is ready | ✅ Yes |
| Merging a completed feature | ❌ Use merge or PR |
| Keeping branches in sync long-term | ❌ Use rebase |
| Moving all your work to a new branch | ❌ Use rebase |

---

## Edge Case 1 — Cherry-Pick Gets a Conflict

```bash
git cherry-pick abc1234
# CONFLICT (content): src/app.js
```

Same as any conflict — fix the file, add it, continue:
```bash
# Open src/app.js, resolve conflict markers
git add src/app.js
git cherry-pick --continue   ✅
```

Or cancel entirely and go back to before:
```bash
git cherry-pick --abort   ✅
```

---

## Edge Case 2 — Cherry-Picking Without Committing Yet

You want to apply the changes but inspect or modify them before committing.

```bash
git cherry-pick abc1234 --no-commit
# Changes are applied and staged
# NOT committed yet

# Review
git diff --staged
git status

# Modify if needed, then commit manually:
git commit -m "feat: cherry-picked fix with adjustments"
```

---

## Edge Case 3 — Multiple Commits, Conflict in the Middle

```bash
git cherry-pick abc1234 def5678 ghi9012
# abc1234 applied fine ✅
# def5678 applied fine ✅
# CONFLICT at ghi9012 ⚠️
```

Three options:

```bash
# Option A — Fix and continue
# Resolve conflicted files
git add resolved-file.js
git cherry-pick --continue   # finishes ghi9012 ✅

# Option B — Skip this one commit, continue with rest
git cherry-pick --skip
# ⚠️ ghi9012's changes will be missing from your branch

# Option C — Abort everything (remove all 3)
git cherry-pick --abort   # back to before you started
```

---

## Edge Case 4 — Undo a Cherry-Pick After It Was Committed

**If it was the most recent commit:**
```bash
git reset --hard HEAD~1   # removes it completely
```

**If more commits happened after it:**
```bash
git revert abc1234   # creates a NEW commit that undoes it
# ✅ Safe — doesn't rewrite history, good for shared branches
```

---

## Edge Case 5 — Cherry-Pick From a Remote Branch You Don't Have Locally

```bash
# Fetch first to get the remote commits
git fetch origin

# Cherry-pick by hash (visible after fetch)
git cherry-pick abc1234
```

Or if you need to check the log of a remote branch first:
```bash
git log origin/feat/other-branch --oneline
# Find your hash, then cherry-pick it
```

---

## Edge Case 6 — Accidentally Cherry-Picked to the Wrong Branch

```bash
# You cherry-picked to main but meant feat/hotfix
git cherry-pick abc1234   # wrong branch
```

Fix:
```bash
# Step 1 — Note the applied commit hash
git log --oneline -1
# xyz9999 cherry-picked commit

# Step 2 — Remove from wrong branch
git reset --hard HEAD~1

# Step 3 — Go to right branch and cherry-pick there
git checkout feat/hotfix
git cherry-pick abc1234   ✅
```

---

## Edge Case 7 — Cherry-Picking a Merge Commit

Merge commits have two parents. Git doesn't know which side to diff against.

```bash
git cherry-pick merge_commit_hash
# error: Commit abc1234 is a merge but no -m option was given
```

Fix — specify the mainline parent (almost always 1):
```bash
git cherry-pick -m 1 merge_commit_hash
# -m 1 = treat parent 1 (the branch that was merged INTO) as the base ✅
```

---

## Edge Case 8 — Cherry-Picking a Commit That's Already in Your Branch

If you cherry-pick a commit already present, git may:
- Create a duplicate commit (same code, different hash) if no conflict
- Show a conflict if the code was slightly changed in your branch

Check first:
```bash
git cherry abc1234
# + abc1234  ← "+" means NOT in current branch (safe to cherry-pick)
# - abc1234  ← "-" means ALREADY in current branch (don't bother)
```

---

## Edge Case 9 — Cherry-Pick With Custom Commit Message

```bash
git cherry-pick abc1234 --edit
# Opens your editor to write a custom message before committing ✅
```

Useful when the original commit message doesn't fit the context of the target branch.

---

## Edge Case 10 — Cherry-Picking from a Completely Different Repo

```bash
# Add the other repo as a temporary remote
git remote add other /path/to/other-repo
# or with a URL:
git remote add other https://github.com/user/other-repo.git

# Fetch from it
git fetch other

# Cherry-pick the commit hash
git cherry-pick abc1234

# Clean up when done
git remote remove other
```

---

## Edge Case 11 — Cherry-Pick a File Change, Not the Whole Commit

You want only the changes to ONE specific file from a commit, not the entire commit.

```bash
# Apply the whole commit as unstaged changes
git cherry-pick abc1234 --no-commit

# Unstage everything
git reset HEAD

# Stage only the file you want
git add src/the-file-you-want.js

# Commit just that
git commit -m "feat: take only the relevant part"

# Discard the rest
git checkout -- .
```

---

## Edge Case 12 — Check if a Commit Needs Cherry-Picking

Before cherry-picking, check if the changes are already in your branch:

```bash
git log --oneline | grep "commit message keyword"
git cherry <hash>           # + means not applied, - means already there
git log --all --oneline     # see all commits across all branches
```

---

## Cherry-Pick vs Other Commands — Full Decision Table

| You want to... | Use |
|---|---|
| Copy one specific commit | `git cherry-pick <hash>` |
| Copy several specific commits | `git cherry-pick h1 h2 h3` |
| Copy a range of consecutive commits | `git cherry-pick first^..last` |
| Apply changes without committing | `git cherry-pick --no-commit` |
| Apply with custom message | `git cherry-pick --edit` |
| Copy a merge commit | `git cherry-pick -m 1 <hash>` |
| Bring a whole branch up to date | `git rebase` |
| Combine a completed feature | `git merge` / PR |
| Undo a cherry-pick (shared branch) | `git revert <hash>` |
| Undo a cherry-pick (private branch) | `git reset --hard HEAD~1` |

---

## Quick Reference

```bash
git cherry-pick <hash>                  # single commit
git cherry-pick h1 h2 h3               # multiple specific commits
git cherry-pick first..last             # range (excludes first)
git cherry-pick first^..last            # range (includes first)
git cherry-pick <hash> --no-commit      # apply without committing
git cherry-pick <hash> --edit           # apply with custom message
git cherry-pick -m 1 <merge-hash>       # cherry-pick a merge commit
git cherry-pick --continue              # after resolving conflict
git cherry-pick --skip                  # skip one commit in a range
git cherry-pick --abort                 # cancel everything
git revert <hash>                       # undo safely (new commit)
git reset --hard HEAD~1                 # remove last cherry-pick
git cherry <hash>                       # check if already in branch
```
