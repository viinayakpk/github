# 🔥 Real World Stories — What Actually Happened

> These are real situations from real developers.  
> The names changed. The panic was real.

---

## Story 1 — "Why Does My PR Show 2 Commits?"

**What happened:**
A developer created `feat/route-and-repo-update` off of `feat/basic-architecture-setup` (not main). When they opened the PR targeting main, Bitbucket showed 2 commits — their new one AND the one from the parent branch.

**The confusion:** "I only made one commit. Why is there a second?"

**Why it happened:**
```
main
 └── feat/basic-architecture-setup  (commit A)
      └── feat/route-and-repo-update  (commit B — yours)
```
Targeting main shows everything main doesn't have yet = commit A + commit B.

**The fix:**
Change the PR target from `main` to `feat/basic-architecture-setup`. Now the PR shows only commit B. ✅

**Lesson:** The PR target determines the baseline. Always set target = the branch you branched FROM.

---

## Story 2 — "My App Broke After git pull"

**What happened:**
A developer ran `git pull origin main` to update their local main. Files got overwritten. The app couldn't connect to port 3000.

**The immediate fix:**
```bash
git reset --hard ORIG_HEAD   # go back to before the pull ✅
```

**Why it happened:**
`git pull` = `git fetch` + `git merge`. The merge overwrote local uncommitted files.

**The permanent fix:**
```bash
# Before any git pull, stash first:
git stash --include-untracked
git pull origin main
git stash pop
```

**Lesson:** Never `git pull` with uncommitted files sitting in your working directory.

---

## Story 3 — "I'm 39 Commits Behind"

**What happened:**
An open PR wasn't touched for 2 weeks. The team kept pushing to `vitals-develop`. Reviewer commented: "Please rebase — you're 39 commits behind."

**The panic:** "Do I lose my work? Will everything conflict?"

**What was checked first:**
```bash
git diff origin/vitals-develop HEAD --name-only
# Only 2 files overlapped → manageable
```

**What was done:**
```bash
git stash --include-untracked
git fetch
git rebase origin/vitals-develop
# Got 2 conflicts → fixed both
git add app/Lib/RestApiVitalsTools.php app/rest_api_vitals.php
git rebase --continue
git push origin remove-patient-ID-encryption --force-with-lease
git stash pop
```

**The warning that appeared:**
```
warning: skipped previously applied commit f5017ac
Successfully rebased ✅
```

This was fine — just a commit that was already in vitals-develop from a previous PR.

**Lesson:** Far behind ≠ disaster. Check the overlap first. Daily rebase = never hits 39 again.

---

## Story 4 — "Stash Pop Gave Me Conflicts"

**What happened:**
After a rebase, `git stash pop` showed conflicts because `vitals-develop` had deleted some lang files while the stash had modifications to those same files.

```
CONFLICT (modify/delete): frontend/lang/en.json deleted in Updated upstream
CONFLICT (modify/delete): frontend/lang/fi.json deleted in Updated upstream
CONFLICT (content): src/services/VitalsDataService.js
```

**The confusion:** "Did I lose my lang files?"

**What actually happened:**
`vitals-develop` had removed those files. The stash still had changes to them. Git didn't know which side to trust.

**The fix:**
```bash
# Keep the lang files (stash version wins)
git add frontend/lang/en.json
git add frontend/lang/fi.json
git add frontend/lang/sv.json

# Fix VitalsDataService.js manually (remove conflict markers)
git add src/services/VitalsDataService.js

git stash drop   # clean up — pop already ran, just conflicted
git status       # verify all files are back
```

**Lesson:** Stash pop conflicts don't have `--continue`. Fix the files, add them, drop the stash manually.

---

## Story 5 — "My Sensitive Files Disappeared"

**What happened:**
A developer had `docker/dev/secrets/reporting_private.pem`, `docker/keys`, and `docker/password_file` in `.gitignore`. After a stash and rebase, they couldn't find them.

**The investigation:**
```bash
git stash show -p stash@{0} | grep "docker/keys"
# No output — they weren't in the stash
```

**Why:**
`git stash --include-untracked` saves new untracked files, but NOT `.gitignored` files. The pem and key files were in `.gitignore` and were completely invisible to stash.

**The fix:**
`git stash --all` saves everything including gitignored files.

But the safer long-term answer:
```bash
# Before any risky git operation:
cp docker/dev/secrets/reporting_private.pem ~/pem.backup
cp -r docker/keys ~/docker-keys.backup
```

**Lesson:** `.gitignored` files need `git stash --all` or a manual backup. Never rely on stash for sensitive key files.

---

## Story 6 — "The PR Description Has Commit Messages I Didn't Write"

**What happened:**
When creating a new PR, the description auto-filled with someone else's commit messages. The PR also showed 5 files the developer hadn't touched.

**Why it happened:**
The branch was based on another feature branch (not main). Targeting main showed all commits from that feature branch too.

**The fix:**
```bash
# Check what commits are on the branch
git log --oneline HEAD..origin/main   # compare with main
git log --oneline origin/feat/other-branch..HEAD  # compare with source

# Rebase onto main to clean it up
git rebase origin/main
git push origin feat/your-branch --force-with-lease
```

Then change the PR target to `main`. ✅

**Lesson:** Always check the target branch of your PR. When it's wrong, the diff is meaningless.

---

## Story 7 — "I Pushed Everything Including Files I Shouldn't Have"

**What happened:**
A developer ran `git add .` and committed, then pushed. The PR contained `package-lock.json`, `.env`, Docker config, and files from 3 other features — all in one giant PR.

**The fix (push already happened):**
```bash
# Undo the push
git reset HEAD~          # undo commit locally, files unstaged
# Or to undo multiple commits:
git reset HEAD~3         # undo last 3 commits

# Now add only what belongs
git add src/specific-file.js
git commit -m "feat: only what belongs"
git push origin feat/your-branch --force-with-lease
```

**Lesson:** Never `git add .` for a PR commit. Always add specific files. Check `git status` and `git diff --staged` before committing.

---

## Story 8 — "Everything Up-to-Date" But the PR Is Still Behind

**What happened:**
A developer ran `git push` and got "Everything up-to-date" but the PR in Bitbucket still showed it was behind main.

**Why:**
They rebased with `git rebase origin/main` but didn't include `--force-with-lease` on the push. The local and remote diverged after rebase but git's push without force does nothing.

Actually in this case: they had unstaged changes when they first tried pushing, so nothing was pushed at all.

**The fix:**
```bash
git stash       # stash the blocking changes
git push origin feat/your-branch --force-with-lease  # force push after rebase
git stash pop   # restore changes
```

**Lesson:** After rebase, always use `--force-with-lease`. Normal push won't work.

---

## Story 9 — "I Have 3 Stashes and I Don't Know What's in Any of Them"

**What happened:**
Weeks of using stash without names or cleanup. 3 stashes from different branches, unclear contents.

**The investigation:**
```bash
git stash list
# stash@{0}: WIP on search-with-Patient-id: 7c83535 ...
# stash@{1}: WIP on search-with-Patient-id: 7c83535 ...
# stash@{2}: WIP on feat/route-and-repo-update: 2983bdf ...

git stash show -p stash@{0}  # check actual code
git stash show -p stash@{1}
git stash show -p stash@{2}
```

All 3 were from old branches that had already been merged into main. They were safe to clear.

```bash
git stash clear   # all gone ✅
```

**Lesson:** Name your stashes. Drop old ones regularly. If it's from a merged branch, it's safe to drop.

---

## Story 10 — "git stash pop Said 'Already Exists' and Errored"

**What happened:**
```
src/controllers/ReportController.js already exists, no checkout
error: could not restore untracked files from stash
```

The developer panicked thinking the file was lost.

**What actually happened:**
The file already existed on disk. Git refused to overwrite it with the stash version. The file was fine. The stash was kept.

**The fix:**
```bash
ls src/controllers/ReportController.js   # confirm it's there ✅
git stash drop                            # clean up the stash
git status                               # everything normal
```

**Lesson:** "Already exists" means your file is safe. Git was protecting you, not deleting your work.

---

## Story 11 — "I Accidentally Made a Commit Directly to Main"

**What happened:**
Forgot to create a branch. Made a commit directly to local main and immediately realized.

**The fix:**
```bash
# Step 1 — Create a branch from current state (carries the commit)
git checkout -b feat/my-actual-feature

# Step 2 — Remove from main
git checkout main
git reset --hard HEAD~1   # remove the last commit from main
# (Don't push if main is already clean on remote — just reset locally)

# Step 3 — Your commit is safe on feat/my-actual-feature ✅
git checkout feat/my-actual-feature
git push origin feat/my-actual-feature
```

**Lesson:** `git checkout -b` creates a new branch from wherever you are — including with commits you made accidentally.

---

## Story 12 — "My Two PRs Both Touch the Same File"

**What happened:**
PR #1 was open and under review. PR #2 was created and also modified the same service file. PR #1 got merged. Now PR #2 has a conflict.

**The fix:**
```bash
git checkout feat/pr-2-branch
git fetch
git rebase origin/main
# CONFLICT in src/services/SharedService.js

# Open the file, look at what PR #1 changed vs what PR #2 changed
# Manually combine the changes correctly
git add src/services/SharedService.js
git rebase --continue
git push origin feat/pr-2-branch --force-with-lease
```

**Lesson:** When two PRs touch the same file, the second one will always need a manual conflict resolution after the first merges. This is normal — just resolve carefully and make sure BOTH sets of changes end up in the final file.

---

## The Pattern Behind All These Stories

Almost every problem comes from one of these root causes:

| Root Cause | Prevention |
|---|---|
| Ran `git pull` with uncommitted files | Always stash first |
| Forgot to rebase before pushing | Rebase daily |
| Used `git add .` instead of specific files | Always add specific files |
| Branched off wrong branch | Always start from `git checkout main && git pull` |
| Didn't use `--force-with-lease` after rebase | Muscle memory — always type the full flag |
| Stash didn't save gitignored files | Use `git stash --all` for sensitive files |
| Didn't check `git status` first | Run `git status` before every operation |
| Let stashes pile up without names | Name stashes, drop old ones regularly |
| Panicked and ran `git rebase --abort` too early | Read the error — conflicts are fixable |
| Wrong PR target branch | Always double-check source → target before creating PR |
