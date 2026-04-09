# 15 — Advanced git log and git diff

> `git log` and `git diff` are far more powerful than most people know.  
> These are the commands that turn you from "googling how to find something" to finding it in 5 seconds.

---

## git log — Beyond the Basics

### The Most Useful log Formats

```bash
git log --oneline                    # compact one-line per commit
git log --oneline -10                # last 10 commits
git log --oneline --all              # all branches
git log --oneline --graph            # visual branch graph in terminal
git log --oneline --graph --all      # full graph, all branches
```

### Searching Commits

```bash
# Find commits by message keyword
git log --grep="login" --oneline
git log --grep="fix" --oneline -i    # case insensitive

# Find commits by author
git log --author="Vinayak" --oneline
git log --author="@gmail.com" --oneline   # by email domain

# Find commits in a date range
git log --after="2024-01-01" --before="2024-03-01" --oneline
git log --after="2 weeks ago" --oneline
git log --after="yesterday" --oneline
```

### Finding What Changed in a File

```bash
# All commits that touched a specific file
git log --oneline -- src/app.js

# All commits that touched any file in a folder
git log --oneline -- src/services/

# Follow a file through renames
git log --oneline --follow -- src/app.js
```

### Finding When a String Was Introduced

```bash
# Find the commit that added or removed a specific string
git log -S "const port = 3000" --oneline
git log -S "function authenticate" --oneline

# See the full diff of those commits
git log -S "const port = 3000" -p
```

### Custom Log Format

```bash
# Show author, date, and message
git log --format="%an %ai %s"
# Vinayak 2024-01-15 10:30 feat: add login

# Pretty colored graph (save as alias)
git log --oneline --graph --all --decorate
```

---

## git log Edge Cases

### Edge Case 1 — Show Commits Between Two Branches

```bash
# Commits in feat/branch that aren't in main
git log main..feat/branch --oneline

# Commits in main that aren't in feat/branch (how far behind)
git log feat/branch..main --oneline
git log HEAD..origin/main --oneline   # how far behind origin
```

### Edge Case 2 — Show Commits That Touched Multiple Files

```bash
# Commits that changed BOTH files
git log -- src/app.js src/config.js
```

### Edge Case 3 — Show the Actual Changes in Each Commit

```bash
git log -p                        # full diff for every commit
git log -p -- src/app.js          # full diff for one file's history
git log -p --follow -- src/app.js # follow through renames
```

### Edge Case 4 — Show Only Merge Commits

```bash
git log --merges --oneline
```

### Edge Case 5 — Show Only Non-Merge Commits

```bash
git log --no-merges --oneline
```

---

## git diff — Beyond the Basics

### The Most Useful diff Commands

```bash
git diff                          # unstaged changes (working dir vs staged)
git diff --staged                 # staged changes (staged vs last commit)
git diff HEAD                     # all changes since last commit (staged + unstaged)
git diff HEAD~1                   # changes since 2 commits ago
git diff abc1234                  # changes since a specific commit
```

### Comparing Branches

```bash
# What changed between two branches
git diff main feat/your-branch

# Only file names (not the full diff)
git diff main feat/your-branch --name-only

# Summary stats (lines added/removed per file)
git diff main feat/your-branch --stat

# Your changes vs what's in remote origin
git diff HEAD origin/main --name-only
git diff origin/main HEAD --name-only   # reversed
```

### Diff a Specific File

```bash
git diff src/app.js                    # unstaged changes in one file
git diff --staged src/app.js           # staged changes in one file
git diff main..feat/branch src/app.js  # one file between branches
git diff abc1234 def5678 src/app.js    # one file between two commits
```

### Edge Case 6 — Diff Two Specific Commits

```bash
git diff abc1234 def5678              # everything that changed
git diff abc1234 def5678 --stat       # summary stats
git diff abc1234 def5678 -- src/app.js  # one file between two commits
```

### Edge Case 7 — Diff a File at Two Points in Time

```bash
# How src/app.js looked 5 commits ago vs now
git diff HEAD~5 HEAD -- src/app.js

# How it looked in two different branches
git diff main:src/app.js feat/branch:src/app.js
```

### Edge Case 8 — Ignore Whitespace in Diff

```bash
git diff -w                     # ignore all whitespace
git diff --ignore-space-change  # ignore whitespace changes only
```

### Edge Case 9 — Word-Level Diff (Not Line-Level)

```bash
git diff --word-diff            # shows changes within a line, word by word
git diff --word-diff=color      # colored word diff
```

### Edge Case 10 — Check What You're About to Commit

Before every commit, check exactly what's staged:

```bash
git diff --staged               # see staged changes
git diff --staged --stat        # see summary stats
git diff --staged src/app.js    # one specific file
```

---

## git show — Inspect Any Commit

```bash
git show abc1234                # see full diff of a commit
git show abc1234 --stat         # just file names and stats
git show abc1234 --name-only    # just file names
git show abc1234:src/app.js     # see file as it was in that commit
git show HEAD                   # see last commit
git show HEAD~2                 # see 2 commits ago
git show stash@{0}              # see a stash
```

---

## Quick Reference

```bash
# log
git log --oneline --graph --all          # visual branch overview
git log --grep="keyword" --oneline       # search by message
git log --author="name" --oneline        # search by author
git log --after="2024-01-01" --oneline   # search by date
git log --oneline -- src/file.js         # commits that touched a file
git log -S "string" --oneline            # commits that added/removed string
git log main..feat/branch --oneline      # commits in branch not in main
git log feat/branch..main --oneline      # commits in main not in branch

# diff
git diff                                 # unstaged changes
git diff --staged                        # staged changes
git diff HEAD                            # all changes since last commit
git diff main feat/branch --name-only    # files different between branches
git diff main feat/branch --stat         # stats between branches
git diff abc1234 def5678                 # between two commits
git diff -w                              # ignore whitespace
git diff --word-diff                     # word-level diff

# show
git show abc1234                         # full diff of a commit
git show abc1234 --stat                  # just stats
git show abc1234:src/file.js             # file as it was in that commit
```
