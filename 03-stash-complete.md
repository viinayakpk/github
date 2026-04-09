# 03 — Stash — The Complete Guide

> You have uncommitted files. You need to switch branches. You don't want to commit garbage.  
> OR: you stashed something and now it won't come back cleanly.  
> OR: your sensitive files vanished after a stash pop.  
> All of it is covered here.

---

## What Stash Does

Think of stash as a **temporary drawer** next to your desk.

```
Working directory (messy):
  → modified files, new untracked files, staged files

git stash --include-untracked
  → puts everything in the drawer
  → working directory is now clean
  → you can switch branches, rebase, pull safely

git stash pop
  → takes everything back out
  → your desk is exactly as you left it
```

---

## The Three Versions of Stash

```bash
# Version 1 — Basic (only tracked/modified files — NOT new files)
git stash
# ⚠️ New untracked files stay in working directory

# Version 2 — Include untracked (USE THIS most of the time)
git stash --include-untracked
# ✅ Saves modified AND new untracked files
# ⚠️ Still does NOT save .gitignored files

# Version 3 — Everything including .gitignored files
git stash --all
# ✅ Saves absolutely everything including node_modules, .env, *.pem keys
# ⚠️ Can be slow if ignored folders are large
```

> **Default rule:** Use `git stash --include-untracked` always.  
> Use `git stash --all` only when you have sensitive files in `.gitignore` that you need to protect.

---

## The Basic Stash Workflow

```bash
# 1. Check what you have
git status

# 2. Stash everything
git stash --include-untracked

# 3. Verify it was saved
git stash list
# stash@{0}: WIP on feat/your-branch: abc1234 your last commit ✅

# 4. Confirm working tree is clean
git status
# nothing to commit, working tree clean ✅

# 5. Do what you need — switch branch, rebase, pull
git checkout other-branch
# or
git rebase origin/main

# 6. Come back to your branch
git checkout feat/your-branch

# 7. Restore your files
git stash pop
```

---

## Managing Multiple Stashes

Stash is a stack. Every new stash goes on top.

```bash
git stash list
# stash@{0}: WIP on feat/feature-b: abc  ← newest (top)
# stash@{1}: WIP on feat/feature-a: def
# stash@{2}: WIP on main: ghi            ← oldest (bottom)
```

```bash
git stash show stash@{1}          # see files in a specific stash
git stash show -p stash@{1}       # see actual code diff
git stash pop stash@{1}           # pop a specific one (not just top)
git stash apply stash@{1}         # apply without removing from list
git stash drop stash@{2}          # delete a specific stash
git stash clear                   # delete ALL stashes ⚠️
```

---

## pop vs apply — Which to Use

| Command | What it does | Use when |
|---|---|---|
| `git stash pop` | Restores AND removes from list | You're confident it applies cleanly |
| `git stash apply` | Restores but KEEPS in list | You're unsure — lets you retry safely |

> **When in doubt, use `apply`.** You can always `git stash drop` manually afterward.

---

## Named Stashes

Default names are useless after a week:
```
stash@{0}: WIP on feat/feature: abc1234 some commit
stash@{1}: WIP on feat/feature: abc1234 some commit
```

Name them:
```bash
git stash push -m "lang files half done"
git stash push -m "docker config changes"
git stash push -m "auth feature WIP"
```

Now `git stash list` shows something meaningful:
```
stash@{0}: On feat/feature: auth feature WIP
stash@{1}: On feat/feature: docker config changes
stash@{2}: On main: lang files half done
```

---

## Partial Stash — Stash Only Specific Files

You have 10 modified files but only want to stash 3:

```bash
git stash push src/file1.js src/file2.js frontend/style.css
# Only those 3 go into stash, the other 7 stay in working directory
```

With a name:
```bash
git stash push -m "just the style changes" frontend/style.css frontend/index.html
```

---

## Edge Case 1 — You Stashed a DELETED File

You deleted a file and stashed the deletion.

```bash
rm src/services/OldService.js
git stash --include-untracked
# The deletion is now in the stash
```

When you `git stash pop`, the file gets deleted again.

**To UNDO the deletion after popping:**
```bash
git stash pop                              # file is deleted again
git checkout HEAD -- src/services/OldService.js  # bring it back from git history ✅
```

**Conflict: stash has changes TO a file, but main DELETED that file:**
```bash
git stash pop
# CONFLICT (modify/delete): src/services/OldService.js
# deleted in Updated upstream and modified in Stashed changes

# To KEEP the file (your stash version wins):
git add src/services/OldService.js

# To DELETE it (main's version wins):
git rm src/services/OldService.js

git stash drop  # clean up
```

---

## Edge Case 2 — You Popped the Stash on the Wrong Branch

You switched to the wrong branch and accidentally popped there.

```bash
git checkout feat/feature-b   ← wrong branch
git stash pop                 ← oops
```

Fix:
```bash
# Re-stash from the wrong branch
git stash --include-untracked

# Go to the right branch
git checkout feat/feature-a

# Pop it there
git stash pop  ✅
```

**Prevention:** Always run `git branch` before `git stash pop` to confirm where you are.

---

## Edge Case 3 — Stash Pop Has Conflicts

Conflicts happen when files from your stash overlap with changes that came in during the rebase/merge.

```bash
git stash pop
# CONFLICT (content): src/services/VitalsService.js
# CONFLICT (modify/delete): frontend/lang/en.json
```

**The stash is NOT lost** — git keeps it when pop has conflicts.

```bash
# Fix each conflicted file manually (remove <<<<<<, =======, >>>>>>> markers)
git add src/services/VitalsService.js
git add frontend/lang/en.json

# Drop the stash manually (pop already applied it, just conflicted)
git stash drop

git status  # verify everything looks right
```

---

## Edge Case 4 — Stash Pop Partially Applied

Some files restored cleanly, others had errors.

```bash
git stash pop
# Auto-merging src/services/ReportService.js  ← clean ✅
# CONFLICT: src/services/VitalsService.js     ← conflicted ⚠️
# src/controllers/ReportController.js already exists, no checkout ← skipped
```

**State:**
- `ReportService.js` → restored ✅
- `VitalsService.js` → conflict markers inside ⚠️
- `ReportController.js` → untouched (already existed on disk) ✅

**Fix:**
```bash
# Fix VitalsService.js manually
git add src/services/VitalsService.js
git stash drop  # clean up manually since pop partially ran

# Verify ReportController.js is there
ls src/controllers/ReportController.js  # it's there ✅
```

---

## Edge Case 5 — "Already Exists" Error on Stash Pop

```bash
git stash pop
# src/controllers/ReportController.js already exists, no checkout
# error: could not restore untracked files from stash
```

This means the file already exists on disk. Git refused to overwrite it.

**Your file is safe.** The stash is kept. Just verify and clean up:
```bash
ls src/controllers/ReportController.js  # it's there ✅
git stash drop                          # clean up the stash
git status                              # confirm everything is fine
```

---

## Edge Case 6 — .gitignored Files NOT in Stash (Sensitive Files Missing)

Files listed in `.gitignore` (like `.env`, `*.pem`, `docker/keys`, `secrets/`) are completely invisible to `git stash --include-untracked`.

```bash
git stash --include-untracked
# ⚠️ .env, docker/keys, reporting_private.pem → NOT stashed
# They stay in your working directory during the operation
# But if a rebase or branch switch deletes/overwrites them... they're gone
```

**To include gitignored files in stash:**
```bash
git stash --all   # saves everything including .gitignored
```

**Better approach for sensitive key files:**
```bash
# Before any risky operation, manually back them up:
cp .env ~/.env.backup
cp docker/keys ~/docker-keys.backup
cp docker/dev/secrets/reporting_private.pem ~/reporting_private.pem.backup

# After the operation, restore if needed:
cp ~/.env.backup .env
```

**Finding missing ignored files:**
```bash
find . -name "*.pem" 2>/dev/null
find . -name "password_file" 2>/dev/null
find . -name ".env" 2>/dev/null
```

---

## Edge Case 7 — Two Stashes With Overlapping Files

Both `stash@{0}` and `stash@{1}` contain `src/app.js`. Popping both will conflict.

```bash
git stash pop       # pops stash@{0} — app.js is now version B
git stash pop       # CONFLICT — stash@{1} also has app.js ⚠️
```

Fix after the second pop conflict:
```bash
# Open src/app.js, resolve the conflict markers
git add src/app.js
git stash drop   # drop stash@{1} manually
```

**Prevention:** Before stashing again, check what's already in stash:
```bash
git stash show stash@{0} | grep "app.js"
```

---

## Edge Case 8 — Stash With Staged Files

You ran `git add` before stashing. Here's what happens:

```bash
git add src/app.js           # staged
# src/routes.js is modified but NOT staged

git stash                    # default stash
# app.js → goes into stash (staged)
# routes.js → goes into stash (modified)
# Both are stashed by default
```

**To stash everything EXCEPT your staged files (keep them staged):**
```bash
git stash --keep-index
# Staged files stay staged
# Everything else goes into stash
```

**To stash ONLY the staged files:**
```bash
git stash push --staged
# Only git add'd files go into stash
# Unstaged modified files stay untouched
```

---

## Edge Case 9 — Stash on Detached HEAD

You checked out a specific commit (not a branch) and stashed:

```bash
git checkout abc1234   # detached HEAD
git stash              # stash while detached
```

`git stash list` shows:
```
stash@{0}: WIP on (no branch): abc1234 the commit message
```

This is fine. You can pop this stash on any branch:
```bash
git checkout feat/my-branch
git stash pop   ✅
```

---

## Edge Case 10 — Applying a Stash to a Different Branch

Stash doesn't belong to any branch. You can apply it anywhere:

```bash
# Stashed on feature-a
git checkout feat/feature-a
git stash push -m "some work"

# Apply on feature-b
git checkout feat/feature-b
git stash apply stash@{0}   ✅  # works fine
```

If the files exist on both branches and changes are compatible, it applies cleanly. If not, you get conflicts (see Edge Case 3).

---

## Edge Case 11 — Converting a Stash Into a Proper Branch

Your stash has been sitting for 3 weeks. Promote it to a real branch:

```bash
git stash branch feat/saved-work stash@{0}
# Creates feat/saved-work from the commit the stash was based on
# Applies the stash on that branch
# Drops the stash if successful ✅
```

Now you can work on it properly, push it, open a PR.

---

## Edge Case 12 — Finding Which Stash Contains a Specific File

You have 4 stashes and can't remember which one has `src/app.js`:

```bash
git stash show stash@{0} | grep "app.js"
git stash show stash@{1} | grep "app.js"
git stash show stash@{2} | grep "app.js"

# See the actual code of a file inside a stash
git show stash@{0}:src/app.js
```

---

## Edge Case 13 — Recovering a Dropped Stash

You ran `git stash drop` or `git stash clear` by accident. The stash is gone from the list but still in git's objects.

```bash
# Check stash reflog
git reflog show stash
# stash@{0}: WIP on feat/feature: abc1234 commit message  ← still here

# Reapply it
git stash apply abc1234
```

If `reflog show stash` is empty (stash was fully cleared):
```bash
git fsck --no-reflogs | grep commit
# Lists all dangling commit objects — one of them is your stash
# Try applying them:
git stash apply <hash>
```

---

## Always Check Before Stashing More

```bash
git stash list   # see what's already there before adding more
```

Don't let stashes pile up. Name them. Drop old ones you don't need. A stash you've forgotten about for a month is probably safe to drop.

---

## Quick Reference

```bash
git stash                               # stash tracked files only
git stash --include-untracked           # stash everything except ignored ← use this
git stash --all                         # stash everything including ignored
git stash push -m "name"                # named stash
git stash push src/file1.js src/f2.js  # partial stash — specific files
git stash push --staged                 # stash only staged files
git stash --keep-index                  # stash unstaged, keep staged
git stash list                          # see all stashes
git stash show stash@{0}                # see files in stash
git stash show -p stash@{0}             # see code diff in stash
git show stash@{0}:src/file.js          # see specific file inside stash
git stash pop                           # restore top stash, remove from list
git stash pop stash@{1}                 # pop specific stash
git stash apply stash@{0}               # restore without removing (safer)
git stash drop stash@{0}                # delete specific stash
git stash clear                         # delete ALL stashes ⚠️
git stash branch feat/new stash@{0}     # convert stash to branch
git reflog show stash                   # see stash history for recovery
```
