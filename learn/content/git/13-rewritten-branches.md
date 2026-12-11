---
course: git
module: rewritten-branches
title: Force-push and rewritten shared branches
level: Part 4: Recovery and advanced
icon: 🧨
tagline: What a reset long-lived branch does to everyone, how to detect it, how to recover
order: 213
---
=== lesson: what-a-rewrite-does | What a rewrite does to everyone else
> **In one sentence:** when a shared branch is reset and force-pushed, every branch built on its old history still carries the removed commits, and merging any of them brings those commits straight back.

## The story

`development` had commits up to K. Some of them (H, J, K) were bad, so an admin reset `development` back to G and force-pushed, then others merged new work (N).

Meanwhile you'd branched `feature/x` from K a few days earlier.

```text
old development:  … ── G ── H ── J ── K
                                       \
your feature/x:                         X1 ── X2

new development:  … ── G ── N
```

Your branch contains H, J and K, because they're ancestors of X1. Git doesn't know they were "removed"; for Git they're simply commits in your branch's history.

## What goes wrong

- **Your PR into `development` brings H, J, K back.** The PR diff shows your changes *plus* everything in H, J, K, and merging it silently reinstates the bad commits.
- **"Your branch is 300 commits ahead"**: a reset that removed hundreds of commits makes every old feature branch look enormous.
- **Teammates who `git pull` on their local `development`** get a merge of old and new histories (if they had pulled the old K), reintroducing the removed commits locally, and their next push puts them back on the server.

The same thing happens on a smaller scale when someone rebases a shared branch (the golden rule in Module 8).

=== lesson: detecting-a-rewrite | Detecting a rewrite
> **In one sentence:** check the reflog for `forced-update`, ask Git whether your branch's base is still an ancestor of the new branch, and compare commit counts.

## 1. The reflog

```bash
git fetch
git reflog show origin/development -5
```

A `fetch: forced-update` line (Module 12) means the branch was rewritten since your previous fetch.

## 2. Is my base still in the branch?

```bash
git merge-base feature/x origin/development
git merge-base --is-ancestor origin/development@{1} origin/development
echo $?
```

- `git merge-base A B` prints the common ancestor. After a rewrite it's an old commit (G in the story), not the one you branched from.
- `git merge-base --is-ancestor X Y` exits **0** if X is an ancestor of Y, **1** if not. Here it asks: "is where `development` was before the last fetch still part of `development`?" A `1` means history was removed.

You can test a specific commit the same way: `git merge-base --is-ancestor <commit-you-branched-from> origin/development`.

## 3. Count the commits

```bash
git rev-list --count origin/development..feature/x
git rev-list --left-right --count origin/development...feature/x
git log --oneline origin/development..feature/x
```

- `rev-list --count A..B`: how many commits are in B but not in A. For a normal feature branch it's your handful of commits. If it says 300 when you wrote 2, your branch carries 298 commits that `development` no longer has.
- `--left-right --count A...B`: two numbers, behind and ahead.
- `git log --oneline A..B`: lists them. You'll recognise your own commits at the top and others' removed commits below.

This is the same arithmetic Azure DevOps uses when a PR or branch page says "300 commits ahead".

=== lesson: recovering-your-branch | Recovering your branch
> **In one sentence:** rebuild your work on the new base by replaying only your own commits (`rebase --onto` or cherry-pick), never open PRs from branches built on the old history, and use `--force-with-lease` instead of `--force`.

## Option A: rebase --onto

`git rebase --onto <new-base> <old-base> <branch>` replays only the commits **after old-base**, onto new-base.

```bash
git fetch
git log --oneline origin/development..feature/x
git rebase --onto origin/development K feature/x
```

Here K is the commit you originally branched from (the last commit that isn't yours, visible in the log). Only X1 and X2 are replayed; H, J and K are left behind.

```text
before:  G ── H ── J ── K ── X1 ── X2      (feature/x)
after:   G ── N ── X1' ── X2'               (feature/x, on new development)
```

## Option B: a fresh branch and cherry-pick

Simpler to reason about, and leaves the old branch untouched as a backup:

```bash
git fetch
git switch -c feature/x-v2 --no-track origin/development
git cherry-pick -x X1 X2
git push -u origin feature/x-v2
```

Open the PR from `feature/x-v2` and abandon the old PR. Check it before opening: `git rev-list --count origin/development..feature/x-v2` should equal the number of your own commits.

**Rules after a shared-branch reset:**

- Don't open (or complete) PRs from any branch created before the reset until it's rebuilt.
- Reset your local copy of the shared branch to the server's: `git switch development && git reset --hard origin/development` (only on that shared branch, and only after saving any local commits you need).
- Tell the team: everyone needs to do the same.

## --force-with-lease vs --force

When you've rebuilt or rebased **your own** branch and pushed it before, the server's copy has diverged and plain push is rejected.

```bash
git push --force-with-lease
git push --force-with-lease=feature/x:3c4d5e6
git push --force
```

- `--force-with-lease`: overwrite the server branch **only if** it's still where your `origin/feature/x` says it was. If someone pushed in the meantime, it refuses instead of deleting their work.
- `--force-with-lease=<branch>:<expected-hash>`: the same check against an exact commit.
- `--force`: overwrite unconditionally.

One catch: a background `git fetch` (some IDEs do this) updates `origin/feature/x` without you seeing the new commits, so the lease check passes anyway. Adding `--force-if-includes` (Git 2.30+) closes that gap: it also checks you've actually integrated what you fetched.

> **Danger zone:** `--force` on a shared branch is how this whole module's mess starts. Never force-push `development`, `staging-stable` or `main`. If a shared branch must be rolled back, prefer `git revert` and a PR. If you force-pushed by mistake, someone's reflog still has the old tip: find it (`git reflog show origin/<branch>`) and push it back with `--force-with-lease`.

## Self-check

1. After `development` was reset, your PR shows 300 commits but you wrote 2. What happened?
2. What does `git rebase --onto origin/development K feature/x` replay?
3. When does `--force-with-lease` refuse to push?

<details>
<summary>Answers</summary>

1. Your branch was created from the old `development`, so it still contains the commits the reset removed. They count as "ahead" of the new `development`.
2. Only the commits in `feature/x` after K (your own), onto `origin/development`. K and everything before it is left out.
3. When the server's branch is no longer at the commit your `origin/<branch>` records, i.e. someone pushed since you last fetched.

</details>
