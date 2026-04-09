# 06 — You Fell Behind

> Reviewer: "Please rebase, you're behind."  
> You: "By how much?"  
> Reviewer: "39 commits."  
> You: 😰  
> Reality: It's probably fine. Here's the plan.

---

## Step 1 — See How Far Behind You Are

```bash
git fetch
git log HEAD..origin/main --oneline
# Lists every commit in main that isn't in your branch
# Count them — this is how far behind you are
```

---

## Step 2 — Check If Your Files Overlap With Those Commits

Being far behind isn't the danger. The danger is if those commits touched the **same files you touched**.

```bash
# See what YOUR branch changed
git diff origin/main HEAD --name-only

# See what MAIN changed
git diff HEAD origin/main --name-only
```

- Your files NOT in main's changes → rebase will be mostly clean ✅
- Your files ARE in main's changes → expect conflicts ⚠️

---

## Step 3 — Stash, Rebase, Push

```bash
git stash --include-untracked   # protect your uncommitted files
git fetch
git rebase origin/main          # or origin/your-base-branch
```

**If conflicts appear:**
```bash
# For each conflicted file:
# open the file, fix the markers, save
git add fixed-file.js
git rebase --continue
# Repeat until "Successfully rebased"
```

**Then push and restore:**
```bash
git push origin your-branch --force-with-lease
git stash pop
```

---

## Edge Case 1 — Different Base Branch (Not Main)

Your project uses `vitals-develop`, `develop`, `staging`, etc. as the base.

```bash
git fetch
git rebase origin/vitals-develop   # use the correct base branch
git push origin your-branch --force-with-lease
```

**How to know which branch to use:**
- Check the TARGET branch of your PR in Bitbucket/GitHub
- That's the branch you should rebase onto

---

## Edge Case 2 — PR Is Already Open and Behind

Your PR is open, reviewer left a comment saying you're behind. Same process — rebase updates the open PR automatically.

```bash
git checkout your-pr-branch
git stash --include-untracked
git fetch
git rebase origin/main
git push origin your-pr-branch --force-with-lease
git stash pop
```

Bitbucket/GitHub will show the PR as updated. No new PR needed.

---

## Edge Case 3 — The "Skipped Previously Applied Commit" Warning

```
warning: skipped previously applied commit f5017ac
hint: use --reapply-cherry-picks to include skipped commits
Successfully rebased ✅
```

This appears when a commit from your branch was **already merged into main** from a previous PR. Git detected it and skipped it to avoid duplicating it.

This is correct behaviour. Your rebase is clean. ✅

---

## Edge Case 4 — So Many Conflicts You Want to Start Over

```bash
git rebase --abort   # cancels rebase, goes back to before you started
```

Then decide:
- Try again more carefully (tackle conflicts one by one)
- Ask a teammate which version of conflicted files should win
- Use `git checkout --theirs` to take main's version for contested files

---

## Edge Case 5 — Rebase Goes Clean But Push Is Still Rejected

```
! [rejected] non-fast-forward
```

You forgot `--force-with-lease`:
```bash
git push origin your-branch --force-with-lease  # always needed after rebase
```

---

## How to Never Fall Far Behind Again

```bash
# Run these at the start of EVERY coding session:
git fetch
git rebase origin/main   # or origin/your-base-branch
```

| How often you rebase | Risk level |
|---|---|
| Daily | Almost zero ✅ |
| Weekly | Low — maybe a couple conflicts |
| Every 2 weeks | Medium — several conflicts possible |
| Once a month | High — potentially messy |
| Never | 😱 |

Daily rebase takes 10 seconds when you're 1–2 commits behind.  
Waiting a month takes hours and causes real damage.

---

## Quick Reference

```bash
git fetch
git log HEAD..origin/main --oneline           # see how far behind
git diff origin/main HEAD --name-only         # see YOUR file changes
git diff HEAD origin/main --name-only         # see MAIN's file changes
git stash --include-untracked                 # protect uncommitted work
git rebase origin/main                        # rebase
git rebase origin/vitals-develop             # rebase onto different base
git rebase --continue                         # after resolving conflict
git rebase --abort                            # cancel, go back to before
git push origin branch --force-with-lease    # push after rebase
git stash pop                                 # restore your files
```
