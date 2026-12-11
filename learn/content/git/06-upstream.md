---
course: git
module: upstream
title: Upstream branches
level: Part 2: Branches and remotes
icon: 🧭
tagline: -u, --track, --no-track, @{u}, and the branch that pushes to development
order: 206
---
=== lesson: what-an-upstream-is | What an upstream is
> **In one sentence:** a branch's upstream is the remote branch it's paired with, and it decides what plain `git pull`, `git push` and "ahead/behind" refer to.

## The pairing

Each local branch can have one **upstream** (also called its **tracking branch**): a remote branch it's paired with. Git stores the pairing in `.git/config`:

```text
[branch "feature/login"]
    remote = origin
    merge = refs/heads/feature/login
```

That reads: "`feature/login`'s upstream is `feature/login` on `origin`", shown everywhere as `origin/feature/login`.

The upstream is used by:

- `git status` / `git status -sb`: "ahead 2, behind 1" compares with the upstream.
- plain `git pull`: fetch and integrate the upstream.
- plain `git push`: where to push (subject to `push.default`, next lesson).
- `@{u}` (or `@{upstream}`): shorthand for "my upstream", e.g. `git log @{u}..` lists your unpushed commits.

## Seeing upstreams

```bash
git status -sb
git branch -vv
git rev-parse --abbrev-ref @{u}
```

```text
## feature/login...origin/feature/login [ahead 2]
```

```text
* feature/login  9f8e7d6 [origin/feature/login: ahead 2] Add remember-me
  development    1a2b3c4 [origin/development] Merged PR 41
  spike          5e6f7a8 Try new parser
```

`spike` has no upstream (nothing in brackets). `rev-parse --abbrev-ref @{u}` prints the upstream's name, or an error if there isn't one.

## Setting, changing and removing it

```bash
git push -u origin feature/login
git branch -u origin/feature/login
git branch --unset-upstream
git switch -c feature/login --track origin/feature/login
git switch -c feature/login --no-track origin/development
```

- `git push -u origin <branch>` (long form `--set-upstream`): push and record that remote branch as the upstream. The usual way for a new branch.
- `git branch -u <remote>/<branch>`: set or change the upstream without pushing.
- `--unset-upstream`: remove it.
- `--track`: when creating a branch from a remote-tracking branch, make that its upstream.
- `--no-track`: create it from that starting point **without** an upstream.

**Shortcut:** `git switch feature/login`, when you have no local `feature/login` but `origin/feature/login` exists, creates the local branch from it with the upstream set. That's how you check out a teammate's PR branch.

=== lesson: the-tracking-trap | The tracking trap: a branch that pushes to development
> **In one sentence:** creating a branch from `origin/development` makes `development` its upstream by default, so a plain push either fails with a confusing message or, with some settings, goes straight to `development`.

## The scenario

You start a fix from the latest `development`, the way many guides suggest:

```bash
git fetch
git checkout -b fix origin/development
```

Git replies:

```text
Switched to a new branch 'fix'
branch 'fix' set up to track 'origin/development'.
```

When the starting point is a remote-tracking branch, Git automatically sets it as the upstream (the `branch.autoSetupMerge` setting, default `true`). Your `fix` branch is now paired with **`development` on the server**.

```text
fix ──(upstream)──► origin/development
```

You commit, and `git status -sb` shows the pairing:

```text
## fix...origin/development [ahead 1]
```

## What a plain git push does now

It depends on the `push.default` setting. Check yours:

```bash
git config --get push.default
```

**Default (`simple`, also what an empty result means):** Git refuses, because the upstream's name (`development`) doesn't match the branch's (`fix`):

```text
fatal: The upstream branch of your current branch does not match
the name of your current branch.  To push to the upstream branch
on the remote, use

    git push origin HEAD:development

To push to the branch of the same name on the remote, use

    git push origin HEAD
```

That's a safety net. The trap is the first suggestion: a hurried copy-paste of `git push origin HEAD:development` pushes your unreviewed fix **straight into `development`**, skipping the pull request.

**If `push.default` is `upstream` (or the older `tracking`):** some setups and GUI clients use this. Then plain `git push` *does* push to the upstream, and your commit lands on `development` immediately:

```text
To https://dev.azure.com/acme/shop/_git/web
   00d6787..f0c6418  fix -> development
```

Branch policies on Azure DevOps (requiring PRs for `development`) usually block a direct push, but not every repo has them, and admins can bypass them.

Also, `git pull` on `fix` keeps merging `development` into it, which is often what you wanted, but `ahead/behind` now compares with `development`, not with your PR branch.

## How to avoid it

Pick any of these:

1. **Create the branch without an upstream**, then set the right one on first push:

```bash
git switch -c fix --no-track origin/development
git push -u origin fix
```

2. **Fix it after the fact** by pushing to a same-named branch and re-pairing:

```bash
git push -u origin fix:fix
```

`fix:fix` is a **refspec**, `<local>:<remote>`: push my `fix` to the server's `fix`. `-u` then sets `origin/fix` as the upstream, replacing `origin/development`.

3. **Change the default once, so this can't happen again** (Git 2.37+):

```bash
git config --global branch.autoSetupMerge simple
```

With `simple`, Git only sets an upstream automatically when the names match (`git switch -c development origin/development`), so `fix` from `origin/development` gets no upstream at all.

4. **Keep `push.default` as `simple`** (`git config --global push.default simple`), and never paste `HEAD:development` unless you really mean to push to `development`.

## Try it: spring the trap safely

Uses the lab5 server from the Remotes module.

```bash
cd ~/git-lab/lab5/alice
git fetch -q
git checkout -b fix origin/development
echo fix >> app.txt && git commit -qam 'fix'
git status -sb | head -1
git push
git push -u origin fix:fix
git status -sb | head -1
git branch -vv
```

What you should see (the first `push` fails with the "does not match" message shown earlier):

```text
branch 'fix' set up to track 'origin/development'.
## fix...origin/development [ahead 1]
fatal: The upstream branch of your current branch does not match
…
branch 'fix' set up to track 'origin/fix'.
## fix...origin/fix
* fix         3c4d5e6 [origin/fix] fix
  development 5d6e7f8 [origin/development] v2
```

## Self-check

1. You ran `git checkout -b hotfix origin/main`. What is `hotfix`'s upstream?
2. Plain `git push` fails with "upstream branch … does not match the name of your current branch". What's the safe command?
3. Which setting stops Git from pairing `fix` with `origin/development` in the first place?

<details>
<summary>Answers</summary>

1. `origin/main`, because Git sets a remote-tracking starting point as the upstream by default.
2. `git push -u origin hotfix:hotfix` (or `git push -u origin HEAD`), which pushes to a same-named branch and makes it the upstream. Not `HEAD:main`, which pushes to `main`.
3. `git config --global branch.autoSetupMerge simple` (only pair when the names match), or create the branch with `--no-track`.

</details>
