---
course: git
module: cheat-sheet-glossary
title: Cheat sheet and glossary
level: Part 4: Recovery and advanced
icon: 📋
tagline: I want to… → run…, and every term in the course in plain words
order: 220
---
=== lesson: cheat-sheet | Cheat sheet: I want to…
> **In one sentence:** the commands from the whole course, by task; each links back to a module if you need the why.

## Everyday

| I want to… | Run |
|---|---|
| see what's changed | `git status -sb` |
| see unstaged / staged changes | `git diff` / `git diff --staged` |
| stage part of a file | `git add -p` |
| commit staged changes | `git commit -m '…'` |
| see the history graph | `git log --oneline --graph --all` |
| start work from the latest development | `git fetch && git switch -c feature/x --no-track origin/development` |
| push a new branch with the right upstream | `git push -u origin feature/x` |
| check a branch's upstream | `git status -sb` or `git branch -vv` |
| fix a wrong upstream | `git push -u origin feature/x:feature/x` or `git branch -u origin/feature/x` |
| update from the server, no surprise merges | `git pull --ff-only` |
| put work aside / bring it back | `git stash push -m '…'` / `git stash pop` |
| stash one file | `git stash push -m '…' -- path/to/file` |

## Combining and copying

| I want to… | Run |
|---|---|
| merge a branch into mine | `git merge <branch>` (always a merge commit: `--no-ff`) |
| preview a merge for conflicts | `git merge-tree --write-tree --name-only <ours> <theirs>` |
| back out of a conflicted merge | `git merge --abort` |
| update my branch linearly | `git fetch && git rebase origin/development` |
| tidy my commits before a PR | `git rebase -i origin/development` |
| copy a commit to this branch | `git cherry-pick -x <hash>` |
| copy a whole merged PR as one commit | `git cherry-pick -x -m 1 <merge-commit>` |
| list a merged PR's commits | `git log --oneline --no-merges M^1..M^2` |
| see what's not yet promoted | `git cherry -v origin/staging-stable origin/development` |
| check whether two commits are the same change | `git show A \| git patch-id --stable` (and the same for B) |

## Undo and recovery

| I want to… | Run |
|---|---|
| discard edits to a file | `git restore <file>` |
| unstage a file | `git restore --staged <file>` |
| fix the last commit (not pushed) | `git commit --amend` |
| uncommit, keep changes | `git reset --soft HEAD~1` |
| undo a pushed commit safely | `git revert <hash>` |
| undo a merged PR | `git revert -m 1 <merge-commit>` |
| undo the merge/rebase I just did | `git reset --hard ORIG_HEAD` |
| find a lost commit | `git reflog`, then `git branch rescue <hash>` |
| see if a shared branch was force-pushed | `git reflog show origin/<branch>` (look for `forced-update`) |
| check my branch's base still exists | `git merge-base --is-ancestor <base> origin/development` |
| count commits my branch adds | `git rev-list --count origin/development..HEAD` |
| rebuild my branch on a reset base | `git rebase --onto origin/development <old-base> <branch>` |
| force-push my own branch safely | `git push --force-with-lease` |

## Investigating

| I want to… | Run |
|---|---|
| commits in B but not A | `git log --oneline A..B` |
| differences on both sides | `git log --oneline --left-right --cherry-pick A...B` |
| what a PR would show | `git diff A...B` |
| search messages | `git log --oneline --grep '…'` |
| find when code was added/removed | `git log --oneline -S '…'` |
| one file's history | `git log --follow -p -- path` |
| who last changed these lines | `git blame -w -L 40,60 path` |
| find the commit that broke it | `git bisect start <bad> <good>`, `git bisect run <test>` |
| read a file on another branch | `git show origin/staging-stable:path` |
| search another branch's code | `git grep -n '…' origin/staging-stable` |
| tag a release | `git tag -a v1.4.0 -m '…' && git push origin v1.4.0` |
| work on two branches at once | `git worktree add -b hotfix ../repo-hotfix origin/staging-stable` |
| skip hooks once | `git commit --no-verify` or `git -c core.hooksPath=/dev/null commit` |

## Recommended settings

```bash
git config --global merge.conflictStyle zdiff3
git config --global branch.autoSetupMerge simple
git config --global push.default simple
git config --global pull.ff only
git config --global fetch.prune true
git config --global push.followTags true
git config --global alias.lg 'log --oneline --graph --decorate --all'
```

=== lesson: glossary | Glossary
> **In one sentence:** every term used in this course, in plain words.

## A–D

| Term | Meaning |
|---|---|
| **ancestor** | a commit reachable by following parents from another commit |
| **annotated tag** | a tag object with tagger, date and message; used for releases |
| **bare repository** | a repo with only the database (no working files), like a server's |
| **bisect** | binary search through history to find the first bad commit |
| **blame** | shows which commit last changed each line of a file |
| **blob** | the object storing one file's contents |
| **branch** | a movable name pointing at a commit; moves when you commit on it |
| **branch policy** | Azure DevOps rules on a branch: required reviewers, builds, merge types |
| **cherry-pick** | apply the change from an existing commit as a new commit on the current branch |
| **clone** | a full copy of a repository, history included |
| **commit** | a saved snapshot plus parent(s), author, committer and message |
| **conflict** | both sides changed the same lines; Git needs you to decide |
| **detached HEAD** | HEAD points straight at a commit, not a branch |
| **diff** | the computed difference between two snapshots |

## F–P

| Term | Meaning |
|---|---|
| **fast-forward** | moving a branch forward to a descendant commit, with no merge commit |
| **fetch** | download commits and update remote-tracking branches; never changes your branches or files |
| **force-push** | push that moves the server's branch even if commits are lost; `--force-with-lease` is the safe form |
| **hash** | a commit's (or object's) ID, computed from its contents |
| **HEAD** | "where you are": usually points at the current branch |
| **hook** | a script Git runs automatically at an event (pre-commit, commit-msg, pre-push…) |
| **index / staging area** | the draft of the next commit; filled by `git add` |
| **merge** | combine two lines of history; creates a merge commit unless it can fast-forward |
| **merge base** | the most recent common ancestor of two branches |
| **merge commit** | a commit with two (or more) parents |
| **ORIG_HEAD** | where the branch was before the last merge, rebase or reset |
| **origin** | the default name for the remote you cloned from |
| **packfile** | a compressed file storing many objects as deltas |
| **parent** | the commit a commit was made on top of |
| **patch ID** | a hash of a commit's change, equal for copies made by cherry-pick or rebase |
| **pull** | fetch, then integrate the upstream into the current branch |
| **pull request (PR)** | a request to merge one branch into another, with review, on Azure DevOps |
| **push** | upload commits and move the server's branch |

## R–W

| Term | Meaning |
|---|---|
| **rebase** | replay your commits on a new base, creating new commits |
| **ref** | a name (branch, tag, remote-tracking branch, HEAD) pointing at an object |
| **reflog** | local history of where HEAD and each branch have pointed |
| **refspec** | `<source>:<destination>` in fetch or push, e.g. `fix:fix` |
| **remote** | a named URL of another copy of the repo |
| **remote-tracking branch** | your local record of a server branch, e.g. `origin/development` |
| **repository (repo)** | a project plus its full history in `.git` |
| **reset** | move the current branch to another commit (soft/mixed/hard decide the index and files) |
| **restore** | copy file versions back into the working tree or index |
| **revert** | a new commit undoing an earlier commit's change |
| **snapshot** | the full state of every tracked file at one commit |
| **squash** | combine several commits' changes into one commit |
| **stash** | a saved set of uncommitted changes, set aside to re-apply later |
| **tag** | a fixed name for a commit, usually a release |
| **three-way merge** | merging by comparing both tips against their merge base |
| **tree** | the object listing a folder's files and subfolders |
| **untracked file** | a file Git doesn't know about yet |
| **upstream / tracking branch** | the remote branch your local branch is paired with |
| **working tree** | the files on disk you edit |
| **worktree (linked)** | an extra folder checked out from the same repo on another branch |
