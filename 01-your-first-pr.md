# 01 — Your First PR (Done Right)

> You pushed your code. You opened a pull request.  
> Your reviewer sees 47 files changed, 3 commits that say "fix", "fix2", "please work",  
> and the target is set to main even though your branch was built on something else entirely.  
> Sound familiar? Let's fix all of it.

---

## The Clean PR Workflow — Every Single Time

```bash
# Step 1 — Always start from an updated main
git checkout main
git pull origin main

# Step 2 — Create a focused branch
git checkout -b feat/your-feature-name

# Step 3 — Do your work, commit regularly
git add src/specific/file.js
git commit -m "feat: describe what this does"

# Step 4 — Before pushing, rebase to stay current
git fetch
git rebase origin/main

# Step 5 — Push
git push origin feat/your-feature-name

# Step 6 — Open PR in Bitbucket / GitHub
# Source: feat/your-feature-name → Target: main
# Add a real title and description
```

---

## Branch Naming

| Type | Format | Example |
|---|---|---|
| Feature | `feat/description` | `feat/user-auth` |
| Bug fix | `fix/description` | `fix/login-crash` |
| Refactor | `refactor/description` | `refactor/clean-routes` |
| Hotfix | `hotfix/description` | `hotfix/prod-null-crash` |
| Chore | `chore/description` | `chore/update-deps` |

---

## Writing a Good PR Description

Reviewers are humans. Help them.

```markdown
## What changed
- Added login endpoint that validates JWT tokens
- Added logout endpoint that clears the session
- Added input validation middleware

## Why
- Required for the reporting app to authenticate API calls

## How to test
- POST /auth/login with { email, password }
- Expected: 200 with token
- POST /auth/logout with Authorization: Bearer <token>
- Expected: 204

## Notes
- JWT secret is in .env (not committed)
- Token expires after 24h by default
```

---

## Edge Case 1 — PR Shows Extra Commits You Didn't Make

**What happened:**
You branched off a feature branch (not main). The PR targets main. Bitbucket shows all commits from that feature branch too.

```
main
 └── feat/feature-a  ← you branched from here
      └── feat/your-work  ← your branch
```

When targeting main, Bitbucket shows EVERYTHING main doesn't have — including feature-a's commits.

**Fix Option A — Change PR target:**
In Bitbucket, change the target from `main` to `feat/feature-a`. Now reviewers only see YOUR commits.

**Fix Option B — Rebase your work onto main cleanly:**
```bash
git fetch
git rebase origin/main
git push origin feat/your-work --force-with-lease
```
Now your branch is directly on main — set PR target to main. ✅

---

## Edge Case 2 — You Need to Add More Commits to an Existing PR

Your PR is open. Reviewer asked for changes. You don't need a new PR — just push again.

```bash
git checkout feat/your-branch  # go back to your PR branch
# make your changes
git add src/the-changed-file.js
git commit -m "fix: address review comment about validation"
git push origin feat/your-branch
```

Bitbucket/GitHub automatically updates the open PR with the new commit. ✅

---

## Edge Case 3 — You Want to Update the Last Commit Instead of Adding a New One

Reviewer asked for a small change and you don't want to litter the PR with a "fix review comment" commit.

```bash
# Make your change
git add src/file.js
git commit --amend --no-edit  # adds the change to the previous commit silently
git push origin feat/your-branch --force-with-lease  # needs force because history changed
```

**If you also want to fix the commit message:**
```bash
git commit --amend -m "feat: better description of what this commit does"
git push origin feat/your-branch --force-with-lease
```

---

## Edge Case 4 — You Committed to Main By Accident

You forgot to create a branch. You committed directly to main.

```bash
# Step 1 — Note the commit hash
git log --oneline -3
# abc1234 your accidental commit  ← this one
# def5678 previous main commit

# Step 2 — Create a branch FROM main (carries your commit)
git checkout -b feat/your-feature

# Step 3 — Remove the commit from main
git checkout main
git reset --hard def5678  # go back to before your commit
git push origin main --force-with-lease  # ⚠️ only if main is not protected

# Step 4 — Your commit is safe on feat/your-feature ✅
git checkout feat/your-feature
# Open PR from here
```

---

## Edge Case 5 — You Pushed the Wrong Files to Your Branch

You ran `git add .` and committed things you shouldn't have — config files, package-lock, .env, etc.

**If you haven't pushed yet:**
```bash
git reset HEAD~       # undo the last commit, files go back to unstaged
git add src/only-the-right-file.js
git commit -m "feat: only what belongs here"
```

**If you already pushed:**
```bash
git reset HEAD~       # undo commit locally
git add src/only-the-right-file.js
git commit -m "feat: only what belongs here"
git push origin feat/your-branch --force-with-lease
```

---

## Edge Case 6 — Your PR Is Too Large to Review

If your PR has 400+ lines changed, reviewers will struggle and approval will be slow.

**Split it:**
```bash
# Your big branch has 3 logical parts — split into 3 PRs

# PR 1 — just the data layer
git checkout main && git pull origin main
git checkout -b feat/data-layer
git checkout feat/big-branch -- src/models/ src/repositories/
git add . && git commit -m "feat: add data layer"
git push origin feat/data-layer

# PR 2 — just the services
git checkout main && git pull origin main
git checkout -b feat/service-layer
git checkout feat/big-branch -- src/services/
git add . && git commit -m "feat: add service layer"
git push origin feat/service-layer

# PR 3 — just the routes/controllers
git checkout main && git pull origin main
git checkout -b feat/api-layer
git checkout feat/big-branch -- src/routes/ src/controllers/
git add . && git commit -m "feat: add API layer"
git push origin feat/api-layer
```

---

## Edge Case 7 — PR Description Auto-Filled With Old Commit Messages

Bitbucket auto-populates the description with your commit messages. If they're ugly ("fix", "fix2", "wip"), clean up your commits before opening the PR:

```bash
# Squash last 4 commits into 1 clean one before pushing
git rebase -i HEAD~4
# Change all but the first "pick" to "squash"
# Write a proper commit message when prompted
git push origin feat/your-branch --force-with-lease
```

Now your PR has one clean commit and a description worth reading. See Chapter 09 for full interactive rebase guide.

---

## Edge Case 8 — Reviewer Wants You to Split One PR Into Two

Your PR is open and a reviewer says "this should be two PRs."

```bash
# Step 1 — Note which files belong to PR A and PR B

# Step 2 — Create PR A branch from main
git checkout main && git pull origin main
git checkout -b feat/part-a
git checkout feat/original-branch -- src/fileA1.js src/fileA2.js
git add . && git commit -m "feat: part A"
git push origin feat/part-a

# Step 3 — Create PR B branch from main
git checkout main
git checkout -b feat/part-b
git checkout feat/original-branch -- src/fileB1.js src/fileB2.js
git add . && git commit -m "feat: part B"
git push origin feat/part-b

# Step 4 — Close the original PR
# Open two new PRs for feat/part-a and feat/part-b
```

---

## Edge Case 9 — After PR Is Merged, Update Your Local Main

People often forget this. After your PR is merged:

```bash
git checkout main
git pull origin main           # sync local main with remote
git branch -d feat/your-branch # delete old branch locally (optional but clean)
```

Then start your next feature from the fresh main. ✅

---

## Quick Reference

```bash
git checkout main && git pull origin main      # always start here
git checkout -b feat/name                      # new branch
git add src/specific.js                        # stage specific files only
git commit -m "feat: clear message"            # commit
git commit --amend --no-edit                   # add to last commit quietly
git commit --amend -m "new message"            # fix last commit message
git fetch && git rebase origin/main            # stay up to date before push
git push origin feat/name                      # push
git push origin feat/name --force-with-lease   # push after amend or rebase
git reset HEAD~                                # undo last commit, keep files
git branch -d feat/old-branch                  # delete old branch after merge
```
