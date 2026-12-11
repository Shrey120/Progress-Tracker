---
course: git
module: three-areas
title: The three areas
level: Part 1: Foundations
icon: 🗂️
tagline: Working tree, index, HEAD, and status, add, commit, diff, restore
order: 202
---
=== lesson: working-tree-index-head | Working tree, index and HEAD
> **In one sentence:** your files go through three places (what you're editing, what you've marked for the next commit, and the last commit), and almost every Git command moves content between them.

## The three areas

```text
   working tree              index (staging area)            HEAD
   ────────────              ────────────────────            ────
   the files on disk         the snapshot you're             the last commit on
   that you edit             building for the next commit    your current branch

        │   git add  ───────────►  │                               │
        │                          │   git commit  ─────────────►  │
        │  ◄─── git restore ────   │                               │
        │                          │  ◄── git restore --staged ──  │
```

- **Working tree** (or working directory): the actual files in your project folder. Your editor changes these.
- **Index**, also called the **staging area**: a draft of the next commit. It starts as a copy of HEAD; `git add` copies files from the working tree into it.
- **HEAD**: the commit you're currently on (normally the latest commit of your current branch). It's read-only history.

A commit is a snapshot **of the index**, not of your working tree. That's why you `add` before you `commit`, and why a file you edited but didn't add isn't in the commit.

## Why have a staging area at all?

It lets you build a commit deliberately:

- You fixed a bug *and* left debug logs in two files. Stage only the fix, commit it, and keep the logs out.
- You changed one file in two unrelated ways. `git add -p` lets you stage part of a file (it asks about each change, or "hunk").

Most commands in this module are really just "compare two of the three areas" or "copy from one area to another".

## Each file's state

Git labels every file by comparing the three areas:

| State | Meaning |
|---|---|
| **untracked** | in the working tree but never added; Git ignores it in commits |
| **unmodified** | same in all three areas |
| **modified** | working tree differs from the index |
| **staged** | index differs from HEAD (it will be in the next commit) |

A file can be both staged *and* modified: you added it, then edited it again. The commit will contain the version you added, not the latest edit.

=== lesson: status-add-commit | status, add and commit
> **In one sentence:** `status` shows how the three areas differ, `add` copies working-tree files into the index, and `commit` saves the index as a new snapshot and moves your branch to it.

## git status

```bash
git status
```

It compares the areas and groups files:

```text
On branch main
Changes to be committed:            ← index differs from HEAD (staged)
        modified:   app.js
Changes not staged for commit:      ← working tree differs from index
        modified:   README.md
Untracked files:                    ← not tracked at all
        notes.txt
```

The short form is easier to scan once you know the columns:

```bash
git status -sb
```

```text
## main...origin/main [ahead 1]
M  app.js
 M README.md
?? notes.txt
```

Column 1 is index vs HEAD, column 2 is working tree vs index. `M ` (M in column 1) = staged, ` M` (M in column 2) = modified but not staged, `??` = untracked. The first line shows the branch and how it compares with its upstream (Module 6).

## git add

```bash
git add app.js
git add src/
git add -p
git add -A
```

- `git add <file or folder>` copies those files from the working tree into the index.
- `-p` (patch) walks through each change and asks whether to stage it: `y` yes, `n` no, `s` split it smaller, `q` quit.
- `-A` stages everything: new, changed and deleted files in the whole repo.

**What changes:** only the index. The working tree, HEAD and branches are untouched.

**Common mistake:** `git add .` or `-A` picks up files you didn't mean to commit (`.env`, build output, a 200 MB log). Check `git status` before committing; add such files to `.gitignore`. To unstage: `git restore --staged <file>`.

## git commit

```bash
git commit -m 'Fix login redirect'
git commit
git commit -am 'Fix login redirect'
```

- `-m` gives the message inline; without it, Git opens your editor.
- `-a` stages every **already-tracked** modified file first, then commits. It never adds untracked files.

Before and after:

```mermaid
gitGraph
  commit id: "A"
  commit id: "B"
```

```mermaid
gitGraph
  commit id: "A"
  commit id: "B"
  commit id: "C"
```

**What changes:** a new commit C is created from the index with parent B; the current branch (`main`) moves to C; HEAD follows because it points at `main`. The working tree and index stay as they were (they now match C).

**Common mistake:** committing with a typo in the message, or forgetting a file. If you haven't pushed yet, fix it with `git commit --amend` (Module 11).

## Try it: watch the three areas

```bash
cd ~/git-lab && git init -b main lab2 && cd lab2
printf 'line 1\n' > notes.txt
git status -s
git add notes.txt
git status -s
printf 'line 2\n' >> notes.txt
git status -s
git commit -m 'Add notes'
git status -s
git show --stat HEAD
```

What you should see, step by step:

```text
?? notes.txt
A  notes.txt
AM notes.txt
[main (root-commit) 5d1c0aa] Add notes
 1 file changed, 1 insertion(+)
 M notes.txt
```

`AM` means "added to the index, and modified again since". The commit contains only `line 1`, the version that was in the index, which is why `notes.txt` still shows as modified afterwards. `git show --stat HEAD` confirms the commit has 1 insertion.

=== lesson: diff-and-diff-staged | diff and diff --staged
> **In one sentence:** `git diff` compares the working tree with the index, and `git diff --staged` compares the index with HEAD, so between them you see everything that will or won't go into the next commit.

## Which diff compares what

```text
   working tree  ◄──── git diff ────►  index  ◄──── git diff --staged ────►  HEAD
         ◄────────────────────── git diff HEAD ──────────────────────────────►
```

```bash
git diff
git diff --staged
git diff HEAD
git diff main feature
git diff --stat
```

- `git diff`: unstaged changes (what `git add` would add).
- `git diff --staged` (same as `--cached`): staged changes (what `git commit` would commit).
- `git diff HEAD`: everything changed since the last commit, staged or not.
- `git diff A B`: between two commits or branches.
- `--stat`: a summary of files and line counts instead of full changes.

**Common mistake:** running `git diff`, seeing nothing, and concluding there are no changes. If you've already staged everything, plain `git diff` is empty; use `git diff --staged` or `git status`.

## Reading a diff

```text
diff --git a/app.js b/app.js
--- a/app.js
+++ b/app.js
@@ -10,3 +10,4 @@ function login(user) {
   const token = sign(user);
-  redirect('/home');
+  redirect(next || '/home');
+  audit(user);
 }
```

- `a/` is the old side, `b/` the new.
- `@@ -10,3 +10,4 @@` means "old lines 10–12, new lines 10–13". The text after it is just context (the nearest function).
- Lines starting with `-` were removed, `+` were added, and a space means unchanged context.

=== lesson: restore | restore: discarding and unstaging
> **In one sentence:** `git restore` copies a file back from the index (discard your edits) or from HEAD (unstage it), and it's the safe modern replacement for those uses of `checkout` and `reset`.

## The two directions

```bash
git restore app.js
git restore --staged app.js
git restore --staged --worktree app.js
git restore --source=HEAD~2 app.js
```

- `git restore <file>`: copy the file **from the index into the working tree**, throwing away unstaged edits.
- `--staged`: copy the file **from HEAD into the index**, unstaging it. Your edits stay in the working tree.
- `--staged --worktree`: both at once; the file goes back to exactly what HEAD has.
- `--source=<commit>`: take the file from any commit instead (here, two commits back).

What changes: only the files you name, in the area you name. Branches and HEAD never move.

> **Danger zone:** `git restore <file>` (without `--staged`) permanently discards uncommitted edits to that file. Git never saved them, so the reflog can't bring them back. Your editor's local history (VS Code: Timeline view) is the only hope. If unsure, run `git stash` first (Module 10) or copy the file.

## Older equivalents

You'll see these in older answers; they do the same thing:

| Old | New |
|---|---|
| `git checkout -- app.js` | `git restore app.js` |
| `git reset HEAD app.js` | `git restore --staged app.js` |
| `git checkout HEAD~2 -- app.js` | `git restore --source=HEAD~2 --staged --worktree app.js` |

## Try it: unstage and discard

Continue in `lab2` from the previous Try it (`notes.txt` has an unstaged `line 2`).

```bash
cd ~/git-lab/lab2
git add notes.txt
git status -s
git restore --staged notes.txt
git status -s
git restore notes.txt
git status -s
cat notes.txt
```

What you should see:

```text
M  notes.txt
 M notes.txt
line 1
```

The first `restore --staged` moved the change out of the index (M moves from column 1 to column 2). The second `restore` threw it away, so `status` prints nothing and the file is back to the committed `line 1`.

## Self-check

1. You edited `a.js`, ran `git add a.js`, then edited it again. Which version does `git commit` save?
2. `git diff` shows nothing, but `git status` lists a modified file. Why?
3. What's the difference between `git restore a.js` and `git restore --staged a.js`?

<details>
<summary>Answers</summary>

1. The version from when you ran `git add`. Commits are made from the index, not the working tree.
2. The change is already staged. `git diff` compares the working tree with the index; use `git diff --staged` to see staged changes.
3. `git restore a.js` discards your unstaged edits (index → working tree, destructive). `--staged` only unstages (HEAD → index); your edits stay on disk.

</details>
