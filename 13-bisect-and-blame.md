# 13 — Finding Bugs — bisect and blame

> "Something broke. I don't know when. I don't know which commit."  
> git bisect finds the exact commit that introduced the bug.  
> git blame tells you who wrote every line.

---

## git bisect — Binary Search for the Bug

`git bisect` does a binary search through your commit history. You tell it "good" and "bad" and it checks out commits in the middle for you to test. It narrows down the culprit commit in O(log n) steps.

### Basic Workflow

```bash
# Step 1 — Start bisect
git bisect start

# Step 2 — Tell it the current commit is BAD (bug exists)
git bisect bad

# Step 3 — Tell it a known good commit (before the bug)
git bisect good abc1234   # a commit you know worked
# or go back in time:
git bisect good HEAD~50   # 50 commits ago was fine

# Git checks out a commit in the middle
# Step 4 — Test your app. Does the bug exist here?

# If YES (bug exists here):
git bisect bad

# If NO (bug does not exist here):
git bisect good

# Git checks out another middle commit
# Repeat until git says:
# abc1234 is the first bad commit
```

### Step 5 — Finish and Go Back

```bash
git bisect reset   # go back to original branch/commit ✅
```

---

## Edge Case 1 — Skipping a Commit You Can't Test

Some commits don't compile or are broken for unrelated reasons. Skip them:

```bash
git bisect skip   # skip the current commit, try another
```

---

## Edge Case 2 — Automating bisect With a Script

If you have a test script that returns 0 for pass and non-zero for fail:

```bash
git bisect start
git bisect bad HEAD
git bisect good abc1234
git bisect run npm test          # or any test command
# Git automatically bisects using the test result
git bisect reset
```

---

## Edge Case 3 — Bisect a Specific File

If you know the bug is in one file:

```bash
git bisect start
git bisect bad
git bisect good abc1234
# Then manually test only that file at each step
```

---

## Edge Case 4 — Found the Bad Commit — Now What?

```bash
# Git tells you: "abc1234 is the first bad commit"
# See what that commit changed:
git show abc1234
git show abc1234 --stat   # just the file names

# See who made it:
git log --format="%an %ae %ai" abc1234

# Fix it:
git revert abc1234   # or fix manually
git bisect reset
```

---

## git blame — Who Wrote This Line?

`git blame` shows you the **author, commit hash, and date** for every single line in a file.

```bash
git blame src/app.js
```

Output:
```
abc1234 (Vinayak 2024-01-15) const port = process.env.PORT;
def5678 (Alice   2024-01-10) const host = process.env.HOST;
ghi9012 (Bob     2023-12-20) app.listen(port, host);
```

---

## Useful blame Options

```bash
# Show blame with line numbers
git blame -n src/app.js

# Blame a specific range of lines
git blame -L 10,25 src/app.js   # lines 10-25 only

# Blame at a specific commit (how it looked then)
git blame abc1234 src/app.js

# Ignore whitespace changes
git blame -w src/app.js

# Show the full commit hash
git blame --abbrev=40 src/app.js
```

---

## Edge Case 5 — "git blame Says It's Me But I Didn't Write This"

You used `--amend` or `rebase -i` and your name got attached to a commit you only touched.

To see the ORIGINAL author before the amend:
```bash
git log --follow --diff-filter=A src/app.js
# Shows the commit that ADDED the file originally
```

---

## Edge Case 6 — Finding When a Line Was Deleted

`git blame` only shows current lines. To find when a line was removed:

```bash
# Search all commits for when a specific string disappeared
git log -S "the string that was deleted" --oneline
# Shows all commits that added or removed that string

# See the actual diff:
git log -S "the string" -p   # shows the full patch
```

---

## Edge Case 7 — Blame Across File Renames

If a file was renamed, blame stops at the rename. Use `-C` to follow across renames:

```bash
git blame -C -C src/app.js
# Traces code across file renames and moves
```

---

## Quick Reference

```bash
# bisect
git bisect start                     # start bisect
git bisect bad                       # current commit is bad
git bisect bad HEAD                  # explicitly mark HEAD as bad
git bisect good abc1234              # this commit was good
git bisect good HEAD~50              # 50 commits ago was good
git bisect skip                      # skip untestable commit
git bisect run <command>             # automate with a script
git bisect reset                     # done — go back to original
git bisect log                       # see bisect history

# blame
git blame src/file.js                # who wrote every line
git blame -L 10,25 src/file.js       # specific lines only
git blame -w src/file.js             # ignore whitespace
git blame abc1234 src/file.js        # blame at specific commit
git log -S "string" --oneline        # find when a string was added/removed
git log -S "string" -p               # with full diff
```
