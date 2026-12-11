---
course: git
module: hooks
title: Hooks
level: Part 4: Recovery and advanced
icon: 🪝
tagline: pre-commit and commit-msg hooks, Husky, and bypassing them for one command
order: 217
---
=== lesson: hooks | Hooks
> **In one sentence:** hooks are scripts Git runs automatically at certain moments (before a commit, after a checkout, before a push), usually to lint, format or check commit messages.

## What a hook is

A **hook** is an executable file named after an event. Git looks for them in `.git/hooks/` (or wherever `core.hooksPath` points) and runs them at that moment. If a "pre-" hook exits non-zero, Git stops the action.

| Hook | Runs | Typical use |
|---|---|---|
| `pre-commit` | before the commit is created | lint and format staged files, block `console.log`, block secrets |
| `commit-msg` | after you write the message | enforce a format like `feat(auth): …`, require a ticket ID |
| `pre-push` | before pushing | run unit tests |
| `post-checkout`, `post-merge` | after switching or merging | reinstall dependencies when `package-lock.json` changed |

Hooks in `.git/hooks/` aren't committed or shared. Teams share them through a tool that sets `core.hooksPath` to a committed folder: **Husky** in JavaScript projects (`.husky/`), often with **lint-staged** to run checks only on staged files, or the **pre-commit** framework in Python projects.

```bash
git config --get core.hooksPath
ls .husky
```

A failing hook looks like:

```text
✖ eslint --fix:
  src/login.ts  12:5  error  'token' is assigned a value but never used
husky - pre-commit script failed (code 1)
```

Fix the problem and commit again.

## Bypassing hooks for one command

```bash
git commit --no-verify -m 'WIP: save before switching'
git push --no-verify
git -c core.hooksPath=/dev/null commit -m 'WIP'
```

- `--no-verify` (`-n` for commit): skips `pre-commit` and `commit-msg` for that commit; on push it skips `pre-push`.
- `git -c core.hooksPath=/dev/null <command>`: `-c` sets a config value for this one command only. Pointing hooks at `/dev/null` (which isn't a folder) means Git finds no hooks at all, including ones `--no-verify` doesn't cover, like `post-checkout`. On Windows outside Git Bash, use an empty folder instead of `/dev/null`.

Your settings are unchanged afterwards; the next command runs hooks as usual.

> **Danger zone:** hooks exist to stop broken or non-compliant code reaching the team. Skipping them is fine for a local WIP commit you'll fix before pushing, but the CI pipeline will run the same checks on the PR anyway. Never use bypasses to sneak past a secret-scanning hook: if a secret was committed, it must be removed from history and rotated.

## Self-check

1. Where does Git look for hooks, and why aren't they shared by a normal clone?
2. What's the difference between `--no-verify` and `-c core.hooksPath=/dev/null`?
3. Does bypassing the pre-commit hook mean the code skips the checks entirely?

<details>
<summary>Answers</summary>

1. In `.git/hooks/` (or the folder in `core.hooksPath`). `.git` isn't versioned, so teams share hooks via a committed folder plus a tool like Husky that sets `core.hooksPath`.
2. `--no-verify` skips the pre-commit and commit-msg hooks of one commit (or pre-push of one push). `core.hooksPath=/dev/null` disables every hook for that one command.
3. Usually not: CI runs the same lint and tests on the PR. It just postpones them.

</details>
