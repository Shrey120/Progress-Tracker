---
course: git
module: what-git-is
title: What Git is
level: Part 1: Foundations
icon: 📸
tagline: Snapshots, commits, hashes and the .git folder
order: 201
---
=== lesson: how-to-use-this-course | How to use this course
You type Git commands every day. This course explains what each one actually does, so that when something goes wrong (a conflict, a "300 commits ahead" PR, a branch that vanished) you can reason your way out instead of searching for a command to paste.

> **In one sentence:** learn the model first (snapshots, pointers, a graph), then every command becomes "what does this do to the model?"

## What's in the course

| Part | Modules | What you'll be able to do |
|---|---|---|
| **1. Foundations** | What Git is · The three areas · Commits as a graph · Branches are pointers | read `git status` and `git log` and know exactly what you're looking at |
| **2. Branches and remotes** | Remotes · Upstream branches | know where `pull` and `push` go, and never push to the wrong branch |
| **3. Merge, rebase, cherry-pick** | Merging · Rebasing · Cherry-pick · Stash | combine and copy work, resolve conflicts calmly, promote work between long-lived branches |
| **4. Recovery and advanced** | Undoing things · Reflog · Rewritten shared branches · History detective · Tags · Worktrees · Hooks · Under the hood · Team workflow on Azure DevOps · Cheat sheet and glossary | undo almost anything, detect a force-push, find who changed a line and why, and run a clean team workflow |

## A learning path

Each part is a sitting or two. At about two hours a day:

- **Day 1: Part 1.** Do every "Try it". The rest of the course rests on this.
- **Day 2: Part 2.** Remotes and upstreams. Short, but it's where most "it pushed to the wrong branch" stories come from.
- **Days 3–4: Part 3.** Merge, rebase and cherry-pick, with conflicts. Take your time on cherry-pick: it's how your team moves work between `development`, `staging-stable` and `main`.
- **Days 5–7: Part 4.** Recovery first (undo, reflog, rewritten branches), then the rest in any order.

The tracker has the time for each lesson, so your plan adjusts to your pace.

## How the lessons work

- **Diagrams** show history as a graph. Time flows left to right (or top to bottom); each dot is a commit; labels show branch names.
- **Every important command** comes with: a before/after picture, the command with each flag explained, what it changes (working tree, index, HEAD, branches, remote-tracking branches), the most common mistake, and how to undo it.
- **Danger zone** boxes mark commands that can lose work or rewrite shared history:

> **Danger zone:** like this. Each one tells you how to undo the damage.

- **Try it** slides build a throwaway practice repo in `~/git-lab`. Paste the commands into a terminal; each ends with "what you should see". The code blocks have a **Copy** button.
- The last slide of each module is a **self-check** with hidden answers.

## Set up once

You need Git 2.40 or newer (some commands here, such as `git merge-tree --write-tree`, don't exist in older versions). Check:

```bash
git --version
```

Commits need a name and email. If these print nothing, set them:

```bash
git config --global user.name
git config --global user.email
```

```bash
git config --global user.name 'Your Name'
git config --global user.email 'you@example.com'
```

Two optional settings this course recommends, both explained later:

```bash
git config --global merge.conflictStyle zdiff3
git config --global branch.autoSetupMerge simple
```

## Older docs and older commands

Git 2.23 split the overloaded `git checkout` into two clearer commands. You'll see both in blogs and Stack Overflow answers:

| Old | New (used in this course) | Does |
|---|---|---|
| `git checkout feature` | `git switch feature` | move to a branch |
| `git checkout -b feature` | `git switch -c feature` | create a branch and move to it |
| `git checkout -- file.txt` | `git restore file.txt` | throw away edits to a file |
| `git reset HEAD file.txt` | `git restore --staged file.txt` | unstage a file |

`checkout` still works and isn't going away. The new commands just make it harder to discard work by accident.

## Commands in code blocks

Commands are shown without comments, because zsh (the default shell on macOS) pastes `# comments` as arguments and the command breaks. Explanations always sit outside the code block. Output that Git prints is shown in separate blocks, and hashes in it will differ on your machine.

=== lesson: snapshots-commits-hashes | Snapshots, commits and hashes
> **In one sentence:** Git saves a full snapshot of your project each time you commit, names it by a hash of its contents, and links it to the snapshot before it.

## Git is a database of snapshots

A **repository** (repo) is a project folder plus a hidden database of its history.

Many people imagine Git storing *changes* ("line 4 was edited"). It doesn't, at least not conceptually. Each time you **commit**, Git saves a **snapshot**: the full contents of every tracked file at that moment.

That sounds wasteful, but it isn't: if a file didn't change, the new snapshot simply points to the copy Git already has. Only changed files take new space.

```text
commit 1            commit 2            commit 3
 README.md  v1  ──►  README.md  (same) ──►  README.md  v2
 app.js     v1       app.js     v2          app.js     (same)
```

When you run `git diff` or look at a pull request, Git *computes* the difference between two snapshots on the fly. Diffs are views; snapshots are what's stored.

## What a commit is

A **commit** is one saved snapshot plus a little metadata:

- the snapshot (a pointer to the saved files),
- the **parent** commit(s): the commit(s) it came after,
- the **author** and **committer** (name, email, time),
- the commit **message**.

Because each commit points to its parent, commits form a chain going back to the very first commit:

```mermaid
gitGraph
  commit id: "a1f3"
  commit id: "7c2e"
  commit id: "e91b"
```

Each dot is a commit, labelled with the start of its hash: `a1f3` "Add README", `7c2e` "Add login page", `e91b` "Fix typo". The newest is on the right, and each points back to the one on its left.

## Hashes: a commit's name

Every commit has an ID like `e91b4c07d2…`: a 40-character **hash**. Git computes it from the commit's contents (snapshot, parents, author, time, message) using a hash function (SHA-1, or SHA-256 in newer repos).

Two consequences you'll rely on later:

1. **Same content, same hash; any change, a new hash.** Change one character of the message, or the parent, and it's a different commit with a different ID. That's why rebasing and cherry-picking create *new* commits.
2. **A hash identifies its whole history.** A commit's hash covers its parent's hash, which covers *its* parent's, and so on. Two repos with the same commit hash have identical history up to that point.

You can use the first 7 or so characters (`e91b4c0`) anywhere Git wants a commit, as long as they're unique in the repo.

## Distributed: every clone is a full copy

**Distributed** means every clone has the entire history. Your laptop's copy is as complete as the server's (Azure DevOps). You can commit, branch, view history and diff offline; only `fetch`, `pull` and `push` talk to the server.

This is also why "the server" isn't special to Git. It's just another copy that everyone agrees to share through.

=== lesson: the-git-folder | Inside the .git folder
> **In one sentence:** the `.git` folder *is* the repository; the files you edit are just one snapshot checked out from it.

## The .git folder

Run `git init` and Git creates a hidden `.git` folder. Everything Git knows lives there:

```text
my-project/
├── .git/                ← the repository: all history, branches, config
│   ├── HEAD             ← which branch you're on
│   ├── config           ← this repo's settings (remotes, upstreams…)
│   ├── objects/         ← every snapshot, file version and commit
│   ├── refs/heads/      ← your branches (tiny files holding a commit hash)
│   ├── refs/remotes/    ← your last-known copy of the server's branches
│   ├── refs/tags/       ← tags
│   ├── index            ← the staging area (next lesson)
│   └── logs/            ← the reflog: where each branch has pointed
├── src/                 ← your working files
└── README.md
```

Delete `.git` and the folder becomes plain files with no history. Copy the whole project folder somewhere else (including `.git`) and you've copied the repo.

> **Danger zone:** never edit files inside `.git` by hand unless a guide tells you exactly what to do; use Git commands. If you deleted `.git` by accident, the history is gone from this machine, but every other clone (and the server) still has it: clone again and copy your uncommitted files over.

## Try it: your first repo

This creates a practice folder `~/git-lab` that the course reuses. To start any exercise over, delete its folder.

```bash
mkdir -p ~/git-lab && cd ~/git-lab
git init -b main lab1 && cd lab1
echo 'hello' > greeting.txt
git add greeting.txt
git commit -m 'Add greeting'
git log --oneline
ls .git
cat .git/HEAD
cat .git/refs/heads/main
```

`git init -b main` creates a repo whose first branch is called `main`.

What you should see:

```text
[main (root-commit) 3b18e72] Add greeting
 1 file changed, 1 insertion(+)
 create mode 100644 greeting.txt
3b18e72 (HEAD -> main) Add greeting
COMMIT_EDITMSG  HEAD  config  description  hooks  index  info  logs  objects  refs
ref: refs/heads/main
3b18e72e0f4c9a1d6b2f8e7a5c0d9b1e2f3a4c5d
```

(`ls` may also show a `branches` folder, depending on your Git version, and your hashes will differ.)

Look at the last two lines: `HEAD` says "I'm on `main`", and the branch `main` is just a file holding one commit hash. That's the whole idea of a branch, and Module 4 builds on it.

## Self-check

1. Does Git store each commit as a list of changes or as a snapshot?
2. You change only the message of a commit. Is it the same commit?
3. What's in `.git/refs/heads/main`?

<details>
<summary>Answers</summary>

1. A snapshot of every tracked file (unchanged files are shared with earlier snapshots, so it stays small). Diffs are computed when you ask for them.
2. No. The hash covers the message, so it's a new commit with a new hash.
3. The hash of the commit that `main` currently points to, and nothing else.

</details>
