# 04 — Conflicts — Don't Panic

> A merge conflict is not Git breaking.  
> It's Git saying: "I found two different versions of the same thing and I need a human to decide."  
> That human is you. Here's how.

---

## What a Conflict Looks Like

Open any conflicted file. You'll see:

```javascript
<<<<<<< HEAD
// This is what's in the branch you're rebasing onto (main)
const port = 3000;
=======
// This is YOUR change from your branch
const port = process.env.PORT || 3000;
>>>>>>> abc1234 (your commit message)
```

Git is saying: both versions changed this section. Which one wins?

**You decide by:**
1. Editing the file — keep what you want, delete what you don't
2. Removing ALL the markers (`<<<<<<<`, `=======`, `>>>>>>>`)
3. Saving the file
4. `git add` the file to mark it resolved

---

## Resolving a Conflict Step by Step

```bash
# Step 1 — See which files have conflicts
git status
# "both modified: src/app.js"
# "deleted by us: frontend/lang/en.json"

# Step 2 — Open each conflicted file in editor
# Find and resolve all markers

# Step 3 — Stage each resolved file
git add src/app.js

# Step 4 — Continue whatever operation caused the conflict
git rebase --continue      # if rebasing
git merge --continue       # if merging
git cherry-pick --continue # if cherry-picking
# (stash pop has no --continue — see Edge Case 3 below)
```

---

## The Three Choices When Resolving

```bash
# Choice 1 — Keep YOUR version entirely
git checkout --ours src/app.js
git add src/app.js

# Choice 2 — Keep THEIR version (from main) entirely
git checkout --theirs src/app.js
git add src/app.js

# Choice 3 — Manually combine both (edit the file yourself)
# Open file, remove markers, keep what you want from each side
git add src/app.js
```

---

## Aborting — The Safe Exit

If conflicts are too complex, confusing, or you just want to start over:

```bash
git rebase --abort      # cancels rebase, goes back to before you started
git merge --abort       # cancels merge
git cherry-pick --abort # cancels cherry-pick
```

This is always safe. Nothing is lost. Everything goes back to exactly as it was.

---

## Edge Case 1 — Multiple Conflicts, Multiple Stops During Rebase

Rebase stops once per conflicted commit. You may need to resolve and continue several times.

```bash
git rebase origin/main

# Stop 1 — commit E has a conflict
# fix src/app.js
git add src/app.js
git rebase --continue

# Stop 2 — commit F has a conflict
# fix src/routes.js
git add src/routes.js
git rebase --continue

# Successfully rebased ✅
```

Stay patient. Each `--continue` moves to the next commit.

---

## Edge Case 2 — Conflict During Stash Pop (No --continue)

Stash pop conflicts are different — there's no `--continue`. You just resolve and drop.

```bash
git stash pop
# CONFLICT (content): src/services/VitalsService.js
# CONFLICT (modify/delete): frontend/lang/en.json

# Fix each file manually
# For modify/delete conflicts — decide: keep or delete?

# To KEEP a file that "deleted by us":
git add frontend/lang/en.json

# To DELETE a file that "modified in stash":
git rm frontend/lang/en.json

# After all conflicts resolved:
git stash drop   # drop manually — pop already ran, just conflicted
git status       # verify
```

---

## Edge Case 3 — "Deleted by Us" Conflict

This means the file was deleted in the branch you rebased onto (main), but your stash/branch had changes to it.

```
CONFLICT (modify/delete): frontend/lang/en.json
deleted in Updated upstream and modified in Stashed changes.
```

**Decision:**
```bash
# Keep the file (your version wins):
git add frontend/lang/en.json   # stages the file as new ✅

# Delete it (main's decision wins):
git rm frontend/lang/en.json    # stages the deletion ✅
```

---

## Edge Case 4 — "Both Modified" Conflict

Both your branch and main modified the same file. This is the most common conflict.

```javascript
// Inside the file you'll see:
<<<<<<< HEAD
export const config = {
  port: 3000,
  host: 'localhost'
};
=======
export const config = {
  port: process.env.PORT,
  host: process.env.HOST
};
>>>>>>> your commit
```

Decide what the final version should be:
```javascript
// Combined — keep both ideas:
export const config = {
  port: process.env.PORT || 3000,
  host: process.env.HOST || 'localhost'
};
```

Remove ALL markers, save, `git add`.

---

## Edge Case 5 — "Both Deleted" Conflict

Both branches deleted the same file. This is actually the easiest conflict — both sides agree.

```bash
git status
# "deleted by both: src/services/OldService.js"

# Just confirm the deletion
git rm src/services/OldService.js
git rebase --continue  # or merge --continue
```

---

## Edge Case 6 — Rename Conflict

One branch renamed a file, the other modified it. Git gets confused about whether it's a new file or the same file.

```
CONFLICT (rename/modify): src/services/Report.js renamed to src/services/ReportService.js
```

```bash
# Keep the renamed version with the modifications:
git add src/services/ReportService.js
git rm src/services/Report.js   # remove the old name
git rebase --continue
```

---

## Edge Case 7 — Binary File Conflict

Images, PDFs, compiled files — git can't show you a diff. You have to pick one version entirely.

```bash
git status
# "both modified: assets/logo.png"

# Keep YOUR version:
git checkout --ours assets/logo.png
git add assets/logo.png

# Keep THEIR version:
git checkout --theirs assets/logo.png
git add assets/logo.png
```

---

## Edge Case 8 — Conflict in package.json or package-lock.json

These files conflict constantly. Usually the right thing is to keep both sets of dependencies.

For `package.json`:
```bash
# Open the file, manually merge the dependencies sections
# Keep all packages from both sides
git add package.json
```

For `package-lock.json`:
```bash
# Don't manually edit package-lock.json — regenerate it
git checkout --theirs package-lock.json  # take their version
git add package-lock.json
npm install   # regenerate properly based on merged package.json
git add package-lock.json
```

---

## Edge Case 9 — Leftover Conflict Markers in Code

You resolved conflicts but accidentally left a `<<<<<<<` marker somewhere. Your code will break at runtime.

**Before pushing, always run:**
```bash
grep -rn "<<<<<<" src/
grep -rn "=======" src/
grep -rn ">>>>>>>" src/
```

If anything comes back → find and fix it before pushing.

---

## Edge Case 10 — VSCode Makes It Easier

VSCode highlights conflicts visually and shows buttons:

```
[Accept Current Change]   ← keeps HEAD (main's version)
[Accept Incoming Change]  ← keeps your stash/branch version
[Accept Both Changes]     ← keeps both
[Compare Changes]         ← side-by-side view
```

After clicking, the markers are removed automatically. Then:
```bash
git add src/yourFile.js
git rebase --continue
```

---

## Edge Case 11 — Cherry-Pick Conflicts

When cherry-picking a specific commit onto your branch:

```bash
git cherry-pick abc1234
# CONFLICT in src/app.js
```

Fix:
```bash
# Resolve the file
git add src/app.js
git cherry-pick --continue

# OR cancel the cherry-pick entirely:
git cherry-pick --abort
```

---

## Quick Reference

```bash
git status                          # see conflicted files
git add resolved-file.js            # mark as resolved
git rebase --continue               # continue rebase after conflict
git rebase --abort                  # cancel rebase entirely
git merge --continue                # continue merge after conflict
git merge --abort                   # cancel merge
git cherry-pick --continue          # continue cherry-pick
git cherry-pick --abort             # cancel cherry-pick
git checkout --ours file.js         # keep your version entirely
git checkout --theirs file.js       # keep their version entirely
git rm file.js                      # stage a deletion to resolve
grep -rn "<<<<<<" src/              # check for leftover markers
```
