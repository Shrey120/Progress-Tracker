---
course: git
module: history-detective
title: Inspecting history like a detective
level: Part 4: Recovery and advanced
icon: 🔎
tagline: Ranges, log searches, blame, bisect, and reading other branches without switching
order: 214
---
=== lesson: ranges | Ranges: A..B and A...B
> **In one sentence:** `A..B` means "in B but not in A", `A...B` means "in either but not both", and these two answer most "what's different between these branches?" questions.

## Two dots

```bash
git log --oneline origin/development..feature/x
git log --oneline feature/x..origin/development
```

- `A..B`: commits reachable from B and **not** from A. Read it as "what B has that A doesn't".
- The first: your unmerged work. The second: what `development` gained since you branched (what you're behind on).
- `git log @{u}..` = your unpushed commits; `git log ..@{u}` = what you'd get by pulling.

## Three dots

```bash
git log --oneline --left-right origin/staging-stable...origin/development
git log --oneline --left-right --cherry-pick origin/staging-stable...origin/development
```

- `A...B`: commits in either A or B but not both: everything since they diverged, on both sides.
- `--left-right`: marks each with `<` (only in A) or `>` (only in B).
- `--cherry-pick`: hides pairs that are copies of each other (same patch, Module 9), so you see only real differences.

```text
< 4d5e6f7 Hotfix: payment timeout       (only on staging-stable)
> 8e9f0a1 Add remember-me               (only on development)
```

## Careful: diff uses dots differently

```bash
git diff origin/development..feature/x
git diff origin/development...feature/x
```

- `git diff A..B` is the same as `git diff A B`: the difference between the two **tips**, including everything `development` changed since you branched (shown reversed).
- `git diff A...B`: the difference between the **merge base** and B, i.e. only your branch's changes. This is what a PR shows.

=== lesson: searching-history | Searching: --grep, -S, paths and blame
> **In one sentence:** search commit messages with `--grep`, code changes with `-S`/`-G`, one file's history with `-- path`, and who last changed each line with `blame`.

## Searching log

```bash
git log --oneline --grep 'PR 123'
git log --oneline -i --grep 'remember-me'
git log --oneline -S 'featureFlags.newCheckout'
git log --oneline -G 'timeout\s*=\s*\d+'
git log --oneline --author 'Shreyash' --since '2 weeks ago'
git log --oneline -- src/payments/
git log --follow -p -- src/payments/retry.ts
```

- `--grep`: search messages (`-i` for case-insensitive). Great with `-x` lines: `--grep 'cherry picked from commit abc123'`.
- `-S '<text>'` (the "pickaxe"): commits where the number of occurrences of that text changed, i.e. where it was **added or removed**. Perfect for "when did this function call appear or disappear?"
- `-G '<regex>'`: commits whose diff has a changed line matching the regex.
- `--author`, `--since`, `--until`: filter by who and when.
- `-- <path>`: only commits touching that file or folder. The `--` separates paths from branch names.
- `--follow`: keep following a single file across renames.

## git blame

```bash
git blame -L 40,60 src/payments/retry.ts
git blame -w -C -L 40,60 src/payments/retry.ts
```

```text
3c4d5e6f (Priya   2026-10-02 14:11:05 +0530 41)   const delay = base * 2 ** attempt;
9a0b1c2d (Rahul   2026-11-20 09:30:44 +0530 42)   if (attempt > 5) throw new RetryError();
```

- Shows, per line, the commit, author and date that **last** changed it.
- `-L 40,60`: only those lines.
- `-w`: ignore whitespace-only changes (so a reformat doesn't hide the real author).
- `-C`: detect lines moved or copied from other files.

Blame tells you *which commit* touched a line; then `git show <hash>` tells you *why* (message, PR number, the whole change). Azure DevOps and VS Code (GitLens) show the same thing inline.

=== lesson: git-bisect | git bisect: find the commit that broke it
> **In one sentence:** `bisect` binary-searches history: you mark one good and one bad commit, Git checks out the middle, you say good or bad, and in about log₂(n) steps it names the first bad commit.

## Manual bisect

```bash
git bisect start
git bisect bad
git bisect good v1.4.0
git bisect good
git bisect bad
git bisect reset
```

1. `start`, then mark the current commit `bad` and a known-good one (a tag, a hash, `HEAD~50`).
2. Git checks out a commit halfway between (detached HEAD). Test it, then type `git bisect good` or `git bisect bad`.
3. Repeat. With 1,000 commits it takes about 10 steps.
4. Git prints `<hash> is the first bad commit`. Note it, then `git bisect reset` to return to your branch.

`git bisect skip` skips a commit you can't test (for example, it doesn't build).

## Automatic bisect

If a command can test it (exit 0 = good, non-zero = bad), Git runs the whole search for you:

```bash
git bisect start HEAD v1.4.0
git bisect run npm test -- --run src/payments
git bisect reset
```

`git bisect start <bad> <good>` marks both in one go.

> **Danger zone:** bisect leaves you in detached HEAD. If you forget `git bisect reset` and start committing, your commits aren't on any branch. Run `git bisect reset` (or `git switch <branch>`) when done.

=== lesson: other-branches-without-switching | Reading other branches without switching
> **In one sentence:** `git show branch:path` prints a file from any branch, and `git grep <pattern> <branch>` searches a branch's code, both without changing your working tree.

## View a file from another branch

```bash
git fetch
git show origin/staging-stable:src/config/flags.ts
git show origin/main~3:package.json
git diff origin/staging-stable origin/development -- src/config/flags.ts
git restore --source=origin/staging-stable -- src/config/flags.ts
```

- `<commit or branch>:<path>`: the file's contents at that point. The path is relative to the repo root.
- `git diff A B -- <path>`: compare one file between branches.
- `git restore --source=<branch> -- <path>`: copy that version into your working tree (deliberately, as an edit you'll review and commit).

## Search code on another branch

```bash
git grep -n 'newCheckout' origin/staging-stable
git grep -n 'newCheckout' origin/staging-stable -- src/
git grep -c 'TODO' origin/development origin/staging-stable
```

```text
origin/staging-stable:src/config/flags.ts:12:  newCheckout: false,
```

- `git grep` searches tracked files, and given a branch or commit it searches **that** snapshot.
- `-n` line numbers, `-c` counts per file, `-- <path>` to limit.

Your working tree, index and current branch are untouched by all of these, so there's no stash-and-switch dance.

## Self-check

1. What does `git log origin/development..feature/x` list?
2. You want the commit where `legacyAuth(` was removed. Which log option?
3. How do you check what `src/config/flags.ts` looks like on `staging-stable` without switching?

<details>
<summary>Answers</summary>

1. Commits in `feature/x` that aren't in `origin/development`: your unmerged work (plus anything else your branch has that development doesn't).
2. `git log -S 'legacyAuth('`, which finds commits where the number of occurrences changed (added or removed).
3. `git fetch`, then `git show origin/staging-stable:src/config/flags.ts`.

</details>
