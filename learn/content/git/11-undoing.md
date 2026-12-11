---
course: git
module: undoing
title: Undoing things
level: Part 4: Recovery and advanced
icon: ↩️
tagline: restore, reset soft/mixed/hard, revert, amend, and which are safe on shared branches
order: 211
---
=== lesson: which-undo | restore vs reset vs revert: which one?
> **In one sentence:** `restore` undoes uncommitted changes to files, `reset` moves your branch back (rewriting your local history), and `revert` adds a new commit that cancels an old one (safe on shared branches).

## Pick by situation

```mermaid
flowchart TD
  Q1{"Is the change committed?"} -->|No| Q2{"Staged?"}
  Q2 -->|"Yes, unstage it"| R1["git restore --staged file"]
  Q2 -->|"Throw the edit away"| R2["git restore file"]
  Q1 -->|Yes| Q3{"Pushed to a shared branch?"}
  Q3 -->|Yes| R3["git revert commit"]
  Q3 -->|"No, only local or my own branch"| Q4{"What do you want?"}
  Q4 -->|"Fix the last commit"| R4["git commit --amend"]
  Q4 -->|"Uncommit, keep changes"| R5["git reset --soft or --mixed"]
  Q4 -->|"Erase commits and changes"| R6["git reset --hard"]
```

| Command | Undoes | Rewrites history? | Safe after pushing to a shared branch? |
|---|---|---|---|
| `git restore <file>` | uncommitted edits | no | n/a (nothing committed) |
| `git commit --amend` | the last commit (replaces it) | yes | no |
| `git reset` | commits (moves the branch back) | yes | no |
| `git revert` | a commit's effect, by adding an opposite commit | no | **yes** |

"Rewrites history" means commits others may have get replaced or removed. On your own unshared work that's fine. On `development`, `staging-stable` or `main`, use `revert`.

=== lesson: reset-soft-mixed-hard | reset --soft, --mixed, --hard
> **In one sentence:** `git reset <commit>` moves your current branch to that commit; `--soft`, `--mixed` and `--hard` decide whether the index and working tree are also reset to match.

## What each mode moves

Start: you're on `feature` at C, and you run `git reset <mode> A`.

```text
             branch (HEAD)     index               working tree
--soft       moves to A        unchanged (C's)     unchanged
--mixed      moves to A        reset to A          unchanged          ← the default
--hard       moves to A        reset to A          reset to A         ← edits gone
```

Before and after (any mode), the branch label moves back:

```mermaid
gitGraph
  commit id: "A"
  commit id: "B"
  commit id: "C"
```

```mermaid
gitGraph
  commit id: "A"
```

B and C aren't deleted; nothing points at them any more (the reflog still does).

- **`--soft`**: commits undone, their changes **staged**. Use it to re-commit differently ("squash my last 3 commits into one": `git reset --soft HEAD~3`, then `git commit`).
- **`--mixed`** (default): commits undone, changes kept in your files but **unstaged**. Use it to redo which files go in which commit.
- **`--hard`**: commits undone **and** your working tree and index reset. Any uncommitted edits are destroyed.

## Common uses

```bash
git reset --soft HEAD~1
git reset HEAD~1
git reset --hard origin/feature
git reset --hard ORIG_HEAD
```

- Undo the last commit but keep its changes staged, or (default) unstaged.
- Make your branch exactly match the server's copy, throwing away local commits and edits.
- Undo a merge, rebase or reset you just did (`ORIG_HEAD` is where the branch was before it).

> **Danger zone:** `git reset --hard` throws away uncommitted changes permanently; commits it "removes" are recoverable through `git reflog` for weeks, but unstaged edits are not. Before a hard reset, run `git status`; if anything matters, `git stash` it first. And never reset a shared branch and force-push it: Module 13 shows what that does to everyone else.

=== lesson: revert-and-amend | revert and commit --amend
> **In one sentence:** `revert` cancels a commit with a new opposite commit, which is safe everywhere, while `--amend` replaces your last commit and is safe only before you've pushed it.

## git revert

```bash
git revert a1b2c3d
git revert --no-edit a1b2c3d
git revert -m 1 <merge-commit>
git revert a1b2c3d..f4e5d6c
```

- Creates a **new** commit whose change is the exact opposite of `a1b2c3d`. History only grows; nobody's copy breaks.
- `--no-edit`: accept the default message "Revert '…'".
- `-m 1`: to revert a merge commit (a whole merged PR), relative to parent 1. Azure DevOps's **Revert** button on a completed PR does this and opens a PR with it.
- Ranges revert several commits, newest first, one revert commit each.

B introduced a bug; R is its revert, added on top:

```mermaid
gitGraph
  commit id: "A"
  commit id: "B"
  commit id: "C"
  commit id: "R" type: REVERSE
```

**Common mistake:** reverting a merged PR, then later re-merging the same branch and finding the changes don't come back. Git considers those commits already merged (and then reverted). To bring the work back, **revert the revert** (`git revert <revert-commit>`), then merge any new commits.

## git commit --amend

```bash
git commit --amend -m 'Fix login redirect when next is missing'
git add forgotten.js
git commit --amend --no-edit
```

- Replaces the last commit with a new one: new message and/or the current index added in.
- `--no-edit`: keep the message, just add the staged changes.

```text
before:  A ── B ── C          (C has a typo)
after:   A ── B ── C'         (C replaced; C only in the reflog)
```

> **Danger zone:** amending a commit you've already pushed rewrites it. If it's only on your own feature branch, push with `--force-with-lease`. If it's on a shared branch, don't amend: make a new commit instead.

## Try it: soft vs hard reset

```bash
cd ~/git-lab && git init -b main lab11 && cd lab11
echo 1 > f.txt && git add f.txt && git commit -qm 'one'
echo 2 >> f.txt && git commit -qam 'two'
echo 3 >> f.txt && git commit -qam 'three'
git reset --soft HEAD~2
git status -s
git log --oneline
git commit -qm 'two and three together'
git log --oneline
git reset --hard HEAD~1
cat f.txt
git reflog -3
```

What you should see:

```text
M  f.txt
1a2b3c4 (HEAD -> main) one
5e6f7a8 (HEAD -> main) two and three together
1a2b3c4 one
HEAD is now at 1a2b3c4 one
1
1a2b3c4 (HEAD -> main) HEAD@{0}: reset: moving to HEAD~1
5e6f7a8 HEAD@{1}: commit: two and three together
1a2b3c4 (HEAD -> main) HEAD@{2}: reset: moving to HEAD~2
```

`--soft` kept the changes staged so you could re-commit them as one. `--hard` erased them from your files, but the reflog still lists `5e6f7a8`: `git reset --hard 5e6f7a8` would bring it back.

## Self-check

1. A bad commit is already on `development` on the server. Reset or revert?
2. What's the difference between `git reset --soft HEAD~1` and `git reset --hard HEAD~1`?
3. You reverted a merged PR. Later you merge the same branch again, but the changes don't appear. Why, and what's the fix?

<details>
<summary>Answers</summary>

1. Revert. It adds an undo commit without rewriting the shared branch.
2. Both move the branch back one commit. `--soft` keeps that commit's changes staged; `--hard` also wipes the index and working tree, so the changes (and any other uncommitted edits) are gone from your files.
3. Git still sees the PR's commits as merged (the revert undid their effect, not their history). Revert the revert commit, then merge.

</details>
