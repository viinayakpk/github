# ⚡ Git Cheatsheet — Everything on One Page

---

## Starting Work (Always)
```bash
git checkout main
git pull origin main
git checkout -b feat/your-feature
```

---

## Daily Habit (Every Session)
```bash
git fetch
git rebase origin/main     # or origin/your-base-branch
```

---

## Staging and Committing
```bash
git status                              # always run this first
git add src/specific-file.js           # stage one file
git add src/folder/                    # stage folder
git add src/f1.js src/f2.js            # stage multiple files
git add .                              # stage everything (careful)
git commit -m "feat: clear message"
git commit --amend --no-edit          # add file to last commit silently
git commit --amend -m "new message"   # fix last commit message
git reset HEAD~                        # undo last commit, keep files unstaged
git reset --soft HEAD~1               # undo commit, keep files staged
```

---

## Stash
```bash
git stash                              # tracked files only
git stash --include-untracked          # everything except .gitignored ← use this
git stash --all                        # everything including .gitignored
git stash push -m "name"              # named stash
git stash push src/f1.js src/f2.js    # partial stash — specific files
git stash push --staged               # stash only staged files
git stash --keep-index                # stash unstaged, keep staged
git stash list                         # see all stashes
git stash show stash@{0}              # see files in stash
git stash show -p stash@{0}           # see code diff in stash
git show stash@{0}:src/file.js        # see specific file inside stash
git stash pop                          # restore top stash, remove from list
git stash pop stash@{1}               # pop specific stash
git stash apply stash@{0}             # restore without removing (safer)
git stash drop stash@{0}              # delete specific stash
git stash clear                        # delete ALL stashes ⚠️
git stash branch feat/name stash@{0}  # convert stash to branch
git reflog show stash                  # see stash history (for recovery)
```

---

## Rebase
```bash
git fetch                                       # always first
git rebase origin/main                          # rebase onto main
git rebase origin/vitals-develop                # rebase onto other branch
git rebase origin/main --autostash              # auto stash/pop
git rebase --continue                           # after resolving conflict
git rebase --abort                              # cancel, go back to before
git rebase --skip                               # skip a commit (careful)
git rebase -i HEAD~5                            # interactive — last 5 commits
git rebase -i origin/main                       # interactive — all since main
git reset --hard ORIG_HEAD                      # undo rebase immediately after
```

---

## Push
```bash
git push origin branch-name                     # normal push
git push origin branch-name --force-with-lease  # after rebase ← use this
git push origin branch-name --force             # ❌ never use this
git push origin --delete feat/old-branch        # delete remote branch
```

---

## Conflicts
```bash
git status                           # see conflicted files
git add resolved-file.js             # mark as resolved
git rebase --continue                # continue rebase
git rebase --abort                   # cancel rebase
git merge --abort                    # cancel merge
git cherry-pick --abort              # cancel cherry-pick
git checkout --ours file.js          # keep your version entirely
git checkout --theirs file.js        # keep their version entirely
git rm file.js                       # stage a deletion to resolve
grep -rn "<<<<<<" src/               # check for leftover markers
```

---

## Recovery
```bash
git reflog                                      # full history of everything
git reflog show feat/branch                     # reflog for specific branch
git reflog show stash                           # stash history
git reflog --date=iso                           # with timestamps
git reset --hard ORIG_HEAD                      # undo last pull/merge
git reset --hard HEAD@{3}                       # go back N movements
git reset --hard <hash>                         # go back to specific commit
git checkout <hash> -- path/to/file.js          # recover specific file
git checkout -b recovery-branch <hash>          # create branch from past state
git log --all --oneline -- path/to/file.js      # find commits that had a file
git fsck --no-reflogs | grep commit             # find dangling commits
git fsck --no-reflogs --lost-found              # dump all unreachable objects
git stash apply <hash>                          # apply stash by hash (recovery)
find . -name "filename" 2>/dev/null             # find file on disk
```

---

## Branches
```bash
git branch                           # list local branches
git branch -a                        # list all including remote
git branch -d feat/merged-branch     # delete safely (only if merged)
git branch -D feat/any-branch        # force delete
git push origin --delete feat/old    # delete remote branch
git checkout -b new-branch           # create and switch
git checkout existing-branch         # switch
```

---

## Inspecting
```bash
git log --oneline                           # compact history
git log --oneline -10                       # last 10
git log --all --oneline                     # all branches
git log HEAD..origin/main --oneline         # commits in main not in your branch
git log --all --oneline -- path/file.js     # commits that touched a file
git diff                                    # unstaged changes
git diff --staged                           # staged changes
git diff HEAD origin/main --name-only       # files different from remote main
git diff origin/main HEAD --name-only       # your changes vs main
git show <hash>                             # see a specific commit
git show <hash> --name-only                 # see files in a commit
git status                                  # always, before everything
```

---

## Cherry-Pick
```bash
git cherry-pick abc1234                  # pick one commit onto current branch
git cherry-pick abc1234 def5678          # pick multiple commits
git cherry-pick abc1234..def5678         # pick a range (excludes abc1234)
git cherry-pick abc1234^..def5678        # pick a range (includes abc1234)
git cherry-pick abc1234 --no-commit      # apply changes, don't commit yet
git cherry-pick abc1234 --edit           # pick and edit commit message
git cherry-pick -m 1 abc1234            # pick a merge commit
git cherry-pick --continue               # after resolving conflict
git cherry-pick --abort                  # cancel entirely
git cherry-pick --quit                   # stop but keep applied changes
git reset --hard HEAD~1                  # undo last cherry-pick (if not pushed)
git revert abc1234                       # undo cherry-pick safely (if pushed)
```

---

## Stash List Management
```bash
git stash list                           # see all stashes
git stash show stash@{N}                 # see files in stash N
git stash show -p stash@{N}              # see full code diff
git show stash@{N}:path/to/file.js       # see specific file in stash N
git stash apply stash@{N}                # apply without removing (safe)
git stash drop stash@{N}                 # delete specific stash
git stash clear                          # delete ALL stashes ⚠️
git branch --merged main                 # check which branches are merged
git reflog show stash                    # recover accidentally dropped stash
```

---

## Interactive Rebase Commands (Inside the Editor)
```
pick    p  → keep commit as-is
squash  s  → merge into commit above, edit combined message
fixup   f  → merge into commit above, discard this message
reword  r  → keep commit, edit its message
drop    d  → delete commit entirely
edit    e  → pause to amend the commit
```

---

## Cherry-Pick
```bash
git cherry-pick <hash>                  # single commit
git cherry-pick h1 h2 h3               # multiple specific commits
git cherry-pick first..last             # range (excludes first)
git cherry-pick first^..last            # range (includes first)
git cherry-pick <hash> --no-commit      # apply without committing
git cherry-pick <hash> --edit           # apply with custom message
git cherry-pick -m 1 <merge-hash>       # cherry-pick a merge commit
git cherry-pick --continue              # after resolving conflict
git cherry-pick --skip                  # skip one commit in a range
git cherry-pick --abort                 # cancel everything
git revert <hash>                       # undo safely (creates new commit)
git cherry <hash>                       # check if commit already in branch
```

---

## The 10 Golden Rules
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

## Cherry-Pick
```bash
git cherry-pick abc1234                      # apply one commit to current branch
git cherry-pick abc1234 def5678              # apply multiple commits
git cherry-pick abc1234..def5678             # apply a range
git cherry-pick --no-commit abc1234          # apply without committing
git cherry-pick --continue                   # after resolving conflict
git cherry-pick --abort                      # cancel
git cherry-pick -x abc1234                   # add source reference to message
```

---

## Undo
```bash
git revert <hash>                    # safe undo — creates new commit
git revert -m 1 <merge-hash>         # revert a merge commit
git reset --soft HEAD~1              # undo commit, keep staged
git reset HEAD~1                     # undo commit, unstage files
git reset --hard HEAD~1              # undo commit + delete changes ⚠️
git reset --hard ORIG_HEAD           # undo last pull/merge
git restore src/file.js              # discard uncommitted file changes
git restore --staged src/file.js     # unstage a file
git restore .                        # discard ALL uncommitted changes ⚠️
git checkout <hash> -- src/file.js   # restore file to past version
```

---

## bisect and blame
```bash
git bisect start                     # start bug hunt
git bisect bad                       # current state is broken
git bisect good abc1234              # this commit was good
git bisect skip                      # skip untestable commit
git bisect run npm test              # automate with test script
git bisect reset                     # done, go back
git blame src/file.js                # who wrote every line
git blame -L 10,25 src/file.js       # specific line range
git log -S "string" --oneline        # find when string was added/removed
```

---

## git clean
```bash
git clean -n                         # dry run — see what would be deleted
git clean -f                         # delete untracked files
git clean -fd                        # delete untracked files + folders
git clean -fdx                       # delete everything including ignored ⚠️
git clean -i                         # interactive mode
```

---

## Tags
```bash
git tag -a v1.0.0 -m "Release"      # annotated tag
git tag                              # list all tags
git push origin --tags               # push all tags
git tag -d v1.0.0                    # delete local tag
git push origin --delete v1.0.0      # delete remote tag
git checkout -b branch v1.0.0        # branch from a tag
```

---

## Advanced log
```bash
git log --oneline --graph --all      # visual branch graph
git log --grep="keyword" --oneline   # search by message
git log --author="name" --oneline    # search by author
git log --after="2024-01-01"         # search by date
git log --oneline -- src/file.js     # commits touching a file
git log -S "string" --oneline        # commits adding/removing string
git log main..feat/branch --oneline  # commits in branch not in main
```

---

## Advanced diff
```bash
git diff --staged                    # staged changes
git diff HEAD                        # all changes since last commit
git diff main feat/branch --stat     # stats between branches
git diff main feat/branch --name-only  # file names only
git diff -w                          # ignore whitespace
git diff --word-diff                 # word-level diff
git show abc1234 --stat              # stats for a commit
git show abc1234:src/file.js         # file as it was in a commit
```

---

## Config and Aliases
```bash
git config --global user.name "Name"
git config --global user.email "email"
git config --global pull.rebase true
git config --global push.default current
git config --global alias.st status
git config --global alias.lg "log --oneline --graph --all"
git config --global alias.undo "reset HEAD~"
git config --global alias.save "stash --include-untracked"
git config --list --global
```
