---
course: git
module: commit-graph
title: Commits as a graph
level: Part 1: Foundations
icon: 🕸️
tagline: Parents, ancestors, merge commits, log and show
order: 203
---
=== lesson: parents-ancestors-merges | Parents, ancestors and merge commits
> **In one sentence:** history isn't a list but a graph: each commit points to its parent, merge commits point to two, and "is X in my branch?" means "can I reach X by following parents?"

## Parents

Every commit except the first records its **parent**: the commit it was made on top of. Following parents backwards from any commit walks you through its history.

```mermaid
gitGraph
  commit id: "A"
  commit id: "B"
  commit id: "C"
```

C's parent is B, B's parent is A. A has no parent; it's the **root commit**.

## Ancestors and reachability

An **ancestor** of a commit is anything you reach by following parents: its parent, its parent's parent, and so on. A and B are ancestors of C.

This one idea answers many everyday questions:

- "Is my fix in `staging-stable`?" means "is my commit an ancestor of `staging-stable`?"
- "What's in `feature` that isn't in `development`?" means "the commits reachable from `feature` but not from `development`".
- "My branch is 3 ahead, 2 behind" means "3 commits reachable from mine but not theirs, 2 the other way".

## Branching history

When two people commit on top of the same commit, history forks:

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
```

B now has two children (C on `feature`, E on `main`). Neither branch contains the other's new work.

## Merge commits have two parents

A **merge commit** joins two lines of history. It records **two parents**: first the branch you were on, then the branch you merged in.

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

M's **first parent** is E (where `main` was); its **second parent** is D (the tip of `feature`). After the merge, C and D are ancestors of `main`, which is exactly what "feature is merged into main" means.

Git has names for these: `M^1` is the first parent, `M^2` the second, and `M~2` means "first parent of the first parent" (two steps back along first parents). You'll use `M^1` and `M^2` when cherry-picking a merged pull request.

| Syntax | Means |
|---|---|
| `HEAD~1` or `HEAD~` | parent of HEAD |
| `HEAD~3` | three first-parent steps back |
| `M^1` / `M^2` | first / second parent of a merge M |
| `main@{1}` | where `main` pointed before its last move (reflog, Module 12) |

=== lesson: log-and-show | Reading history: log and show
> **In one sentence:** `git log` walks the graph from a starting point and lists what it reaches, and `git show` displays one commit's message and changes.

## git log, the useful way

```bash
git log --oneline --graph --all
git log --oneline --graph --decorate -20
git log --oneline development..feature
git log -p -- src/login.ts
```

- `--oneline`: one line per commit (short hash plus message).
- `--graph`: draws the branching lines in ASCII.
- `--all`: start from every branch, tag and remote-tracking branch, not just HEAD. Without it you only see history reachable from where you are.
- `--decorate`: shows branch and tag names next to commits (on by default in terminals).
- `-20`: only the last 20.
- `A..B`: commits reachable from B but not from A (more in Module 14).
- `-p -- <path>`: the changes, limited to one file.

A tip worth an alias:

```bash
git config --global alias.lg 'log --oneline --graph --decorate --all'
```

Now `git lg` gives you the picture any time.

## Reading --graph output

```text
*   9f2c1ab (HEAD -> main) Merge branch 'feature'
|\
| * 4d5e6f7 (feature) Add D
| * 3c4d5e6 Add C
* | 8e9f0a1 Add E
|/
* 2b3c4d5 Add B
* 1a2b3c4 Add A
```

Read it bottom to top for time order. `*` is a commit; `|\` is where a merge commit's two parents split; `|/` is where the branch forked. Names in brackets are branches pointing at that commit, and `HEAD -> main` means you're on `main`.

## git show

```bash
git show
git show 4d5e6f7
git show --stat HEAD~2
git show feature:src/app.js
```

- With no argument: the commit HEAD points to (message plus diff).
- `--stat`: files changed instead of the full diff.
- `<branch>:<path>`: prints a file as it is on another branch, without switching (Module 14).

For a merge commit, `git show M` prints a "combined diff" that's hard to read. To see what the merge brought in, compare with its first parent: `git diff M^1 M`.

## Try it: build a fork and a merge

```bash
cd ~/git-lab && git init -b main lab3 && cd lab3
echo A > file.txt && git add file.txt && git commit -qm 'A'
echo B >> file.txt && git commit -qam 'B'
git switch -c feature
echo C > feature.txt && git add feature.txt && git commit -qm 'C'
echo D >> feature.txt && git commit -qam 'D'
git switch main
echo E > other.txt && git add other.txt && git commit -qm 'E'
git merge --no-edit feature
git log --oneline --graph --all
git log --oneline HEAD^1..HEAD^2
```

`-q` keeps the commit output quiet. `--no-edit` accepts the default merge message instead of opening an editor.

What you should see (your hashes will differ):

```text
*   1c0e9d2 (HEAD -> main) Merge branch 'feature'
|\
| * 7b6a5f4 (feature) D
| * 6a5f4e3 C
* | 5f4e3d2 E
|/
* 4e3d2c1 B
* 3d2c1b0 A
7b6a5f4 D
6a5f4e3 C
```

The last command lists the commits the merge brought in: reachable from the second parent (`feature`) but not the first (`main` before the merge).

## Self-check

1. A merge commit M has parents E and D. Which is `M^1`?
2. Why might `git log` not show a commit that `git log --all` does?
3. How do you see only the changes a merge brought into `main`?

<details>
<summary>Answers</summary>

1. E, the commit the current branch was on when you ran `git merge`. The merged-in branch's tip (D) is `M^2`.
2. Plain `git log` starts from HEAD and only shows ancestors of it. A commit on another branch isn't reachable from HEAD until that branch is merged; `--all` starts from every branch.
3. `git diff M^1 M` for the combined change, or `git log M^1..M^2` for the list of commits.

</details>
