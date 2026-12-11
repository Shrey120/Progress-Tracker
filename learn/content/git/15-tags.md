---
course: git
module: tags
title: Tags and releases
level: Part 4: Recovery and advanced
icon: 🔖
tagline: Lightweight vs annotated tags, pushing tags, describe, and releases
order: 215
---
=== lesson: tags-and-releases | Tags and releases
> **In one sentence:** a tag is a fixed name for one commit (a branch that never moves), used to mark releases such as `v1.4.0`.

## Branch vs tag

Both are names pointing at a commit. A **branch** moves when you commit; a **tag** stays put forever. That makes tags right for "this exact code is what we released".

```mermaid
gitGraph
  commit id: "A"
  commit id: "B" tag: "v1.3.0"
  commit id: "C"
  commit id: "D" tag: "v1.4.0"
  commit id: "E"
```

## Creating tags

```bash
git tag -a v1.4.0 -m 'Release 1.4.0: remember-me, payment retries'
git tag -a v1.4.1 9f8e7d6 -m 'Hotfix 1.4.1'
git tag v1.4.0-rc1
git tag -l 'v1.4*'
git show v1.4.0
```

- **Annotated** (`-a` with `-m`): a real object with tagger, date and message. Use these for releases.
- **Lightweight** (no `-a`): just a name, like a branch that never moves. Fine for personal bookmarks.
- Give a commit to tag something other than HEAD.
- `-l '<pattern>'`: list matching tags.

## Sharing tags

Tags aren't pushed with `git push` by default.

```bash
git push origin v1.4.0
git push --follow-tags
git fetch --tags
git push origin --delete v1.4.0-rc1
```

- Push one tag by name.
- `--follow-tags`: push commits plus any **annotated** tags pointing at them. A good default: `git config --global push.followTags true`.
- Delete a tag on the server with `--delete` (and locally with `git tag -d`).

> **Danger zone:** moving a published tag (`git tag -f v1.4.0 <other>` then force-pushing it) means different people have different code under the same release name, and Git won't update a tag someone already fetched. Never re-tag a release; make `v1.4.1` instead.

## git describe

```bash
git describe --tags
```

```text
v1.4.0-12-g3c4d5e6
```

That reads "12 commits after `v1.4.0`, at commit `3c4d5e6`" (the `g` stands for git). Build pipelines use it to stamp version numbers.

## On Azure DevOps

Tags appear under **Repos → Tags**, where you can create one on any commit. Release pipelines can trigger on tags matching a pattern such as `v*`. The usual flow: merge to `main`, tag the merge commit `vX.Y.Z`, push the tag, and the pipeline builds and deploys that exact commit.

## Self-check

1. What's the practical difference between a branch and a tag?
2. You created `v2.0.0` locally and pushed your commits. Is the tag on the server?
3. Why prefer annotated tags for releases?

<details>
<summary>Answers</summary>

1. A branch moves forward with new commits; a tag stays on one commit forever.
2. No. Tags need `git push origin v2.0.0` (or `--follow-tags` for annotated tags).
3. They record who tagged it, when and why (a message), are what `--follow-tags` pushes, and are what `git describe` uses by default.

</details>
