---
course: git
module: remotes
title: Remotes
level: Part 2: Branches and remotes
icon: 🌐
tagline: origin, remote-tracking branches, and fetch vs pull vs push
order: 205
---
=== lesson: origin-and-remote-tracking | origin and remote-tracking branches
> **In one sentence:** a remote is a named URL of another copy of the repo, and `origin/development` is your local, read-only snapshot of where that server's `development` was the last time you fetched.

## Remotes

A **remote** is a short name for another copy of the repo, usually the server. When you clone, Git names the source **origin**:

```bash
git remote -v
```

```text
origin  https://dev.azure.com/acme/shop/_git/web (fetch)
origin  https://dev.azure.com/acme/shop/_git/web (push)
```

`origin` is just a convention. You can have several remotes (for example `upstream` for the original repo you forked).

## Remote-tracking branches

For every branch on the server, your repo keeps a **remote-tracking branch**: `origin/main`, `origin/development`, `origin/staging-stable`. They live in `.git/refs/remotes/origin/`.

They're **your local memory of the server**, updated only when you talk to it (`fetch`, `pull`, `push`). You can't commit to them; they move only when Git learns the server's branch moved.

```text
          your repo                                    the server (origin)
 ┌─────────────────────────────────┐            ┌──────────────────────────┐
 │ local branches (you move them)  │            │ branches                 │
 │   development ──► C             │            │   development ──► E      │
 │   feature/x   ──► F             │            │   main        ──► B      │
 │                                 │            └──────────────────────────┘
 │ remote-tracking (fetch moves)   │                         ▲
 │   origin/development ──► C  ◄───┼──── as of your last fetch: stale until
 │   origin/main        ──► B      │     you fetch again
 └─────────────────────────────────┘
```

In this picture the server's `development` has moved on to E, but your `origin/development` still says C, because you haven't fetched since.

**Common mistake:** "I compared my branch with `origin/development` and it was fine", but you hadn't fetched for two days. Always `git fetch` before comparing with, branching from or merging a remote-tracking branch.

## Local vs remote-tracking vs server

Three different things share the word "development":

| Name | Where it lives | Who moves it |
|---|---|---|
| `development` | your repo, a local branch | you (commit, merge, pull, reset…) |
| `origin/development` | your repo, remote-tracking | `fetch`/`pull`/`push`, to match what you last saw on the server |
| `development` on the server | Azure DevOps | anyone who pushes or completes a PR |

Most surprises come from mixing these up. `git status -sb` and `git branch -vv` show how your local branch compares with its remote-tracking branch.

=== lesson: fetch-pull-push | fetch, pull and push
> **In one sentence:** `fetch` downloads and moves only your `origin/*` names, `pull` is fetch plus merging into your current branch, and `push` uploads your commits and moves the server's branch.

## git fetch

```bash
git fetch
git fetch origin
git fetch --prune
git fetch origin development
```

- Downloads new commits from the server and **moves your remote-tracking branches** (`origin/*`) to match the server.
- `--prune` also deletes remote-tracking branches whose server branch was deleted (for example merged PR branches). Set it as the default with `git config --global fetch.prune true`.

**What fetch changes:** the object database (new commits) and `origin/*` refs. **What fetch never touches:** your local branches, HEAD, the index or your working files. It's always safe; run it as often as you like.

Before and after a fetch, when a teammate pushed E to `development`:

```text
before:  development ──► C        origin/development ──► C
after:   development ──► C        origin/development ──► E    (C ── D ── E)
```

Your `development` is now "behind 2". Nothing changed in your files.

## git pull

```bash
git pull
git pull --ff-only
git pull --rebase
```

`git pull` = `git fetch` + integrate the upstream into your **current** branch. How it integrates:

- `--ff-only`: only fast-forward (Module 7). If you also have local commits, it stops and tells you, instead of creating a surprise merge commit. A safe default: `git config --global pull.ff only`.
- default (merge): if both sides have new commits, creates a merge commit "Merge branch 'development' of …".
- `--rebase`: replays your local commits on top of the fetched ones (Module 8).

Since Git 2.27, if your branch and the upstream have diverged and you haven't chosen, `git pull` asks you to set `pull.rebase` or `pull.ff`, so pick one.

**Common mistake:** running `git pull` while on the wrong branch, which merges the upstream into whatever you're on. Check `git status -sb` first.

## git push

```bash
git push
git push origin feature/login
git push -u origin feature/login
git push origin --delete feature/login
```

- Uploads commits the server doesn't have, then asks the server to move its branch to your commit.
- `-u` sets the upstream so later plain `git push`/`git pull` know where to go (Module 6).
- The server **rejects** the push if its branch has commits you don't have (`! [rejected] … (fetch first)` or `non-fast-forward`). Fetch, integrate (merge or rebase), then push again.

**What push changes:** the server's branch, and your `origin/<branch>` (updated to match). Your local branches don't move.

> **Danger zone:** `git push --force` makes the server branch point at your commit even if that throws away commits others pushed. Never use it on `development`, `staging-stable` or `main`. On your own branch, use `--force-with-lease` instead (Module 13), which refuses if someone else pushed in the meantime.

## Try it: a server on your laptop

A **bare** repo has no working files, just the database, like the server. You'll make one, plus two clones playing two teammates.

```bash
cd ~/git-lab && mkdir lab5 && cd lab5
git init -q --bare -b development server.git
git clone -q server.git alice && cd alice
echo v1 > app.txt && git add app.txt && git commit -qm 'v1'
git push -q -u origin development
cd .. && git clone -q server.git bob
cd alice && echo v2 >> app.txt && git commit -qam 'v2' && git push -q
cd ../bob && git status -sb | head -1
git fetch
git status -sb | head -1
git log --oneline --all
git pull --ff-only
git log --oneline -1
```

Alice's clone warns `You appear to have cloned an empty repository`, which is expected: the server has no commits yet. What you should see in Bob's repo:

```text
## development...origin/development
From …/server
   1a2b3c4..5d6e7f8  development -> origin/development
## development...origin/development [behind 1]
5d6e7f8 (origin/development, origin/HEAD) v2
1a2b3c4 (HEAD -> development) v1
Updating 1a2b3c4..5d6e7f8
Fast-forward
 app.txt | 1 +
 1 file changed, 1 insertion(+)
5d6e7f8 (HEAD -> development, origin/development, origin/HEAD) v2
```

Before the fetch, Bob's status said "up to date", because his `origin/development` was stale. After the fetch only `origin/development` moved; `pull --ff-only` then moved his own branch.

## Self-check

1. You run `git fetch`. Can it change files in your working tree?
2. `git status` says "Your branch is up to date with 'origin/development'", yet a teammate pushed an hour ago. How?
3. Your push is rejected as non-fast-forward. What does that mean and what do you do?

<details>
<summary>Answers</summary>

1. No. It only adds commits to the database and moves `origin/*` names. Your branches, index and files are untouched.
2. The comparison is with your local `origin/development`, which only updates when you fetch. Run `git fetch` first.
3. The server's branch has commits you don't have, so moving it to your commit would drop them. Fetch, merge or rebase onto the new upstream, then push. Don't force-push a shared branch.

</details>
