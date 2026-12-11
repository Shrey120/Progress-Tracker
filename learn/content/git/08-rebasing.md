---
course: git
module: rebasing
title: Rebasing
level: Part 3: Merge, rebase, cherry-pick
icon: 🪜
tagline: Replaying commits, rebase vs merge, interactive rebase, the golden rule
order: 208
---
=== lesson: what-rebase-does | What rebase does
> **In one sentence:** rebase replays your commits one by one on top of a new base, creating new commits with new hashes and moving your branch to them.

## Rebasing a feature branch

Your `feature` branched from B; meanwhile `development` gained E.

Before:

```mermaid
---
config:
  gitGraph:
    mainBranchName: development
---
gitGraph
  commit id: "A"
  commit id: "B"
  branch feature
  checkout feature
  commit id: "C"
  commit id: "D"
  checkout development
  commit id: "E"
```

```bash
git switch feature
git rebase development
```

After:

```mermaid
---
config:
  gitGraph:
    mainBranchName: development
---
gitGraph
  commit id: "A"
  commit id: "B"
  commit id: "E"
  branch feature
  checkout feature
  commit id: "C'"
  commit id: "D'"
```

What happened, step by step:

1. Git finds your commits that aren't in `development`: C and D.
2. It sets them aside and moves to `development`'s tip, E.
3. It re-applies C's change on top of E, making a **new** commit C′, then D′ on top of C′.
4. It moves `feature` to D′.

C′ has the same message and the same change as C, but a different parent, so a **different hash**. The old C and D still exist (the reflog remembers them) but no branch points to them any more.

## What changes

| | Changes? |
|---|---|
| your branch (`feature`) | moves to the new commits |
| the commits | new copies with new hashes; originals orphaned |
| `development` | no |
| working tree and index | updated to the new tip |
| `origin/feature` | no; now it differs from yours ("diverged") |

That last line is why you need a force push after rebasing a branch you already pushed (use `git push --force-with-lease`, Module 13).

## Conflicts during rebase

Each replayed commit can conflict, one at a time. Git stops and shows the usual markers. Then:

```bash
git status
git add app.txt
git rebase --continue
git rebase --skip
git rebase --abort
```

- Resolve, `git add`, then `--continue` to replay the next commit.
- `--skip` drops the commit being replayed (when it's no longer needed).
- `--abort` puts everything back as it was before `git rebase`.

During a rebase, "ours" and "theirs" are **swapped** compared with merge: "ours" is the branch you're rebasing **onto** (`development`), "theirs" is your commit being replayed. VS Code's "Current" and "Incoming" labels follow the same swap.

=== lesson: rebase-vs-merge | Rebase vs merge, and the golden rule
> **In one sentence:** merge preserves history as it happened and adds a merge commit; rebase rewrites your commits into a straight line, which is fine for your own unshared work but never for a branch others use.

## The trade-off

| | Merge | Rebase |
|---|---|---|
| History | true shape, with merge commits | straight line, as if written in order |
| Existing commits | untouched | replaced by new copies (new hashes) |
| Conflicts | resolved once, in the merge commit | possibly once per replayed commit |
| Safe on shared branches | yes | **no** |
| Typical use | bringing a feature into `development` (PR merge) | updating your own feature branch with the latest `development` |

Both end with the same code. The choice is about the history you want and who else has the commits.

## The golden rule

**Never rebase commits that other people have already based work on.** In practice: never rebase `development`, `staging-stable`, `main`, or anyone else's branch.

Why: rebase replaces commits with new ones. Everyone else still has the old ones. When they pull, Git sees two different histories that do the same thing: duplicated commits, conflicts that make no sense, and work that "comes back" after being removed. Module 13 shows exactly this with a reset `development`.

Your own feature branch, before anyone else builds on it, is fine to rebase even if you've pushed it for a PR. Then push with `--force-with-lease`. Azure DevOps updates the PR.

## Updating your branch: three options

```bash
git fetch
git rebase origin/development
git merge origin/development
git pull --rebase
```

- **Rebase onto `origin/development`**: a linear branch; needs a force push if already pushed.
- **Merge `origin/development` in**: no rewrite, no force push, but a merge commit in your branch.
- `git pull --rebase` on a branch whose upstream is its own remote branch: replays your unpushed local commits on top of what's on the server. Safe and tidy; set it as default with `git config --global pull.rebase true` if your team prefers it.

=== lesson: interactive-rebase | Interactive rebase
> **In one sentence:** `git rebase -i` lets you edit your branch's commits before sharing them: reorder, squash, reword, edit or drop, by editing a to-do list.

## Starting it

```bash
git rebase -i origin/development
git rebase -i HEAD~4
```

Git opens your editor with one line per commit, **oldest first**:

```text
pick 3c4d5e6 Add login form
pick 4d5e6f7 WIP
pick 5e6f7a8 Fix typo in login form
pick 6f7a8b9 Add remember-me
```

Change the word at the start of each line, save and close:

| Command | Does |
|---|---|
| `pick` | keep the commit as is |
| `reword` (`r`) | keep it, but edit the message |
| `edit` (`e`) | stop after it so you can change files, then `git commit --amend` and `git rebase --continue` |
| `squash` (`s`) | merge into the commit above, combining messages |
| `fixup` (`f`) | merge into the commit above, discarding this message |
| `drop` (`d`) | remove the commit |

Reordering lines reorders commits. For example, to fold the WIP and typo fix into the first commit:

```text
pick 3c4d5e6 Add login form
fixup 4d5e6f7 WIP
fixup 5e6f7a8 Fix typo in login form
pick 6f7a8b9 Add remember-me
```

Result: two clean commits instead of four.

## Fixup commits, automatically

```bash
git commit --fixup 3c4d5e6
git rebase -i --autosquash origin/development
```

`--fixup` creates a commit titled `fixup! Add login form`; `--autosquash` arranges it under its target for you.

> **Danger zone:** interactive rebase rewrites every commit from the first one you change onwards. Only do it on your own unshared commits. If the result is wrong, the pre-rebase branch is in the reflog: `git reset --hard ORIG_HEAD` straight afterwards, or `git reflog` and `git reset --hard <hash>`.

## Try it: rebase a branch

```bash
cd ~/git-lab && git init -b development lab8 && cd lab8
echo A > a.txt && git add a.txt && git commit -qm 'A'
git switch -q -c feature
echo C > c.txt && git add c.txt && git commit -qm 'C'
echo D > d.txt && git add d.txt && git commit -qm 'D'
git switch -q development
echo E > e.txt && git add e.txt && git commit -qm 'E'
git switch -q feature
git log --oneline -2
git rebase development
git log --oneline --graph --all
```

What you should see:

```text
6d7e8f9 (HEAD -> feature) D
5c6d7e8 C
Successfully rebased and updated refs/heads/feature.
* 9a8b7c6 (HEAD -> feature) D
* 8f7e6d5 C
* 7e6d5c4 (development) E
* 3b4c5d6 A
```

C and D sit on top of E now, a straight line, and both have **new hashes**.

## Self-check

1. After rebasing, why do C and D have new hashes?
2. You rebased a branch you'd already pushed. Plain `git push` is rejected. What now?
3. Can you rebase `development` to tidy it up?

<details>
<summary>Answers</summary>

1. A commit's hash covers its parent. The replayed commits have a new parent (E), so they're new commits.
2. Your branch and `origin/<branch>` have diverged. If it's only your branch, `git push --force-with-lease`.
3. No. It's shared. Rewriting it breaks everyone who has the old commits (the golden rule).

</details>
