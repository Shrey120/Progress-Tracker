---
course: git
module: worktrees
title: Worktrees
level: Part 4: Recovery and advanced
icon: 🪟
tagline: Two branches checked out at once, without stashing
order: 216
---
=== lesson: worktrees | Worktrees: two branches at once
> **In one sentence:** `git worktree add` gives you a second folder with another branch checked out, sharing the same repository, so you can fix a hotfix without stashing your feature work.

## The problem it solves

You're mid-feature with a dozen edited files and a dev server running. An urgent fix is needed on `staging-stable`. Without worktrees: stash, switch, fix, switch back, pop, restart. With a worktree: open a second folder.

```text
~/code/web/               ← main worktree: feature/x checked out
~/code/web-hotfix/        ← linked worktree: hotfix/payment checked out
        └── both share ~/code/web/.git (one database, one set of branches)
```

## Commands

```bash
git fetch
git worktree add -b hotfix/payment ../web-hotfix origin/staging-stable
git worktree list
git worktree remove ../web-hotfix
git worktree prune
```

- `git worktree add -b <new-branch> <folder> <start>`: create a folder with a new branch from `<start>` checked out. Without `-b`, give an existing branch: `git worktree add ../web-review feature/y`.
- `list`: all worktrees and what each has checked out.
- `remove`: delete the folder and unregister it (refuses if it has uncommitted changes; `--force` overrides).
- `prune`: clean up records of worktree folders you deleted by hand.

Inside the new folder it's a normal repo: install dependencies, run tests, commit, push. Commits are immediately visible from the main folder too, because the database is shared.

**One rule:** a branch can be checked out in only one worktree at a time. Trying again fails:

```text
fatal: 'development' is already used by worktree at '/Users/you/code/web'
```

(older Git versions say "is already checked out at"). Use a different branch, or `--detach` for a read-only look.

**Common mistake:** forgetting a worktree exists, then wondering why `git switch hotfix/payment` fails in the main folder. `git worktree list` shows where it's checked out.

## Self-check

1. Do two worktrees of the same repo share branches and commits?
2. Can `development` be checked out in two worktrees at once?
3. How do you clean up a worktree when you're done?

<details>
<summary>Answers</summary>

1. Yes. They share one `.git` database; only the checked-out files, HEAD and index are separate.
2. No. Each branch can be checked out in only one worktree. Use another branch or a detached HEAD.
3. `git worktree remove <folder>`, or if you already deleted the folder, `git worktree prune`.

</details>
