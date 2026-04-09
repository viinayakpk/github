# 02 — Rebase — The Full Truth

> "Just rebase it." — your senior dev  
> "What does that even mean and why does it keep destroying my branch?" — you

---

## What Rebase Actually Does

Rebase takes your commits, temporarily removes them, moves your branch's starting point to the latest commit on the target, then replays your commits on top.

```
BEFORE rebase:

main:        A --- B --- C --- D    ← D is the latest commit in main
                   \
your branch:        E --- F --- G   ← your work, branched at B

Problem: you're behind. C and D aren't in your branch.
```

```
AFTER rebase onto main:

main:        A --- B --- C --- D
                               \
your branch:                    E' --- F' --- G'  ✅

Your commits are now on top of the latest main.
Note: E, F, G become E', F', G' — new hashes, same code.
```

---

## The Standard Rebase Flow

```bash
# 1. Stash uncommitted changes first
git stash --include-untracked

# 2. Fetch latest from remote
git fetch

# 3. Rebase onto main (or your target branch)
git rebase origin/main

# 4. Push — needs force because hashes changed
git push origin feat/your-branch --force-with-lease

# 5. Bring your files back
git stash pop
```

---

## Rebase vs Merge — When to Use Which

| | Rebase | Merge |
|---|---|---|
| History shape | Clean, linear | Shows branching |
| Commit hashes | Changed after rebase | Stay the same |
| Conflicts | Resolved commit by commit | Resolved all at once |
| Safe on your own branch | ✅ Yes | ✅ Yes |
| Safe on shared branches | ❌ No — rewrites history | ✅ Yes |
| Use when | Keeping PR branch up to date | Combining completed work |

> **Rule:** Rebase your own feature branches. Never rebase branches others are working on.

---

## Edge Case 1 — Rebasing Onto a Non-Main Base Branch

Your project uses `vitals-develop` or `develop` instead of `main` as the base.

```bash
git fetch
git rebase origin/vitals-develop   # use the actual base branch name
git push origin feat/your-branch --force-with-lease
```

Check what branch your PR targets in Bitbucket — that's the branch you should rebase onto.

---

## Edge Case 2 — The "Skipped Previously Applied Commit" Warning

```
warning: skipped previously applied commit f5017ac
hint: use --reapply-cherry-picks to include skipped commits
Successfully rebased and updated refs/heads/feat/your-branch ✅
```

**This is fine.** It means a commit from your branch was **already merged into the target branch** (from a previous PR). Git detects it's already there and skips it to avoid a duplicate.

Your rebase is clean. The warning is informational only. Ignore it.

---

## Edge Case 3 — Rebase Conflicts (Multiple Commits, Multiple Stops)

When rebasing many commits, git may stop multiple times — once per conflicted commit.

```bash
git rebase origin/main

# Stop 1:
CONFLICT in src/app.js at commit E
# → fix app.js
git add src/app.js
git rebase --continue

# Stop 2:
CONFLICT in src/routes.js at commit F
# → fix routes.js
git add src/routes.js
git rebase --continue

# Stop 3:
CONFLICT in src/config.js at commit G
# → fix config.js
git add src/config.js
git rebase --continue

# Successfully rebased ✅
```

Each `--continue` moves to the next commit. Keep going until it says "Successfully rebased."

---

## Edge Case 4 — Rebase Blocked by Unstaged Changes

```
error: cannot rebase: You have unstaged changes.
error: Please commit or stash them.
```

Fix:
```bash
git stash --include-untracked
git rebase origin/main
git push origin feat/your-branch --force-with-lease
git stash pop
```

---

## Edge Case 5 — Rebase With Autostash (Shortcut)

If you keep forgetting to stash first:

```bash
git rebase origin/main --autostash
```

This automatically stashes before the rebase and pops after. Convenient but use carefully — the automatic stash pop at the end can produce conflicts if files changed during the rebase.

If autostash pop fails:
```bash
git stash pop  # try manually
# or
git stash list  # find the stash and apply it
git stash apply stash@{0}
```

---

## Edge Case 6 — Undo a Rebase That Went Wrong

You rebased and now everything looks wrong. Go back to before the rebase:

```bash
# Option A — Use ORIG_HEAD (only works immediately after rebase)
git reset --hard ORIG_HEAD

# Option B — Use reflog (works any time)
git reflog
# Find the commit BEFORE the rebase started, e.g.:
# abc1234 HEAD@{5}: checkout: moving from main to feat/your-branch ← this one
git reset --hard abc1234

# Then force push to restore remote
git push origin feat/your-branch --force-with-lease
```

---

## Edge Case 7 — "fatal: It seems that there is already a rebase-merge in progress"

This means a previous rebase was abandoned without being aborted properly.

```bash
git rebase --abort   # clean up the in-progress rebase
# Then try your rebase again
git rebase origin/main
```

---

## Edge Case 8 — Rebase After Someone Else Force-Pushed to the Target Branch

Your colleague rebased and force-pushed main. Now your local main and remote main have diverged.

```bash
# Don't merge — it'll make a mess. Fetch and reset.
git fetch
git checkout main
git reset --hard origin/main   # sync local main to remote main
git checkout feat/your-branch
git rebase origin/main
git push origin feat/your-branch --force-with-lease
```

---

## Edge Case 9 — Rebase Changes The Target Branch of an Open PR

If your PR targets `main` and you rebase onto `vitals-develop`, the PR's diff in Bitbucket may show unexpected files.

**Always make sure:**
- The branch you rebase ONTO matches the branch your PR TARGETS
- `git rebase origin/main` → PR targets `main` ✅
- `git rebase origin/vitals-develop` → PR targets `vitals-develop` ✅

---

## Edge Case 10 — Interactive Rebase to Clean Up Before PR

Before opening a PR, squash your messy commits into one clean one:

```bash
git rebase -i origin/main
# Change all but the first "pick" to "squash"
# Write one proper commit message
git push origin feat/your-branch --force-with-lease
```

See Chapter 09 for the full interactive rebase guide.

---

## Quick Reference

```bash
git fetch                                      # always first
git rebase origin/main                         # rebase onto main
git rebase origin/vitals-develop               # rebase onto other base
git rebase origin/main --autostash             # auto stash/pop around rebase
git rebase --continue                          # after resolving a conflict
git rebase --abort                             # cancel, go back to before
git rebase --skip                              # skip a problematic commit (careful)
git rebase -i HEAD~5                           # interactive rebase last 5 commits
git rebase -i origin/main                      # interactive rebase since main
git reset --hard ORIG_HEAD                     # undo rebase immediately after
git push origin branch --force-with-lease      # push after rebase
```
