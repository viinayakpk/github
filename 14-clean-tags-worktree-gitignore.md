# 14 — The Commands Nobody Teaches You

> git clean, git tag, git worktree, .gitignore  
> You'll use these eventually. Here's everything about them.

---

## git clean — Remove Untracked Files

`git clean` removes files that are **not tracked by git**. Use when your working directory has build output, temp files, or accidentally created files you want gone.

```bash
# ALWAYS do a dry run first — see what would be deleted
git clean -n
# or
git clean --dry-run

# Remove untracked files (but not directories)
git clean -f

# Remove untracked files AND directories
git clean -fd

# Remove untracked + ignored files (nuclear option)
git clean -fdx
```

### Edge Case 1 — git clean Is Permanent

Unlike `git reset`, `git clean` deleted files **cannot be recovered via reflog**. They were never tracked.

```bash
# Always do this first:
git clean -n    # shows what WOULD be deleted

# Only then:
git clean -fd   # actually delete
```

### Edge Case 2 — Clean Only Specific Paths

```bash
git clean -fd src/temp/    # only clean inside src/temp/
git clean -fd -- "*.log"   # only clean .log files
```

### Edge Case 3 — Interactive Clean (Safer)

```bash
git clean -i   # interactive mode — choose which files to delete
```

---

## git tag — Mark a Release

Tags mark a specific commit as important — usually a release version. Unlike branches, tags don't move.

### Creating Tags

```bash
# Lightweight tag (just a pointer to a commit)
git tag v1.0.0

# Annotated tag (has message, author, date — recommended for releases)
git tag -a v1.0.0 -m "Release version 1.0.0"

# Tag a specific past commit
git tag -a v0.9.0 abc1234 -m "Beta release"
```

### Viewing Tags

```bash
git tag                    # list all tags
git tag -l "v1.*"          # list tags matching pattern
git show v1.0.0            # see tag details and the commit
```

### Pushing Tags to Remote

```bash
# Tags are NOT pushed by default with git push
git push origin v1.0.0          # push one tag
git push origin --tags          # push ALL tags
```

### Deleting Tags

```bash
git tag -d v1.0.0              # delete local tag
git push origin --delete v1.0.0  # delete remote tag
```

### Edge Case 4 — Checking Out a Tag (Detached HEAD)

```bash
git checkout v1.0.0
# Warning: You are in 'detached HEAD' state
```

You can look around but commits made here belong to no branch. If you want to work from a tag:

```bash
git checkout -b hotfix/from-v1 v1.0.0   # create a branch from the tag ✅
```

### Edge Case 5 — Moving a Tag (Changing What It Points To)

Tags are normally immutable, but you can force-update them:

```bash
git tag -f v1.0.0 abc1234        # move tag to different commit locally
git push origin v1.0.0 --force   # ⚠️ update remote (warn teammates)
```

---

## git worktree — Two Branches at the Same Time

`git worktree` lets you check out multiple branches simultaneously in different folders on your machine. No stashing, no branch switching.

### Basic Usage

```bash
# Create a second working directory for a different branch
git worktree add ../hotfix-work hotfix/critical-fix
# Now you have:
# ~/your-project/        ← feat/your-feature (current)
# ~/hotfix-work/         ← hotfix/critical-fix (new worktree)
```

### Working With It

```bash
# Go to the hotfix work
cd ../hotfix-work
# Make your fix, commit, push — completely isolated

# Meanwhile your main project is untouched in ~/your-project/
cd ../your-project
# Still on feat/your-feature, nothing changed
```

### Removing a Worktree

```bash
# From the main project:
git worktree remove ../hotfix-work
# or
git worktree prune   # clean up any worktrees that are gone
```

### List Worktrees

```bash
git worktree list
# /home/user/your-project      abc1234 [feat/your-feature]
# /home/user/hotfix-work       def5678 [hotfix/critical-fix]
```

### Edge Case 6 — You Can't Check Out the Same Branch in Two Worktrees

```bash
git worktree add ../other-work feat/your-feature
# fatal: 'feat/your-feature' is already checked out
```

Each branch can only be in one worktree at a time.

---

## .gitignore — Properly Ignoring Files

### Basic Patterns

```gitignore
# Ignore a specific file
.env

# Ignore all files with this extension
*.log
*.pem

# Ignore a specific folder and everything in it
node_modules/
dist/
build/

# Ignore everything in a folder but keep the folder itself
logs/*
!logs/.gitkeep

# Ignore files in any subdirectory
**/*.test.js

# Ignore only in the root, not subdirectories
/.env

# Don't ignore this file even if a pattern above would catch it
!src/important.log
```

### Edge Case 7 — File Is Already Tracked, Adding It to .gitignore Does Nothing

If a file was already committed, `.gitignore` is ignored for it. You need to untrack it first:

```bash
# Stop tracking the file but keep it on disk
git rm --cached src/config/secrets.json
git rm --cached -r node_modules/   # for folders

# Then add it to .gitignore
echo "src/config/secrets.json" >> .gitignore
git add .gitignore
git commit -m "chore: untrack secrets file"
```

### Edge Case 8 — Check Why a File Is Being Tracked or Ignored

```bash
# Is this file ignored?
git check-ignore -v src/config/secrets.json
# Shows: .gitignore:3:*.json  src/config/secrets.json ← which rule matched

# Why is this tracked when it should be ignored?
git ls-files src/config/secrets.json
# If it shows up → it's already tracked, .gitignore won't help
```

### Edge Case 9 — Global .gitignore (For Your Machine)

For files that should ALWAYS be ignored on your machine regardless of project (OS files, editor files):

```bash
# Create global gitignore
touch ~/.gitignore_global

# Add your patterns:
# .DS_Store
# Thumbs.db
# .idea/
# .vscode/
# *.swp

# Tell git to use it:
git config --global core.excludesfile ~/.gitignore_global
```

### Edge Case 10 — .gitignore Not Working After Edit

```bash
# Clear git's cache and re-apply .gitignore
git rm -r --cached .
git add .
git commit -m "chore: fix gitignore"
```

---

## Quick Reference

```bash
# clean
git clean -n                        # dry run — see what WOULD be deleted
git clean -f                        # delete untracked files
git clean -fd                       # delete untracked files and folders
git clean -fdx                      # delete everything including ignored ⚠️
git clean -i                        # interactive mode

# tags
git tag v1.0.0                      # lightweight tag
git tag -a v1.0.0 -m "message"      # annotated tag (use this)
git tag                             # list all tags
git push origin --tags              # push all tags to remote
git tag -d v1.0.0                   # delete local tag
git push origin --delete v1.0.0     # delete remote tag
git checkout -b branch-name v1.0.0  # create branch from tag

# worktree
git worktree add ../folder branch   # add second working directory
git worktree list                   # see all worktrees
git worktree remove ../folder       # remove a worktree
git worktree prune                  # clean up gone worktrees

# gitignore
git rm --cached filename            # untrack a file (keep on disk)
git rm --cached -r folder/          # untrack a folder
git check-ignore -v filename        # see which rule is ignoring a file
git ls-files filename               # check if file is tracked
git rm -r --cached . && git add .   # reset gitignore cache
```
