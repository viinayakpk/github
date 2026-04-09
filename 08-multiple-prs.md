# 08 — Multiple PRs, Same Repo

> You have 2 open PRs, main just moved, someone asked you to merge the first one  
> and rebase the second on top. Here's the exact workflow.

---

## The Clean Setup

```
main (always the base)
 ├── feat/feature-a  → PR #1 (open, waiting for review)
 └── feat/feature-b  → PR #2 (open, waiting for review)
```

Each branch independently based on main. Each PR shows only its own changes.

---

## Updating Both PRs When Main Moves

Do them one at a time:

```bash
# Protect your uncommitted work first
git stash --include-untracked

# PR 1
git checkout feat/feature-a
git fetch
git rebase origin/main
git push origin feat/feature-a --force-with-lease

# PR 2
git checkout feat/feature-b
git rebase origin/main   # no need to fetch again
git push origin feat/feature-b --force-with-lease

# Get your files back
git stash pop
```

---

## When PR #1 Gets Merged — Update PR #2

The most common workflow in a team:

```bash
# PR #1 was merged. Main now has those changes.

# 1. Rebase PR #2 onto the new main
git checkout feat/feature-b
git fetch
git rebase origin/main
git push origin feat/feature-b --force-with-lease
```

Bitbucket will show PR #2 as no longer behind and with a clean diff against the new main. ✅

---

## Edge Case 1 — Feature B Depends on Feature A's Code

If you built feature-b on top of feature-a's branch:

```
main → [A] → feat/feature-a
                ↓
             feat/feature-b (built on feature-a)
```

The correct order:
1. Merge feature-a into main
2. Rebase feature-b onto the NEW main:

```bash
git checkout feat/feature-b
git fetch
git rebase origin/main
git push origin feat/feature-b --force-with-lease
```

After rebase, PR #2's target should now be `main` (not `feat/feature-a`). Update the PR target in Bitbucket.

---

## Edge Case 2 — PR Showing Wrong Files (Targeting Wrong Branch)

Your PR shows files from a previous PR that's already been merged. This happens when:
- You branched off a feature branch instead of main
- Your PR targets main but the parent branch isn't merged yet

**Fix: Change the PR target in Bitbucket:**

```
Source: feat/feature-b  →  Target: feat/feature-a   ← only shows feature-b's delta
```

After feature-a is merged, update the target to `main`.

**Or rebase onto main directly:**
```bash
git rebase origin/main
git push origin feat/feature-b --force-with-lease
# Now PR can target main and show only your changes
```

---

## Edge Case 3 — PR Chain (3+ PRs Dependent On Each Other)

```
main → feat/part-1 → feat/part-2 → feat/part-3
```

Each is a PR. Merging order: part-1 → part-2 → part-3.

After part-1 merges:
```bash
git checkout feat/part-2
git fetch
git rebase origin/main
git push origin feat/part-2 --force-with-lease
# Update part-2 PR target to main

git checkout feat/part-3
git rebase origin/feat/part-2   # still depends on part-2
git push origin feat/part-3 --force-with-lease
```

After part-2 merges:
```bash
git checkout feat/part-3
git fetch
git rebase origin/main
git push origin feat/part-3 --force-with-lease
# Update part-3 PR target to main
```

---

## Edge Case 4 — Reviewer Says "This PR Has Too Many Things"

Split the PR into multiple focused ones:

```bash
# Create PR A with only specific files
git checkout main && git pull origin main
git checkout -b feat/part-a
git checkout feat/original -- src/models/Report.js src/repositories/
git add . && git commit -m "feat: add data models and repositories"
git push origin feat/part-a

# Create PR B with the rest
git checkout main
git checkout -b feat/part-b
git checkout feat/original -- src/services/ src/controllers/
git add . && git commit -m "feat: add services and controllers"
git push origin feat/part-b
```

Then close the original PR and open two new ones.

---

## Edge Case 5 — Two PRs Touching the Same File

Reviewer approves PR #1. You merge it. Now PR #2 has a conflict in the same file.

```bash
git checkout feat/feature-b
git fetch
git rebase origin/main
# Conflict will appear in the shared file
# Open the file, resolve markers, keep the right version
git add the-shared-file.js
git rebase --continue
git push origin feat/feature-b --force-with-lease
```

---

## Edge Case 6 — Keeping Uncommitted Work Safe While Updating Multiple PRs

You have uncommitted work AND 3 PRs to rebase.

```bash
# Step 1 — Stash everything
git stash --include-untracked

# Step 2 — Check stash is there
git stash list

# Step 3 — Do all 3 rebases
git checkout feat/pr-1 && git rebase origin/main && git push origin feat/pr-1 --force-with-lease
git checkout feat/pr-2 && git rebase origin/main && git push origin feat/pr-2 --force-with-lease
git checkout feat/pr-3 && git rebase origin/main && git push origin feat/pr-3 --force-with-lease

# Step 4 — Go back to your working branch
git checkout feat/your-wip-branch

# Step 5 — Restore your work
git stash pop
```

---

## Quick Reference

```bash
# Start clean
git checkout main && git pull origin main
git checkout -b feat/new-feature

# Update existing PR
git checkout feat/pr-branch
git fetch
git rebase origin/main
git push origin feat/pr-branch --force-with-lease

# After PR #1 merges, update PR #2
git checkout feat/pr-2
git fetch
git rebase origin/main
git push origin feat/pr-2 --force-with-lease

# Branch management
git branch                          # list local branches
git branch -a                       # list all including remote
git branch -d feat/merged-branch    # delete after merge
git push origin --delete feat/old   # delete remote branch
```
