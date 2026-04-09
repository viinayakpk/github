# 16 — git config, Aliases, and Hooks

> Git is configurable. Most people never touch the config.  
> These settings and shortcuts will save you hours.

---

## git config — The Basics

Git config has three levels:

| Level | Flag | Scope | File location |
|---|---|---|---|
| System | `--system` | All users on machine | `/etc/gitconfig` |
| Global | `--global` | Your user account | `~/.gitconfig` |
| Local | `--local` | This repo only | `.git/config` |

Local overrides global overrides system.

### Essential Setup

```bash
# Who you are (required)
git config --global user.name "Your Name"
git config --global user.email "you@example.com"

# Default branch name (use main instead of master)
git config --global init.defaultBranch main

# Default editor for commit messages
git config --global core.editor "code --wait"   # VSCode
git config --global core.editor "nano"          # nano
git config --global core.editor "vim"           # vim

# Always rebase instead of merge on git pull
git config --global pull.rebase true

# Push only the current branch (safer default)
git config --global push.default current

# Auto setup remote tracking on push
git config --global push.autoSetupRemote true
```

### View Your Config

```bash
git config --list                    # all settings
git config --list --global           # global only
git config user.name                 # one specific setting
git config --global --edit           # open global config in editor
```

---

## Git Aliases — Shortcuts for Common Commands

Aliases let you type less. Set them once, use them forever.

### Setting Up Aliases

```bash
# Short status
git config --global alias.st status

# Short checkout
git config --global alias.co checkout

# Short branch
git config --global alias.br branch

# Pretty one-line log
git config --global alias.lg "log --oneline --graph --all"

# Undo last commit, keep files
git config --global alias.undo "reset HEAD~"

# Show staged changes
git config --global alias.staged "diff --staged"

# Last commit details
git config --global alias.last "log -1 HEAD --stat"

# List all aliases
git config --global alias.aliases "config --get-regexp alias"
```

### Using Aliases

```bash
git st          # instead of git status
git co main     # instead of git checkout main
git br          # instead of git branch
git lg          # pretty log graph
git undo        # undo last commit
git staged      # see staged changes
git last        # see last commit
```

### Useful Complex Aliases

```bash
# Show what changed in last N commits
git config --global alias.recent "log --oneline -10"

# Show branches sorted by last commit date
git config --global alias.brs "branch --sort=-committerdate"

# Amend last commit without editing message
git config --global alias.amend "commit --amend --no-edit"

# Stash with untracked files
git config --global alias.save "stash --include-untracked"

# Show files changed in last commit
git config --global alias.changed "show --stat HEAD"
```

---

## Edge Case 1 — Config Per Repo (Override Global)

You use a personal email globally but need a work email for one project:

```bash
cd ~/work/company-project
git config --local user.email "you@company.com"
git config --local user.name "Your Work Name"
```

This only applies to that repo. Global settings unchanged.

---

## Edge Case 2 — Conditional Config (Auto-Switch Based on Folder)

If all your work projects are in `~/work/` and personal in `~/personal/`:

In `~/.gitconfig`:
```ini
[includeIf "gitdir:~/work/"]
  path = ~/.gitconfig-work

[includeIf "gitdir:~/personal/"]
  path = ~/.gitconfig-personal
```

`~/.gitconfig-work`:
```ini
[user]
  email = you@company.com
  name = Work Name
```

---

## Git Hooks — Run Scripts on Git Events

Hooks are scripts that run automatically at specific git events. They live in `.git/hooks/`.

### Common Hooks

| Hook | When it runs | Common use |
|---|---|---|
| `pre-commit` | Before a commit is created | Run linter, tests |
| `commit-msg` | After commit message is written | Validate message format |
| `pre-push` | Before pushing | Run tests |
| `post-merge` | After a merge | Run npm install |
| `pre-rebase` | Before rebasing | Warn/block |

### Creating a Hook

```bash
# Create a pre-commit hook that runs eslint
touch .git/hooks/pre-commit
chmod +x .git/hooks/pre-commit
```

`.git/hooks/pre-commit`:
```bash
#!/bin/sh
echo "Running linter..."
npm run lint
if [ $? -ne 0 ]; then
  echo "Lint failed. Fix errors before committing."
  exit 1
fi
```

Now every `git commit` runs the linter. If it fails, the commit is blocked.

### Creating a commit-msg Hook (Enforce Message Format)

`.git/hooks/commit-msg`:
```bash
#!/bin/sh
MSG=$(cat $1)
PATTERN="^(feat|fix|chore|refactor|docs|test|style): .+"

if ! echo "$MSG" | grep -qE "$PATTERN"; then
  echo "ERROR: Commit message must match: feat|fix|chore|refactor: description"
  echo "Got: $MSG"
  exit 1
fi
```

### Edge Case 3 — Bypassing Hooks (Emergency)

```bash
git commit --no-verify -m "emergency fix"   # skip pre-commit hook
git push --no-verify                         # skip pre-push hook
```

Only use this in genuine emergencies. Don't make it a habit.

### Edge Case 4 — Sharing Hooks With Your Team

Hooks in `.git/hooks/` are local and not committed. To share them:

```bash
# Put hooks in a committed folder
mkdir .githooks
# Copy hooks there

# Tell git to use that folder
git config core.hooksPath .githooks
# Commit .githooks/ and push

# Each team member runs once after cloning:
git config core.hooksPath .githooks
```

---

## Edge Case 5 — Fixing "core.autocrlf" Line Ending Issues

On Windows, files can show as modified even when you didn't change them — due to line ending differences (CRLF vs LF).

```bash
# On Windows — convert to LF on commit, CRLF on checkout
git config --global core.autocrlf true

# On Mac/Linux — convert to LF on commit, leave as-is on checkout
git config --global core.autocrlf input

# Turn it off if it keeps causing issues
git config --global core.autocrlf false
```

---

## Quick Reference

```bash
# config
git config --global user.name "Name"
git config --global user.email "email"
git config --global core.editor "code --wait"
git config --global pull.rebase true
git config --global push.default current
git config --list --global
git config --global --edit

# aliases
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.lg "log --oneline --graph --all"
git config --global alias.undo "reset HEAD~"
git config --global alias.save "stash --include-untracked"
git config --global alias.amend "commit --amend --no-edit"

# hooks
# Location: .git/hooks/pre-commit, commit-msg, pre-push, post-merge
chmod +x .git/hooks/hookname       # make it executable
git commit --no-verify              # bypass hooks (emergency only)
git config core.hooksPath .githooks # use shared hooks folder
```
