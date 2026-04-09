# 10 — Reflog — The Time Machine

> "I lost everything."  
> "Did you check reflog?"  
> "What's reflog?"  
> "Your time machine."

---

## What is Reflog?

Reflog (reference log) is git's internal diary. Every time HEAD moves — commit, checkout, reset, rebase, merge, cherry-pick — git writes it down. It keeps these records for **90 days** by default.

```bash
git reflog
# Output:
abc1234 HEAD@{0}: rebase finished: returning to feat/feature
def5678 HEAD@{1}: rebase: your commit message
ghi9012 HEAD@{2}: rebase: checkout origin/main
jkl3456 HEAD@{3}: checkout: moving from main to feat/feature
mno7890 HEAD@{4}: commit: feat: add something
pqr1234 HEAD@{5}: commit: earlier work
stu5678 HEAD@{6}: pull: Fast-forward
```

Every line is a moment in time you can go back to.

---

## The Basic Recovery Pattern

```bash
# 1. Find where you want to go back to
git reflog

# 2. Recover a specific file from that point
git checkout <hash> -- src/path/to/file.js

# 3. OR recover everything from that point
git reset --hard <hash>

# 4. OR create a safe recovery branch
git checkout -b recovery-branch <hash>
```

---

## Scenario 1 — You Accidentally Reset and Lost Commits

```bash
git reset --hard HEAD~3   # you went back 3 commits and "lost" them
```

Recovery:
```bash
git reflog
# Find the commit hash from BEFORE the reset:
# mno7890 HEAD@{3}: commit: the work you lost

git reset --hard mno7890   # go back to it ✅
```

---

## Scenario 2 — You Deleted a Branch With Unmerged Work

```bash
git branch -D feat/my-feature   # force deleted
```

Recovery:
```bash
git reflog
# Find the last time you were on that branch:
# abc1234 HEAD@{2}: checkout: moving from feat/my-feature to main ← this one

git checkout -b feat/my-feature abc1234   # recreate branch from that point ✅
```

---

## Scenario 3 — Rebase Went Wrong

You rebased and the result looks completely wrong:

```bash
git reflog
# Find the commit BEFORE the rebase started:
# jkl3456 HEAD@{5}: checkout: moving from main to feat/feature ← just before rebase

git reset --hard jkl3456   # go back to before the rebase
git push origin feat/feature --force-with-lease
```

---

## Scenario 4 — You Dropped a Stash

```bash
git stash drop    # dropped by accident
```

Recovery via stash-specific reflog:
```bash
git reflog show stash
# stash@{0}: WIP on feat/feature: abc1234 your last commit

git stash apply abc1234   # reapply it ✅
```

If stash list was fully cleared (`git stash clear`):
```bash
git fsck --no-reflogs | grep commit
# Lists all dangling/unreachable commit objects
# One of them is your stash — try applying each:
git stash apply <hash>
```

---

## Scenario 5 — Recovering From Detached HEAD

You checked out a specific commit and did work, then accidentally checked out a branch and "lost" your work.

```bash
git reflog
# Find the commits you made while detached:
# abc1234 HEAD@{1}: commit: work I did in detached state

# Create a branch from that point:
git checkout -b feat/recovered abc1234   ✅
```

---

## Scenario 6 — Files Overwritten by git pull

```bash
git pull origin main   # files got overwritten
```

```bash
# ORIG_HEAD is set automatically by git pull
git reset --hard ORIG_HEAD   # go back to exactly before the pull ✅
```

---

## Edge Case 1 — Reflog for a Specific Branch (Not Just HEAD)

The main `git reflog` only shows HEAD movements. To see movements for a specific branch:

```bash
git reflog show feat/my-branch
# abc1234 feat/my-branch@{0}: commit: latest
# def5678 feat/my-branch@{1}: rebase finished
# ghi9012 feat/my-branch@{2}: branch: Created from main
```

---

## Edge Case 2 — Reflog Has Expired (90 Days)

By default git keeps reflog for 90 days. After that, entries are pruned during `git gc`.

If reflog has nothing useful and it's been months:
```bash
git fsck --no-reflogs --lost-found
# Writes ALL unreachable objects to .git/lost-found/
# Look through those files for your content
```

---

## Edge Case 3 — Using Reflog to Find a Specific Commit

You remember doing some work but can't find the commit:

```bash
# Search reflog by message keyword
git log --all --oneline | grep "keyword"

# Or check reflog with dates
git reflog --date=iso | head -30
# Shows timestamps for each movement
```

---

## Edge Case 4 — Reset to a Specific Reflog Entry

```bash
git reflog
# abc1234 HEAD@{0}: ...
# def5678 HEAD@{1}: ...
# ghi9012 HEAD@{2}: ...

# Reset to 2 moves ago:
git reset --hard HEAD@{2}

# Same as:
git reset --hard ghi9012
```

---

## Edge Case 5 — Recovering a File That Was Deleted in a Commit

Someone committed a deletion. The file is gone from the current state.

```bash
# Find the last commit that had the file
git log --all --oneline -- src/deleted-file.js
# abc1234 the commit before deletion

# Recover the file from that commit
git checkout abc1234 -- src/deleted-file.js   ✅
```

---

## The Nuclear Option — fsck

When reflog can't find it, `git fsck` searches the entire object store:

```bash
git fsck --no-reflogs
# Finds: dangling commit abc1234
#        dangling blob def5678
#        dangling tree ghi9012

# Dangling commits are often lost stashes or rebased-away commits
# Try to apply each one:
git show abc1234         # see what's in it
git stash apply abc1234  # try applying as stash
git checkout -b test-recovery abc1234  # or check it out as branch
```

---

## Reflog Expires — Don't Wait

Reflog keeps data for **90 days** by default. After that, `git gc` can remove it.

**Don't wait.** If you lost something, check reflog **today**.

---

## Quick Reference

```bash
git reflog                              # full HEAD movement history
git reflog show feat/branch             # reflog for specific branch
git reflog show stash                   # stash history
git reflog --date=iso                   # with timestamps
git reset --hard HEAD@{3}              # go back 3 HEAD movements
git reset --hard <hash>                # go back to specific point
git checkout <hash> -- path/file.js    # recover specific file
git checkout -b recovery <hash>        # create branch from past state
git log --all --oneline -- path/file   # find commits that had a file
git fsck --no-reflogs | grep commit    # find dangling commits
git fsck --no-reflogs --lost-found     # dump all unreachable objects
git stash apply <hash>                 # apply a stash by hash
```
