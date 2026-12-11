---
course: git
module: reflog
title: The reflog and recovery
level: Part 4: Recovery and advanced
icon: 🛟
tagline: Finding "lost" commits, and spotting a force-push with forced-update
order: 212
---
=== lesson: the-reflog | The reflog: Git's undo history
> **In one sentence:** the reflog is a local diary of every position HEAD and each branch has had, so any commit you've been on can be found again even after a reset, rebase or deleted branch.

## What it records

Every time HEAD or a branch moves (commit, switch, reset, rebase, merge, pull, amend, cherry-pick), Git writes a line to the **reflog** (reference log) in `.git/logs/`.

```bash
git reflog
git reflog show feature
git reflog --date=relative
```

```text
5e6f7a8 (HEAD -> feature) HEAD@{0}: rebase (finish): returning to refs/heads/feature
5e6f7a8 HEAD@{1}: rebase (pick): Add remember-me
9a0b1c2 HEAD@{2}: rebase (start): checkout origin/development
3c4d5e6 HEAD@{3}: commit: Add remember-me
2b3c4d5 HEAD@{4}: checkout: moving from development to feature
```

- `HEAD@{2}` = where HEAD was two moves ago. `feature@{1}` = where `feature` was before its last move.
- `--date=relative` shows "3 hours ago" instead of the counter, which is handy when you remember *when* things were fine.

Important limits:

- It's **local only**: never pushed, and a fresh clone has an empty reflog.
- It records **commits**, not uncommitted edits. A `reset --hard` over unstaged work can't be undone with it.
- Entries expire (by default 90 days for reachable commits, 30 days for unreachable ones).

## Recovering "lost" commits

The recipe is always the same: find the hash in the reflog, then point a branch at it.

```bash
git reflog
git branch rescue 3c4d5e6
git reset --hard 3c4d5e6
git switch -c rescue 3c4d5e6
```

- `git branch rescue <hash>`: safest; just names the old commit so you can look.
- `git reset --hard <hash>`: move your current branch back there (undoing a bad rebase or reset).

Typical rescues:

| Accident | Look for |
|---|---|
| bad `rebase` | the line before `rebase (start)` |
| `reset --hard` too far | the line before `reset: moving to …` |
| deleted branch with `-D` | `checkout: moving from <branch>` or its last `commit:` line |
| commit made in detached HEAD | the `commit:` line, before `checkout: moving from <hash> to …` |
| amended away a commit | the `commit:` line before `commit (amend):` |

=== lesson: spotting-a-force-push | Spotting a force-push in the reflog
> **In one sentence:** when a fetch has to move `origin/<branch>` to a commit that doesn't contain the old one, Git logs it as `fetch: forced-update`, which is your evidence someone reset or force-pushed a shared branch.

## Remote-tracking branches have a reflog too

Every fetch that moves `origin/development` is logged:

```bash
git reflog show origin/development
```

```text
32c7080 refs/remotes/origin/development@{0}: fetch: forced-update
f0c6418 refs/remotes/origin/development@{1}: fetch: fast-forward
00d6787 refs/remotes/origin/development@{2}: pull: fast-forward
```

- `fast-forward`: normal. The new position contains the old one.
- `forced-update`: the server's branch moved to a commit that **does not contain** the previous one. Someone ran `git push --force`, or an admin reset the branch. Commits that were on the branch may no longer be.

`git fetch` also prints it at the time:

```text
 + f0c6418...32c7080 development -> origin/development  (forced update)
```

The `+` and three dots (instead of two) mark a non-fast-forward update.

## What to do when you see it

1. **Don't merge or pull it into your branches yet.** Your branches are built on the old history.
2. See what was dropped: `git log --oneline origin/development@{0}..origin/development@{1}` lists commits that were on the branch before and aren't now.
3. Check whether your branches are affected (Module 13): `git merge-base --is-ancestor <your-branch's base> origin/development`.
4. Ask whoever did it what the new intended state is, then rebuild your branches on it (Module 13).

The old commits are still in your repo (your reflog keeps them), so nothing is lost on your machine. That's often how a team recovers a wrongly reset branch: someone who fetched before the reset pushes the old tip back.

## Try it: see a forced update

Uses the lab5 server. Alice resets `development` and force-pushes; Bob fetches.

```bash
cd ~/git-lab/lab5/alice
git switch -q development
echo extra >> app.txt && git commit -qam 'extra' && git push -q
cd ../bob && git pull -q --ff-only
cd ../alice && git reset -q --hard HEAD~1
echo replaced >> app.txt && git commit -qam 'replaced'
git push -q --force
cd ../bob && git fetch
git reflog show origin/development -3
git status -sb | head -1
```

What you should see in Bob's repo:

```text
 + 7a8b9c0...1d2e3f4 development -> origin/development  (forced update)
1d2e3f4 refs/remotes/origin/development@{0}: fetch: forced-update
7a8b9c0 refs/remotes/origin/development@{1}: pull -q --ff-only: fast-forward
…
## development...origin/development [ahead 1, behind 1]
```

Bob's local `development` still has `extra`, which is no longer on the server. "Ahead 1, behind 1" on a branch Bob never committed to is a classic sign of a rewrite.

## Self-check

1. You ran `git reset --hard HEAD~3` by mistake. How do you get the commits back?
2. Can the reflog recover edits you never committed?
3. What does `fetch: forced-update` in `git reflog show origin/main` tell you?

<details>
<summary>Answers</summary>

1. `git reflog`, find the line before `reset: moving to HEAD~3` (that's `HEAD@{1}`), then `git reset --hard HEAD@{1}`.
2. No. It records positions of commits only. Uncommitted edits destroyed by `reset --hard` or `restore` aren't in it.
3. The server's `main` moved to a commit that doesn't contain its previous tip: a force-push or reset. Commits may have been removed from the shared branch.

</details>
