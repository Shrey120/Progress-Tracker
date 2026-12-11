---
course: git
module: cherry-pick
title: Cherry-pick
level: Part 3: Merge, rebase, cherry-pick
icon: 🍒
tagline: Copying commits between branches, merged PRs, duplicates, and promoting to staging-stable
order: 209
---
=== lesson: copying-a-commit | Copying a commit
> **In one sentence:** cherry-pick takes the change a commit made (its diff from its parent) and applies it as a new commit on your current branch.

## What cherry-pick does

You want one fix, F, from `development` on `staging-stable`, without everything else in `development` (B and G).

Before:

```mermaid
---
config:
  gitGraph:
    mainBranchName: staging-stable
---
gitGraph
  commit id: "A"
  branch development
  checkout development
  commit id: "B"
  commit id: "F"
  commit id: "G"
```

```bash
git switch staging-stable
git cherry-pick -x <hash-of-F>
```

After:

```mermaid
---
config:
  gitGraph:
    mainBranchName: staging-stable
---
gitGraph
  commit id: "A"
  branch development
  checkout development
  commit id: "B"
  commit id: "F"
  commit id: "G"
  checkout staging-stable
  commit id: "F'"
```

F′ is the copy. Git computed F's change (diff from B to F), applied it on top of A, and committed it as F′ with F's message and author.

## Why the copy has a new hash

F′ has a different parent (A, not B), so it's a **different commit** with a different hash, even though the change is identical. Git doesn't record that F′ came from F unless you ask:

- `-x` appends a line to the message: `(cherry picked from commit 1f2e3d4…)`. Always use it when promoting between long-lived branches; it's how people (and you, months later) trace where a change came from.

## The command and its flags

```bash
git cherry-pick -x a1b2c3d
git cherry-pick -x a1b2c3d e4f5a6b
git cherry-pick -x A^..B
git cherry-pick -n a1b2c3d
```

- One or more hashes: applied in the order given.
- `A^..B`: a range, A through B inclusive (`A..B` would exclude A).
- `-n` (`--no-commit`): apply the changes to the index and working tree without committing, to combine several picks into one commit.
- `-m 1`: needed to pick a merge commit (next lesson).

**What changes:** a new commit on the current branch, which moves to it; working tree and index updated. The source branch and commit are untouched.

**Common mistake:** cherry-picking on the wrong branch. The copy lands on whatever HEAD is on. Undo it before pushing with `git reset --hard HEAD~1` (check it's your pick first with `git log -1`), or after pushing with `git revert <hash-of-copy>`.

=== lesson: cherry-picking-a-merged-pr | Cherry-picking a merged PR
> **In one sentence:** a PR merged with a merge commit M brings in the commits `M^1..M^2`; you can pick those commits one by one, or pick M itself with `-m 1` to apply the whole PR as one commit.

## Find what the PR brought in

Azure DevOps's default PR completion makes a merge commit like `Merged PR 123: Add remember-me`. Its first parent is `development` before the PR; its second parent is the PR branch's tip.

```mermaid
---
config:
  gitGraph:
    mainBranchName: development
---
gitGraph
  commit id: "B"
  branch feature
  checkout feature
  commit id: "C"
  commit id: "D"
  checkout development
  commit id: "X"
  merge feature id: "M"
```

M is the merge commit `Merged PR 123`.

```bash
git log --oneline --no-merges M^1..M^2
git diff --stat M^1 M
git diff M^1 M
```

- `M^1..M^2`: commits reachable from the PR tip but not from `development` before the merge, i.e. the PR's commits (C, D). `--no-merges` hides any "merge development into feature" commits from inside the PR.
- `git diff M^1 M`: the **total** change the PR made to `development`, which is what you want on the other branch.

## Option 1: pick the PR's commits

```bash
git switch -c promote/pr-123 origin/staging-stable
git cherry-pick -x C D
```

You keep the individual commits and messages. List them oldest first (`git log --reverse` prints them in that order). If the PR branch had `development` merged into it midway, skip those merge commits; they would drag unrelated work along.

## Option 2: pick the merge commit

```bash
git cherry-pick -x -m 1 M
```

`-m 1` says "compute the change relative to parent 1", which is exactly `git diff M^1 M`, the whole PR, applied as **one** commit. It's often the cleanest way to promote a PR as a unit.

If the PR was **squash-merged**, it's already a single ordinary commit: just `git cherry-pick -x <squash-commit>`.

**Common mistake:** `git cherry-pick M` without `-m` fails with "is a merge but no -m option was given". Using `-m 2` applies the change relative to the PR branch, which is almost never what you want.

=== lesson: cherry-pick-conflicts | Conflicts during cherry-pick
> **In one sentence:** a cherry-pick conflicts when the target branch's version of those lines differs from the source's; resolve like a merge, then `--continue`, `--skip` or `--abort`.

## Why picks conflict

The change in F was written against B's version of the file. If `staging-stable` has a different version of those lines (an older state, or a hotfix made only there), Git can't apply the change cleanly.

A frequent cause: **F depends on an earlier commit you didn't pick.** Picking the dependency first (oldest to newest) often makes the conflict disappear.

## Resolving

```text
CONFLICT (content): Merge conflict in src/login.ts
error: could not apply 1f2e3d4... Add remember-me
hint: After resolving the conflicts, mark them with
hint: "git add/rm <pathspec>", then run
hint: "git cherry-pick --continue".
```

```bash
git status
git add src/login.ts
git cherry-pick --continue
git cherry-pick --skip
git cherry-pick --abort
```

- Edit the file, remove markers, `git add` it, then `--continue` (which commits and moves on to the next commit, if you picked several).
- `--skip`: drop this commit and continue with the rest (for example, its change is already on the target).
- `--abort`: undo the whole cherry-pick sequence; the branch goes back to where it was.

In a cherry-pick conflict, "ours" (`HEAD`) is the target branch and "theirs" is the commit being picked.

If Git says `The previous cherry-pick is now empty, possibly due to conflict resolution`, the change is already there. Use `git cherry-pick --skip`, or `git commit --allow-empty` if you deliberately want a record.

=== lesson: is-it-already-there | Is it already there? git cherry and patch-id
> **In one sentence:** because copies have new hashes, Git compares the *changes* instead: `git cherry` and `git patch-id` tell you which commits already have an equivalent on another branch.

## The problem

You promote fixes to `staging-stable` by cherry-pick. Weeks later: "which commits on `development` are still missing from `staging-stable`?" `git log staging-stable..development` is useless, because it lists every original commit, even those already copied (the copies have different hashes).

## git cherry

```bash
git fetch
git cherry -v origin/staging-stable origin/development
```

It compares each commit in `development` (that isn't literally in `staging-stable`) against the changes in `staging-stable`:

```text
- c58a267 feat: add d
- c6866c5 feat: add e
+ 1305b65 unrelated
```

- `-` = an equivalent change **is already** in `staging-stable` (it was cherry-picked).
- `+` = **not there** yet.
- `-v` shows the message.

So the `+` lines are your "still to promote" list.

## git patch-id

`git cherry` works by computing a **patch ID** for each commit: a hash of the diff itself, ignoring line numbers and whitespace. Two commits with the same change have the same patch ID, whatever their hashes.

```bash
git show c6866c5 | git patch-id --stable
git show e332223 | git patch-id --stable
```

```text
86d00a507bf59b1c6ce6fc90a9e3cc58bb7ec34e c6866c516dac5b181b88a2db530c4973a1f959da
86d00a507bf59b1c6ce6fc90a9e3cc58bb7ec34e e332223ae807fecf5405c71298ea36126b75ff0b
```

Same first column, so it's the same change: `e332223` is a copy of `c6866c5`.

Limits: if a conflict was resolved differently, or the commit was squashed with others, the patch changes and the IDs no longer match. That's where the `-x` "cherry picked from" line saves you: `git log --grep 'cherry picked from commit c6866c5'`.

Git also uses this automatically: `git rebase` skips commits whose patch is already upstream, and `git log --cherry-pick --left-right A...B` hides commit pairs that are copies of each other.

=== lesson: promoting-with-cherry-picks | Promoting development to staging-stable
> **In one sentence:** build a promotion branch from `staging-stable`, cherry-pick the approved work onto it, PR it into `staging-stable`, and think hard before merging that branch back into `development`.

## The flow

```bash
git fetch
git switch -c promote/2026-12-11 --no-track origin/staging-stable
git cherry -v origin/staging-stable origin/development
git cherry-pick -x -m 1 <merge-of-PR-123>
git cherry-pick -x <squash-commit-of-PR-127>
git push -u origin promote/2026-12-11
```

Then open a PR from `promote/2026-12-11` into `staging-stable`, so reviewers and the build pipeline check exactly what's being promoted.

```mermaid
---
config:
  gitGraph:
    mainBranchName: staging-stable
---
gitGraph
  commit id: "S1"
  branch development
  checkout development
  commit id: "123"
  commit id: "125"
  commit id: "127"
  checkout staging-stable
  branch promote
  checkout promote
  commit id: "123'"
  commit id: "127'"
  checkout staging-stable
  merge promote id: "PR"
```

On `development`, 123, 125 and 127 are merged PRs; 125 isn't approved for release, so only 123 and 127 are copied (123′, 127′) and the promotion PR merges them into `staging-stable`.

`--no-track` keeps the promotion branch from tracking `staging-stable` (Module 6's trap). Preview conflicts first with `git merge-tree --write-tree --name-only origin/staging-stable promote/2026-12-11`.

## Should the promotion branch be merged back into development?

Sometimes someone suggests "merge it back so `development` has everything". Think about what that merge brings. The promotion branch **starts from `staging-stable`**, so merging it into `development` merges **all of `staging-stable`'s history** into `development`, not just your picks.

**When it's right:**

- Conflict resolutions or follow-up fixes were made *on the promotion branch* (or hotfixes made directly on `staging-stable`) and `development` doesn't have them. They must reach `development`, or the bug comes back in the next release.
- Your team deliberately keeps `development` containing everything in `staging-stable`, so that future promotions merge cleanly.

**When it's wrong:**

- Something was **reverted on `staging-stable`** to keep it out of the release. By the three-way-merge rule (Module 7), "reverted on one side, untouched on the other" means the revert wins: merging back would **remove that feature from `development` too**.
- Staging-only configuration (feature flags, environment settings) would leak into `development`.
- It adds the cherry-picked copies alongside the originals, which clutters history and confuses `git cherry`.

**A safer habit:** bring individual missing fixes back with cherry-pick (`git cherry -v origin/development origin/staging-stable` lists them), or merge `staging-stable` into `development` only deliberately, after reading `git log --oneline origin/development..origin/staging-stable` and checking for reverts.

## Try it: promote two PRs

```bash
cd ~/git-lab && git init -b development lab9 && cd lab9
printf 'a\nb\nc\n' > app.txt && git add app.txt && git commit -qm 'base'
git branch staging-stable
git switch -q -c feature && echo d >> app.txt && git commit -qam 'feat: add d' && echo e >> app.txt && git commit -qam 'feat: add e'
git switch -q development && git merge -q --no-ff feature -m 'Merged PR 12: feature'
echo x > other.txt && git add other.txt && git commit -qm 'unrelated'
git switch -q -c promote/pr12 staging-stable
git cherry-pick -x -m 1 development~1
git log -1 --format=%B
git cherry -v promote/pr12 development
```

What you should see (the `cherry-pick` summary lines come first):

```text
Merged PR 12: feature

(cherry picked from commit 47ae0cb…)

+ 0e4517c… feat: add d
+ 1b6ec56… feat: add e
+ a2041e5… unrelated
```

All three show `+`, even though d and e *are* on the promotion branch now. Picking the merge with `-m 1` made **one** commit whose change is "add d **and** e", which matches neither single commit's patch. (`git cherry` leaves merge commits out of its list.)

Now pick the PR's two commits individually instead and compare:

```bash
git reset -q --hard staging-stable
git cherry-pick -x development~1^2~1 development~1^2
git cherry -v promote/pr12 development
```

`development~1` is the merge commit, `^2` its second parent (the PR's last commit), and `^2~1` the commit before that.

```text
- 0e4517c… feat: add d
- 1b6ec56… feat: add e
+ a2041e5… unrelated
```

Now d and e show `-` (already there) and only `unrelated` is left to promote. The lesson: picking a PR as one commit is tidy, but afterwards `git cherry` can't match it to the originals. Rely on the `-x` line (`git log --grep`) to track what you promoted, or pick commits individually when you need `git cherry` to work.

## Self-check

1. Why does `git log staging-stable..development` still list commits you already cherry-picked?
2. How do you apply a whole merged PR as one commit?
3. Merging a promotion branch back into `development` removed a feature from `development`. Why?

<details>
<summary>Answers</summary>

1. The copies have different hashes, so the originals are still "not reachable" from `staging-stable`. Use `git cherry -v` (patch comparison) instead.
2. `git cherry-pick -x -m 1 <merge-commit>`, which applies the diff between the merge and its first parent.
3. The promotion branch was based on `staging-stable`, where that feature had been reverted. In the three-way merge, the revert (a change on one side) beat `development`'s untouched version.

</details>
