# 😤 Git — The Complicated Guy

> "I just wanted to push my code. Why is there a merge conflict, a detached HEAD,
> 3 stashes I don't remember, my sensitive files are gone, and nobody told me about bisect?"
> — Every developer, multiple times a week.

---

## 📖 Table of Contents

| # | File | What's inside |
|---|---|---|
| 01 | [your-first-pr.md](./01-your-first-pr.md) | Clean PRs, branch naming, descriptions, adding commits, amending, splitting PRs |
| 02 | [rebase-the-truth.md](./02-rebase-the-truth.md) | What rebase does, conflicts during rebase, autostash, different base branches, undo rebase |
| 03 | [stash-complete.md](./03-stash-complete.md) | Everything stash — deleted files, wrong branch, partial stash, gitignored files, recovering dropped stash |
| 04 | [conflicts-dont-panic.md](./04-conflicts-dont-panic.md) | Merge/rebase/stash conflicts, binary conflicts, rename conflicts, both-deleted, leftover markers |
| 05 | [force-push-safely.md](./05-force-push-safely.md) | --force-with-lease, when it gets rejected, protected branches, overwriting teammate's work |
| 06 | [fell-behind.md](./06-fell-behind.md) | 39 commits behind, checking overlap, different base branch, daily rebase habit |
| 07 | [lost-files-recovery.md](./07-lost-files-recovery.md) | All recovery paths — stash, reflog, fsck, ORIG_HEAD, gitignored files |
| 08 | [multiple-prs.md](./08-multiple-prs.md) | Multiple open PRs, PR chains, dependent features, updating PR target |
| 09 | [interactive-rebase.md](./09-interactive-rebase.md) | Squash, fixup, reword, drop, edit, reorder, split commits, amend |
| 10 | [reflog-time-machine.md](./10-reflog-time-machine.md) | Undo reset, recover deleted branch, dropped stash, detached HEAD, fsck |
| 11 | [cherry-pick.md](./11-cherry-pick.md) | Take one commit from anywhere, cherry-pick range, conflicts, when NOT to use it |
| 12 | [undo-revert-reset.md](./12-undo-revert-reset.md) | revert vs reset (soft/mixed/hard) vs restore — when to use each |
| 13 | [bisect-and-blame.md](./13-bisect-and-blame.md) | Find which commit introduced a bug, who wrote every line |
| 14 | [clean-tags-worktree-gitignore.md](./14-clean-tags-worktree-gitignore.md) | git clean, tags/releases, worktree, .gitignore patterns and edge cases |
| 15 | [advanced-log-and-diff.md](./15-advanced-log-and-diff.md) | Search commits, compare branches, word diff, find when a string was added |
| 16 | [config-aliases-hooks.md](./16-config-aliases-hooks.md) | git config, shortcuts/aliases, pre-commit hooks, line ending fixes |
| ⚡ | [cheatsheet.md](./cheatsheet.md) | Every command on one page |
| 🔥 | [stories/real-world-scenarios.md](./stories/real-world-scenarios.md) | 12 real stories — what happened, why, and exactly how it was fixed |

---

## 🧠 I'm Panicking Right Now

```
Lost files?                    → 07, then 10
Got a conflict?                → 04
PR behind?                     → 06
Stash acting weird?            → 03
Push rejected?                 → 05
Need to undo something?        → 12
Finding who broke something?   → 13
Just need the command fast?    → cheatsheet.md
```

---

## 💡 The 10 Golden Rules

```
1.  git status before EVERYTHING
2.  Always commit or stash before switching branches
3.  Always git fetch before rebasing
4.  Never --force. Always --force-with-lease
5.  Never git pull with uncommitted files sitting around
6.  Rebase daily — never fall far behind
7.  One feature per branch, one branch per PR
8.  Never rebase a branch other people are working on
9.  git stash --include-untracked not just git stash
10. When something breaks — git reflog first
```

---

> Built from real mistakes. Real panics. Real fixes.
> Every scenario in this repo actually happened.
