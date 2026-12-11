---
course: git
module: merging
title: Merging
level: Part 3: Merge, rebase, cherry-pick
icon: 🔀
tagline: Fast-forward, three-way merge, conflicts, and previewing with merge-tree
order: 207
---
=== lesson: fast-forward-vs-true-merge | Fast-forward vs a true merge
> **In one sentence:** if your branch hasn't moved since the other branched off, Git just slides the label forward (fast-forward); otherwise it creates a merge commit with two parents.

## Fast-forward

You're on `main` and merge `feature`, and `main` has no new commits since `feature` branched off:

Before:

```mermaid
gitGraph
  commit id: "A"
  commit id: "B"
  branch feature
  checkout feature
  commit id: "C"
  commit id: "D"
```

```bash
git switch main
git merge feature
```

After: no new commit. `main` simply moves forward to D, because D already contains everything `main` had.

```text
A ── B ── C ── D      main, feature both → D
```

Git prints `Fast-forward`. History stays a straight line.

## A true merge

If `main` *has* moved (commit E), Git can't slide the label; it has to combine two lines of work. It creates a **merge commit** M with parents E and D:

```mermaid
gitGraph
  commit id: "A"
  commit id: "B"
  branch feature
  checkout feature
  commit id: "C"
  commit id: "D"
  checkout main
  commit id: "E"
  merge feature id: "M"
```

## --no-ff and --ff-only

```bash
git merge --no-ff feature
git merge --ff-only feature
```

- `--no-ff`: always create a merge commit, even when a fast-forward was possible. Teams use it so every feature appears as one merge in history ("Merged PR 123"), easy to find and to revert as a unit. Azure DevOps's default PR merge type ("Merge (no fast forward)") does this.
- `--ff-only`: only fast-forward; if a merge commit would be needed, stop with an error. Good for updating a local copy of a shared branch: `git switch development && git merge --ff-only origin/development`.

**What a merge changes:** a new merge commit (unless fast-forward), the current branch moves to it, and the working tree and index update. The merged branch (`feature`) doesn't move.

**Common mistake:** merging in the wrong direction. `git merge X` always brings X **into the branch you're on**. Check `git status -sb` first. To undo a merge you haven't pushed: `git reset --hard ORIG_HEAD` (Git saves the pre-merge position in `ORIG_HEAD`). If you've already pushed it, use `git revert -m 1 <merge>` (Module 11).

=== lesson: three-way-merge | The merge base and three-way merge
> **In one sentence:** Git merges by comparing both branch tips with their last common ancestor (the merge base), taking each side's changes, and only stopping when both sides changed the same lines.

## The merge base

The **merge base** is the most recent commit both branches share, where they diverged. In the picture above it's B.

```bash
git merge-base main feature
```

prints its hash.

## Three-way merge

Git looks at **three** versions of each file: the merge base, your side, their side.

```text
                 base (B)
                 /      \
      ours (main: E)    theirs (feature: D)
```

For each part of each file:

| base → ours | base → theirs | result |
|---|---|---|
| unchanged | unchanged | keep it |
| changed | unchanged | take ours |
| unchanged | changed | take theirs |
| changed the same way | changed the same way | take it once |
| changed | changed differently | **conflict** |

That's why most merges need no help: people usually edit different files or different parts of a file. Conflicts only appear when both sides changed the **same lines** (or one side edited a file the other deleted).

It also explains a surprise: if one side **reverted** a change that the other side still has, the merge base decides. "Ours reverted it, theirs didn't touch it since the base" means the revert wins. Module 19 shows why this matters when merging a promotion branch back.

=== lesson: merge-conflicts | Merge conflicts
> **In one sentence:** a conflict means both sides changed the same lines; you decide the final text, remove the markers, `git add` the file, and finish with `git commit` (or back out with `git merge --abort`).

## What you see

```text
Auto-merging app.txt
CONFLICT (content): Merge conflict in app.txt
Automatic merge failed; fix conflicts and then commit the result.
```

The merge is now **in progress**: Git has merged everything it could, staged it, and left conflicted files with markers. `git status` lists them under "Unmerged paths".

## Reading conflict markers

```text
<<<<<<< HEAD
redirect('/dashboard');
=======
redirect(next || '/home');
>>>>>>> feature
```

- Between `<<<<<<< HEAD` and `=======`: **ours**, the branch you're on.
- Between `=======` and `>>>>>>> feature`: **theirs**, the branch you're merging in.

With `merge.conflictStyle zdiff3` (recommended in the setup), you also see the **base**, which shows what each side actually changed:

```text
<<<<<<< HEAD
redirect('/dashboard');
||||||| c664d7b
redirect('/home');
=======
redirect(next || '/home');
>>>>>>> feature
```

Now it's clear: we changed the path, they added `next ||`. The right answer is probably both: `redirect(next || '/dashboard');`.

## Resolving

1. Edit the file to the final text you want. "Keeping both sides" means combining their intent, not pasting both lines. Delete every marker line.
2. Mark it resolved by staging it: `git add app.txt`.
3. When every file is resolved, finish: `git commit` (Git prepares the merge message) or `git merge --continue`.

```bash
git status
git add app.txt
git commit --no-edit
```

Shortcuts for a whole file: `git checkout --ours app.txt` or `--theirs` take one side completely (then `git add`). Use them only when you're sure one side is entirely right; lock files (`package-lock.json`) are often best regenerated instead (`npm install`, then `git add`).

VS Code shows **Accept Current / Accept Incoming / Accept Both** buttons and a 3-way merge editor. "Current" is ours and "Incoming" is theirs.

## Backing out

```bash
git merge --abort
```

Returns everything to exactly how it was before `git merge`. Safe at any point before you commit the merge.

> **Danger zone:** committing a file that still contains `<<<<<<<` markers. It compiles badly or, worse, ships. Search before committing: `git diff --check` warns about leftover markers, and so does a pre-commit hook. If you already committed and haven't pushed, fix the file and `git commit --amend`; if pushed, fix it in a new commit.

## Try it: make and fix a conflict

```bash
cd ~/git-lab && git init -b main lab7 && cd lab7
printf 'a\nb\nc\n' > app.txt && git add app.txt && git commit -qm 'base'
git switch -q -c feature && printf 'a\nbee\nc\n' > app.txt && git commit -qam 'feature edits b'
git switch -q main && printf 'a\nB\nc\n' > app.txt && git commit -qam 'main edits b'
git -c merge.conflictStyle=zdiff3 merge feature
cat app.txt
git status -s
printf 'a\nBee\nc\n' > app.txt
git add app.txt
git commit -q --no-edit
git log --oneline --graph
```

What you should see:

```text
Auto-merging app.txt
CONFLICT (content): Merge conflict in app.txt
Automatic merge failed; fix conflicts and then commit the result.
a
<<<<<<< HEAD
B
||||||| 1a2b3c4
b
=======
bee
>>>>>>> feature
c
UU app.txt
*   7e8f9a0 (HEAD -> main) Merge branch 'feature'
|\
| * 5c6d7e8 (feature) feature edits b
* | 4b5c6d7 main edits b
|/
* 1a2b3c4 base
```

`UU` means "unmerged, both modified". After you write the combined line and `git add`, the commit finishes the merge.

=== lesson: preview-with-merge-tree | Preview a merge with merge-tree
> **In one sentence:** `git merge-tree --write-tree A B` performs the merge in memory and tells you whether it would conflict, without touching your branch, index or files.

## Why preview?

Before promoting work (say `development` into `staging-stable`) you want to know: will it conflict, and in which files? Doing a real merge just to find out means switching branches and aborting. `merge-tree` answers without touching anything. It needs Git 2.38 or newer.

```bash
git fetch
git merge-tree --write-tree --name-only origin/staging-stable origin/development
echo $?
```

- `--write-tree`: do a real three-way merge, writing the result only to the object database.
- `--name-only`: list conflicted files by name only.
- The exit code (`echo $?`) is **0** for a clean merge and **1** if there are conflicts.

Clean merge, exit 0: it prints just one line, the hash of the merged tree.

```text
96bf85421672f91b7928e0473cb5234290cfee9c
```

Conflicts, exit 1: the tree hash, the conflicted files, then the messages a real merge would print.

```text
0726bc808ee56ded81907618a16ea6634c7eab7c
app.txt

Auto-merging app.txt
CONFLICT (content): Merge conflict in app.txt
```

**What it changes:** nothing you'd notice. It adds a few unreferenced objects that garbage collection removes later. Your branches, HEAD, index and working tree are untouched.

You can also preview a cherry-picked promotion branch before opening a PR: `git merge-tree --write-tree --name-only origin/staging-stable promote/pr-123`.

## Self-check

1. `main` hasn't moved since `feature` branched. What does `git merge feature` do, and what changes with `--no-ff`?
2. Both sides edited different lines of the same file. Conflict?
3. In a conflict block, which side is between `<<<<<<< HEAD` and `=======`?

<details>
<summary>Answers</summary>

1. It fast-forwards: `main` moves to `feature`'s tip, with no new commit. `--no-ff` forces a merge commit with two parents anyway.
2. Usually not. Git merges changes to different lines automatically. Conflicts happen when both sides changed the same lines, or lines right next to each other.
3. Ours: the branch you were on when you ran `git merge`. Theirs is between `=======` and `>>>>>>>`.

</details>
