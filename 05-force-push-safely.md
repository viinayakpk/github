# 05 — Force Push Safely

> `git push --force` is a loaded gun pointed at everyone who shares the branch.  
> `--force-with-lease` is the same gun but with a safety catch.

---

## Why Rebase Requires Force Push

After rebase, commit hashes change. Your local and remote histories have diverged. Git rejects a normal push:

```
! [rejected] feat/your-branch -> feat/your-branch (non-fast-forward)
hint: Updates were rejected because the tip of your current branch is behind
```

This is Git protecting you — not an error. The solution is force push.

---

## --force vs --force-with-lease

```bash
# ❌ DANGEROUS — never use this
git push origin feat/your-branch --force
# Overwrites ANYTHING on the remote branch
# If a teammate pushed while you were rebasing → their work is GONE

# ✅ SAFE — always use this
git push origin feat/your-branch --force-with-lease
# Only overwrites if nobody pushed after your last fetch
# If someone else pushed → Git refuses and tells you
```

> **Rule with no exceptions:** Never use `--force`. Always `--force-with-lease`.

---

## When Force Push Is Safe vs Dangerous

| Situation | Safe? |
|---|---|
| Your own feature branch, solo | ✅ Always safe |
| Your own feature branch in a team | ✅ Safe — only you work on it |
| Force pushing to `main` | ❌ Never |
| Force pushing to `develop` / `vitals-develop` | ❌ Never — shared branch |
| After rebase on your feature branch | ✅ Safe with `--force-with-lease` |
| Force pushing to a protected branch | ❌ Git will reject it anyway |

---

## Edge Case 1 — --force-with-lease Gets Rejected

```
! [rejected] feat/your-branch -> feat/your-branch (stale info)
error: failed to push some refs
```

This means **someone else pushed to your branch** after your last fetch. Their work would be overwritten.

Fix:
```bash
git fetch
git log origin/feat/your-branch --oneline -5  # see what they pushed
# Decide: do you need their changes?

# Option A — Their changes are irrelevant, overwrite anyway
git push origin feat/your-branch --force-with-lease  # now works after fetch

# Option B — Their changes matter, incorporate them
git rebase origin/feat/your-branch  # rebase your work on top of theirs
git push origin feat/your-branch --force-with-lease
```

---

## Edge Case 2 — Push Rejected Non-Fast-Forward (Forgot Force)

```
! [rejected] feat/your-branch -> feat/your-branch (non-fast-forward)
```

You rebased but forgot `--force-with-lease`:
```bash
git push origin feat/your-branch --force-with-lease  # just add the flag ✅
```

---

## Edge Case 3 — Pushing to a Protected Branch

Some branches (main, develop, production) are protected in Bitbucket/GitHub settings. Force push is blocked entirely.

```
! [remote rejected] main -> main (pre-receive hook declined)
```

**You cannot and should not force push to protected branches.** This is intentional. Use PRs to get code into protected branches.

---

## Edge Case 4 — Accidentally Force Pushed and Overwrote Someone's Work

It happens. Here's how to recover their work:

```bash
# Step 1 — Find the commit hash of what was there before your force push
git reflog origin/feat/your-branch
# or
git log --all --oneline | head -20

# Step 2 — Create a recovery branch from that point
git checkout -b recovery-branch abc1234  # their last commit hash

# Step 3 — Cherry-pick their commits onto your branch
git checkout feat/your-branch
git cherry-pick def5678  # their commit(s)
git push origin feat/your-branch --force-with-lease
```

---

## Edge Case 5 — Heads Up to Reviewers After Force Push

When you force push to an open PR, comments on specific lines can get invalidated because commit hashes changed.

Always leave a comment on the PR:
```
"Rebased on main and force pushed — same code, history is cleaner.
Please re-check if any review comments got displaced."
```

---

## Quick Reference

```bash
git push origin branch --force-with-lease   # ✅ after rebase
git push origin branch --force              # ❌ never
git fetch && git push origin branch --force-with-lease  # if lease was rejected
```
