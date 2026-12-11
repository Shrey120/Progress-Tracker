---
course: git
module: stash
title: Stash
level: Part 3: Merge, rebase, cherry-pick
icon: 📦
tagline: Putting work aside, one file at a time, and why a switch gets refused
order: 210
---
=== lesson: stash | Stash: putting work aside
> **In one sentence:** `git stash` saves your uncommitted changes as a hidden commit, cleans your working tree, and lets you re-apply them later on any branch.

## Why switching branches gets refused

You've edited `app.txt` on `development` and need to look at `staging-stable`:

```text
error: Your local changes to the following files would be overwritten by checkout:
	app.txt
Please commit your changes or stash them before you switch branches.
Aborting
```

Git refuses only when a file you edited is **also different on the target branch**: switching would have to replace it, destroying your edit. Edits to files that are the same on both branches are simply carried along. That's why switching sometimes works with uncommitted changes and sometimes doesn't.

## Stashing

```bash
git stash push -m 'wip: login redirect'
git stash push -m 'just this file' -- app.txt
git stash push -u -m 'including new files'
git stash list
```

- `git stash push` (or plain `git stash`): saves staged and unstaged changes to tracked files, then resets them to HEAD.
- `-m`: a message, so the list makes sense later.
- `-- <paths>`: stash only those files; everything else stays.
- `-u` (`--include-untracked`): also stash new, untracked files. Without it, new files stay in your working tree.
- `git stash list`: shows `stash@{0}` (newest), `stash@{1}`, …

```text
stash@{0}: On development: just this file
stash@{1}: On development: wip: login redirect
```

**What changes:** a stash entry is created (a hidden commit under `refs/stash`), and the stashed files in your working tree and index are reset to HEAD. Branches don't move.

## Getting it back: pop vs apply

```bash
git stash pop
git stash apply stash@{1}
git stash show -p stash@{0}
git stash drop stash@{1}
git stash branch wip-login stash@{0}
```

- `pop`: re-apply the newest stash **and delete it** if it applied cleanly.
- `apply`: re-apply but **keep** the stash, useful to apply the same changes to several branches, or to be safe.
- `show -p`: look at what's inside before applying.
- `drop`: delete one entry.
- `stash branch <name>`: create a branch at the commit you stashed from and apply it there, which avoids conflicts if the original branch has moved a lot.

If `pop` hits a conflict, Git applies what it can, leaves markers, and **keeps the stash** (it only deletes on a clean apply). Resolve, `git add`, then `git stash drop` once you're happy.

> **Danger zone:** `git stash drop` and `git stash clear` delete entries, and a stash isn't on any branch. A just-dropped stash prints its hash (`Dropped stash@{0} (3f2a…)`); recover it with `git stash apply 3f2a…`. Older ones can sometimes be found with `git fsck --unreachable | grep commit`. Prefer `apply` plus a deliberate `drop`.

## Try it: stash one file

```bash
cd ~/git-lab && git init -b main lab10 && cd lab10
echo a > app.txt && echo n > notes.txt && git add . && git commit -qm 'base'
echo edit >> app.txt && echo more >> notes.txt
git stash push -m 'only app' -- app.txt
git status -s
git stash list
git stash pop
git status -s
```

What you should see:

```text
Saved working directory and index state On main: only app
 M notes.txt
stash@{0}: On main: only app
On branch main
Changes not staged for commit:
…
	modified:   app.txt
	modified:   notes.txt
…
Dropped refs/stash@{0} (…)
 M app.txt
 M notes.txt
```

Only `app.txt` was stashed; `notes.txt` stayed modified the whole time. `pop` brought `app.txt` back and dropped the entry.

## Self-check

1. Why does `git switch` sometimes carry your edits across and sometimes refuse?
2. You `git stash` and your new file `todo.md` is still there. Why?
3. `git stash pop` conflicted. Is the stash gone?

<details>
<summary>Answers</summary>

1. It refuses only when an edited file also differs on the target branch, because switching would overwrite your edit. Otherwise the edit is carried over.
2. Untracked files aren't stashed by default. Use `git stash push -u`.
3. No. `pop` only drops the entry after a clean apply. Resolve the conflict, then `git stash drop` it yourself.

</details>
