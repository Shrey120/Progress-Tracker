---
course: git
module: branches
title: Branches are just pointers
level: Part 1: Foundations
icon: 🏷️
tagline: HEAD, detached HEAD, branch, switch and checkout
order: 204
---
=== lesson: what-a-branch-is | What a branch really is
> **In one sentence:** a branch is a movable label holding one commit hash; committing moves the label forward, and nothing about the commits themselves "belongs" to a branch.

## A branch is a sticky note

You saw it in Module 1: `.git/refs/heads/main` is a file containing one commit hash. That's all a branch is: a **name pointing at a commit**.

```text
  A ── B ── C        main    → C
            │        feature → C
            └── (both labels on the same commit)
```

Creating a branch writes one tiny file. It doesn't copy any code, which is why branches in Git are instant and cheap.

## Committing moves the current branch

When you commit, Git makes the new commit and moves **the branch you're on** to it. Other branches stay where they were.

Before (on `feature`, both at C):

```mermaid
gitGraph
  commit id: "A"
  commit id: "B"
  commit id: "C"
  branch feature
  checkout feature
```

After one commit on `feature`:

```mermaid
gitGraph
  commit id: "A"
  commit id: "B"
  commit id: "C"
  branch feature
  checkout feature
  commit id: "D"
```

`main` still points at C; `feature` moved to D.

## Commits don't belong to branches

People say "commit C is on `main`", but strictly C is just reachable from `main`. In the picture above, A, B and C are reachable from *both* `main` and `feature`. Delete the `feature` label and D still exists in the database; it just has no name pointing to it (Module 12 shows how to find it again).

This explains a lot of confusing behaviour:

- "Deleting a branch deleted my work": no, it deleted a label. The commits stay for weeks and the reflog can find them.
- "Merged branches still show my commits on both": both labels can reach them.
- Squash-merging a PR (Module 19) makes a *new* commit, so the original commits are reachable only from the feature branch.

=== lesson: head-and-detached-head | HEAD and detached HEAD
> **In one sentence:** HEAD is "where you are", normally pointing at a branch name; if it points straight at a commit instead, you're in detached HEAD, and new commits there have no branch holding them.

## HEAD points at a branch

**HEAD** is Git's "you are here" marker. Normally it points at a branch name, and the branch points at a commit:

```text
HEAD ──► main ──► C
```

`.git/HEAD` contains `ref: refs/heads/main`. When you commit, `main` moves, and HEAD comes along because it points at `main`.

## Detached HEAD

If you switch to a commit, a tag or a remote-tracking branch directly, HEAD points at **a commit, not a branch**:

```bash
git switch --detach 4e3d2c1
git checkout v1.2.0
git checkout origin/main
```

```text
HEAD ──► B          main ──► C
```

Git warns you with "You are in 'detached HEAD' state". It's perfectly fine for looking around, running old code or bisecting.

The risk: if you commit here, the new commit is reachable only from HEAD. Switch away and nothing points to it any more.

X is held only by HEAD:

```mermaid
gitGraph
  commit id: "A"
  commit id: "B"
  branch detached
  checkout detached
  commit id: "X"
  checkout main
  commit id: "C"
```

**Common mistake:** committing a fix in detached HEAD, switching branches, and "losing" it. Git even prints the hash when you leave.

**Recover:** give it a name before or after leaving:

```bash
git switch -c rescue-fix
```

If you already switched away, find the hash with `git reflog` (Module 12), then `git branch rescue-fix <hash>`.

=== lesson: create-and-switch-branches | Creating and switching branches
> **In one sentence:** `git branch` lists, creates and deletes labels, and `git switch` moves HEAD to a branch and updates your files to match its commit.

## Listing and creating

```bash
git branch
git branch -vv
git branch -a
git branch feature/login
git branch hotfix origin/main
```

- `git branch`: your local branches; `*` marks the current one.
- `-vv`: each branch's commit and its upstream (Module 6).
- `-a`: also remote-tracking branches like `remotes/origin/development`.
- `git branch <name>`: creates a label at HEAD but **doesn't switch** to it.
- `git branch <name> <start>`: creates it at another commit or branch.

## git switch

```bash
git switch feature/login
git switch -c feature/login
git switch -c feature/login origin/development
git switch -
```

- `git switch <branch>`: move HEAD to that branch; the working tree and index are updated to its commit.
- `-c <name>`: create the branch at HEAD and switch to it.
- `-c <name> <start>`: create it from another starting point (a common way to start work from the latest `development`).
- `git switch -`: back to the previous branch.

Old equivalents: `git checkout <branch>`, `git checkout -b <name> [<start>]`.

**What changes:** HEAD (now points at the new branch), the index and working tree (now match that branch's commit). No commit is created and no branch moves.

**Uncommitted changes:** Git carries them along if they don't clash with the target branch. If a file you've edited is *also* different on the target branch, Git refuses rather than overwrite your edits (Module 10 explains this and how `stash` helps).

## Deleting and renaming

```bash
git branch -d feature/login
git branch -D feature/login
git branch -m old-name new-name
git push origin --delete feature/login
```

- `-d`: delete, but only if its commits are merged into your current branch or its upstream (safe).
- `-D`: delete even if unmerged.
- `-m`: rename.
- `git push origin --delete <branch>`: delete the branch on the server (Azure DevOps also offers "delete source branch" when completing a PR).

> **Danger zone:** `git branch -D` deletes the label even when its commits aren't merged anywhere. The commits still exist for a while: find the tip with `git reflog` and recreate the branch with `git branch <name> <hash>`. Act within a few weeks: by default Git keeps unreachable commits that the reflog remembers for 30 days before garbage collection can remove them.

## Try it: labels moving

```bash
cd ~/git-lab && git init -b main lab4 && cd lab4
echo 1 > a.txt && git add a.txt && git commit -qm 'one'
git branch feature
git branch -v
git switch feature
echo 2 >> a.txt && git commit -qam 'two'
git branch -v
git switch --detach HEAD~1
git status | head -1
git switch main
```

What you should see:

```text
  feature 8a1b2c3 one
* main    8a1b2c3 one
Switched to branch 'feature'
* feature 9b2c3d4 two
  main    8a1b2c3 one
HEAD detached at 8a1b2c3
Switched to branch 'main'
```

At first both labels point at the same commit. After committing on `feature`, only `feature` moved. `--detach HEAD~1` put HEAD on a bare commit.

## Self-check

1. You create a branch with `git branch fix`. Are you on `fix` now?
2. In detached HEAD you commit X, then `git switch main`. Is X deleted?
3. What does `git branch -d` check that `-D` doesn't?

<details>
<summary>Answers</summary>

1. No. `git branch` only creates the label. Use `git switch fix` (or create and switch in one go with `git switch -c fix`).
2. Not yet. It's unreachable from any branch, but it still exists. `git reflog` shows its hash; `git branch rescue <hash>` gives it a name. Unreachable commits are only cleaned up after the reflog forgets them (30 days by default).
3. That the branch's commits are merged into your current branch (or its upstream), so deleting it can't orphan work.

</details>
