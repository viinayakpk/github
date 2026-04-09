# 09 — Interactive Rebase — Clean Up Your Commits

> You have 9 commits on your branch.  
> They say: "wip", "fix", "fix2", "fix3", "ok", "test", "remove test", "actual fix", "final".  
> Your reviewer can see all of them.  
> Interactive rebase lets you pretend none of that happened.

---

## What Interactive Rebase Does

Regular rebase moves your commits to a new base.  
Interactive rebase lets you **edit the commits themselves** before anyone sees them.

You can: squash, rename, delete, reorder, split, or pause to edit any commit.

---

## Starting Interactive Rebase

```bash
# Rewrite the last N commits
git rebase -i HEAD~5    # last 5 commits
git rebase -i HEAD~9    # last 9 commits

# Rewrite all commits since branching from main
git rebase -i origin/main
```

This opens your editor with something like:

```
pick abc1234 wip
pick def5678 fix
pick ghi9012 fix2
pick jkl3456 ok
pick mno7890 final
```

---

## The Commands

| Command | Short | What it does |
|---|---|---|
| `pick` | `p` | Keep commit as-is |
| `squash` | `s` | Merge into commit ABOVE it — lets you edit the combined message |
| `fixup` | `f` | Merge into commit ABOVE it — discards THIS commit's message |
| `reword` | `r` | Keep commit but edit its message |
| `drop` | `d` | Delete this commit entirely |
| `edit` | `e` | Pause here — lets you amend the commit |

---

## Squashing "fix" Commits Into One Clean Commit

```
CHANGE FROM:
pick abc1234 feat: add user auth
pick def5678 fix
pick ghi9012 fix2
pick jkl3456 please work
pick mno7890 final

CHANGE TO:
pick abc1234 feat: add user auth
squash def5678 fix
squash ghi9012 fix2
squash jkl3456 please work
squash mno7890 final
```

Save and close. Git opens a second editor for the combined message. Write one clean message:

```
feat: add user authentication with JWT validation
```

Save. Your 5 messy commits are now 1 clean commit. ✅

---

## Fixup — Squash Without Editing the Message

`squash` lets you edit the message. `fixup` silently absorbs the commit and keeps the first commit's message.

```
pick abc1234 feat: add user auth
fixup def5678 fix
fixup ghi9012 fix2
fixup jkl3456 please work
fixup mno7890 final
```

Result: 1 commit with message "feat: add user auth" — no editor prompt. ✅

---

## Rewording a Commit Message

```
reword abc1234 typo in mesage
pick def5678 next commit
```

Git pauses at `abc1234` and opens an editor for you to fix the message. No code changes.

---

## Dropping a Commit Entirely

```
pick abc1234 feat: add feature
drop def5678 accidental commit I never wanted
pick ghi9012 feat: continue feature
```

`def5678` is removed from history. Gone.

---

## Reordering Commits

Just move the lines:

```
BEFORE:
pick abc1234 feat: add routes
pick def5678 chore: update deps
pick ghi9012 feat: add services

AFTER (swapped routes and services):
pick abc1234 feat: add routes
pick ghi9012 feat: add services
pick def5678 chore: update deps
```

---

## Edge Case 1 — Splitting One Commit Into Two

You committed too much in one commit and want to split it.

```
edit abc1234 feat: add everything   ← use "edit" here
```

Git pauses at that commit. You're now in the past — the commit exists but you can amend it.

```bash
git reset HEAD~   # undo the commit, keep files unstaged

# Stage only the first part
git add src/models/Report.js
git commit -m "feat: add Report model"

# Stage the second part
git add src/services/ReportService.js
git commit -m "feat: add ReportService"

# Continue rebase
git rebase --continue
```

One commit became two. ✅

---

## Edge Case 2 — Interactive Rebase Has Conflicts

Just like regular rebase — git pauses, you fix, you continue.

```bash
git rebase -i origin/main
# Git stops at a conflicted commit
# CONFLICT in src/app.js

# Fix the file, remove markers
git add src/app.js
git rebase --continue
```

---

## Edge Case 3 — Aborting Interactive Rebase Safely

If you made a mess in the editor or things went wrong:

```bash
git rebase --abort   # puts everything back exactly as it was
```

---

## Edge Case 4 — You Saved the Editor With the Wrong Commands

Git rebase -i will just tell you what it couldn't understand and let you try again. It won't silently do something wrong.

If it ran but the result isn't what you wanted:
```bash
git reset --hard ORIG_HEAD   # undo the entire interactive rebase
```

---

## Amending the Last Commit (Simple Version of Interactive Rebase)

For quick fixes to only the LAST commit without opening the interactive editor:

```bash
# Fix the message only
git commit --amend -m "feat: better message"

# Add a forgotten file to the commit
git add forgotten-file.js
git commit --amend --no-edit   # keeps the message, adds the file

# Then push
git push origin feat/your-branch --force-with-lease
```

---

## When to Interactive Rebase vs When Not To

| Do interactive rebase | Don't |
|---|---|
| Before opening a PR | After PR is merged |
| Before pushing | On shared branches |
| When cleaning up "fix" commits | On main/develop |
| Before requesting review | If teammates have based work on your commits |

---

## Quick Reference

```bash
git rebase -i HEAD~3                    # interactive, last 3 commits
git rebase -i origin/main               # interactive, all since main
# In editor: pick, squash, fixup, reword, drop, edit
git rebase --continue                   # after resolving conflict
git rebase --abort                      # cancel everything
git reset --hard ORIG_HEAD              # undo the whole rebase
git commit --amend -m "new message"     # fix last commit message
git commit --amend --no-edit            # add file to last commit
git push origin branch --force-with-lease  # push after any history rewrite
```
