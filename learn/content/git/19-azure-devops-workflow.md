---
course: git
module: azure-devops-workflow
title: Team workflow on Azure DevOps
level: Part 4: Recovery and advanced
icon: 🏢
tagline: Feature branch to PR, merge types, promoting between long-lived branches, one PR per repo
order: 219
---
=== lesson: feature-branch-to-pr | Feature branch to PR to merge
> **In one sentence:** branch from a fresh `origin/development`, push with an upstream of the same name, open a PR into `development`, keep it current, and let the PR completion do the merge.

## The long-lived branches

```mermaid
---
config:
  gitGraph:
    mainBranchName: main
---
gitGraph
  commit id: "R1" tag: "v1.3.0"
  branch staging-stable
  checkout staging-stable
  commit id: "S1"
  branch development
  checkout development
  commit id: "120"
  commit id: "121"
  checkout staging-stable
  commit id: "123'"
  checkout main
  merge staging-stable id: "R2" tag: "v1.4.0"
```

R1 and R2 are releases on `main` (tagged), 120 and 121 are merged PRs on `development`, and 123′ is a PR cherry-picked to `staging-stable`.

- **`development`**: everyone's merged work; may be unstable.
- **`staging-stable`**: what's being tested for the next release; only approved work arrives, usually by cherry-pick (Module 9).
- **`main`**: what's in production; updated from `staging-stable` at release time.

## Starting and shipping a feature

```bash
git fetch
git switch -c feature/1234-remember-me --no-track origin/development
git add -p
git commit -m 'Add remember-me checkbox (AB#1234)'
git push -u origin feature/1234-remember-me
```

1. Branch from **`origin/development`** after a fetch, with `--no-track` (or with `branch.autoSetupMerge simple` set) so the upstream doesn't become `development` (Module 6).
2. Name the branch after the work item; `AB#1234` in a commit message or PR description links the Azure Boards work item.
3. Push with `-u` to a same-named branch.
4. In Azure DevOps: **Repos → Pull requests → New pull request**, source `feature/1234-remember-me`, target `development`. Add reviewers and link the work item.

## While the PR is open

- **Branch policies** on `development` typically require reviewers, a successful build validation and linked work items. The **Complete** button stays disabled until they pass.
- **Keep it current** when `development` moves: `git fetch && git rebase origin/development` then `git push --force-with-lease` (your own branch only), or `git merge origin/development` and a normal push.
- **Address comments** with new commits (reviewers see what changed since their last review), then resolve the threads.
- **Before completing**, check the PR's commit count and files: if it shows far more than you wrote, your branch is built on old history (Module 13).

=== lesson: merge-types | Merge types: merge commit, squash, rebase
> **In one sentence:** Azure DevOps offers four ways to complete a PR, and the choice decides whether your individual commits survive and how easy cherry-picking and reverting are later.

## The four merge types

| Type in Azure DevOps | What lands on the target | History |
|---|---|---|
| **Merge (no fast forward)** | your commits + a merge commit "Merged PR 123: …" | true shape; PR = one merge commit (revert with `-m 1`, pick with `-m 1`) |
| **Squash commit** | **one new commit** containing the whole PR's change | linear; your original commits aren't on the target |
| **Rebase and fast-forward** | your commits replayed onto the target, no merge commit | linear; commits get new hashes |
| **Semi-linear merge** | your commits rebased onto the target, then a merge commit | linear-looking, with a merge commit per PR |

Repo admins can restrict which types are allowed per branch (Branch policies → Limit merge types).

## How squashing hides the original commits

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
  commit id: "E"
  checkout development
  commit id: "S"
```

S is a brand-new commit whose change equals C+D+E combined. C, D and E aren't ancestors of `development` at all, so:

- `git branch --merged development` doesn't list `feature` (its tip isn't reachable), even though its work is in.
- `git cherry` can't match C, D, E to S (different patches).
- If you keep committing on the old feature branch and open a second PR, its diff may repeat the already-squashed changes. Start follow-up work from a fresh `origin/development`.
- `git log --grep 'Merged PR 123'` or the PR page is how you find it.

Upside: S is a single ordinary commit, the easiest possible thing to cherry-pick or revert. Many teams squash into `development` for exactly that reason, and enable "Delete source branch after merging".

=== lesson: promoting-between-long-lived-branches | Promoting work between long-lived branches
> **In one sentence:** move approved work `development` → `staging-stable` with cherry-pick PRs, `staging-stable` → `main` with a merge PR at release time, and make sure fixes made on later branches flow back.

## development → staging-stable

The cherry-pick promotion from Module 9, in Azure DevOps terms:

1. Decide which PRs are approved for the release (usually by work item state).
2. For each, find its merge or squash commit on `development` (`git log --oneline --grep 'Merged PR 123' origin/development`).
3. Build a promotion branch from `origin/staging-stable` and cherry-pick with `-x` (with `-m 1` for merge commits).
4. Preview with `git merge-tree --write-tree --name-only origin/staging-stable promote/…`, push, open a PR into `staging-stable`.

Azure DevOps can do single-PR promotions for you: on a completed PR, **⋯ → Cherry-pick** asks for a target branch (`staging-stable`), creates a topic branch with the cherry-pick, and opens a PR. Same result, fewer commands; conflicts must still be resolved locally.

## staging-stable → main

At release time, open a PR from `staging-stable` into `main` and complete it with a merge commit, then tag the merge (`v1.4.0`). `main` should only ever receive what was tested on `staging-stable`.

## Fixes flowing back

A bug found in testing is often fixed directly on `staging-stable` (via a PR into it). That fix must also reach `development`, or the next release reintroduces the bug.

- Cherry-pick it back: `git cherry -v origin/development origin/staging-stable` lists commits in staging that development lacks.
- Or merge `staging-stable` into `development` deliberately, after reading what it brings, watching for **reverts** made only on staging (Module 9 explains why they'd remove features from `development`).

A recurring sanity check before each release:

```bash
git fetch
git log --oneline --left-right --cherry-pick origin/development...origin/staging-stable
```

`>` lines are on `staging-stable` only (should be fixes heading back, or nothing); `<` lines are on `development` only (work not yet promoted).

=== lesson: one-pr-per-repo | One PR per repo
> **In one sentence:** a change that spans several repos gets one focused PR in each repo, linked to the same work item, never extra unrelated changes, and never one branch serving two targets.

## Why one PR per repo per target

Many features touch several repos (web, API, shared library). Each repo has its own history, branch policies and pipeline, so:

- **One PR per repo** for the change, all linked to the same work item (`AB#1234`). Reviewers see the full picture from the work item.
- **One concern per PR**: don't slip a refactor or another ticket's fix into it. It makes review harder, and promoting the PR to `staging-stable` would drag the unrelated change along.
- **One target per branch**: don't open PRs from the same feature branch into both `development` and `staging-stable`. The branch is based on one of them; into the other, it carries that branch's history (the Module 13 problem). Promote with cherry-pick branches instead.
- **Order merges deliberately** when repos depend on each other (shared library first, then the API, then the web app), and say so in each PR description.

## A PR checklist

- Branch from a fresh `origin/<target>`; upstream is a same-named branch (`git status -sb`).
- `git log --oneline origin/<target>..HEAD` shows only your commits.
- Title says what and why; description links the work item and any companion PRs in other repos.
- Build passes; you've read your own diff in the PR view before asking anyone else to.

## Self-check

1. Your team squash-merges PRs into `development`. Why doesn't `git branch --merged development` list your merged feature branch?
2. How does Azure DevOps help promote one completed PR to `staging-stable`?
3. Why not open PRs from one feature branch into both `development` and `staging-stable`?

<details>
<summary>Answers</summary>

1. The squash created a new commit; your branch's commits (and its tip) aren't ancestors of `development`, so Git doesn't consider the branch merged.
2. On the completed PR, ⋯ → Cherry-pick: choose `staging-stable`, and it creates a branch with the cherry-pick and opens a PR.
3. The branch was created from one of them, so a PR into the other carries the first branch's history, not just your change. Use a cherry-pick promotion branch for the second target.

</details>
