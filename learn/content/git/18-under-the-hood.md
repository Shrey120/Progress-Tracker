---
course: git
module: under-the-hood
title: Under the hood
level: Part 4: Recovery and advanced
icon: ⚙️
tagline: Blobs, trees, commits, refs, cat-file, packfiles, and why branches are cheap
order: 218
---
=== lesson: blobs-trees-commits | Blobs, trees and commits
> **In one sentence:** Git's database holds just a few kinds of objects (blobs for file contents, trees for folders, commits for snapshots), each named by the hash of its contents.

## The object types

| Object | Holds | Like |
|---|---|---|
| **blob** | one file's contents (no name, no permissions) | a file's bytes |
| **tree** | a list of names → blobs (files) and trees (subfolders), with modes | a folder listing |
| **commit** | one root tree + parent commit(s) + author, committer, message | a snapshot with metadata |
| **tag** (annotated) | a pointer to an object + tagger and message | a labelled bookmark |

```text
commit 5e6f7a8 ──► tree 0fb722a (the project root)
   │                   ├── blob 8b7d65b   app.txt
   │                   └── tree 3a4b5c6   src/
   │                           └── blob 9c8d7e6   login.ts
   └── parent ──► commit 1305b65 ──► tree … (the previous snapshot)
```

Every object is stored under its hash. Identical content gets the same hash, so it's stored once. That's how a snapshot of an unchanged file costs nothing: the new tree just points at the same blob.

## Looking inside with cat-file

```bash
git cat-file -t HEAD
git cat-file -p HEAD
git cat-file -p 'HEAD^{tree}'
git cat-file -p 8b7d65b
```

- `-t`: the object's type.
- `-p`: pretty-print its contents.
- `HEAD^{tree}`: the root tree of HEAD's commit.

```text
commit
tree 0fb722a7b54cd8b24d2c43bf6e11f45ffd9ced03
parent 1305b6550bce9aed5a33590ac534d207a3c452f0
author T <t@x> 1796982072 +0530
committer T <t@x> 1796982072 +0530

dev edits b
100644 blob 8b7d65b9ea4032aef6a418561f56e56e645475b2	app.txt
100644 blob 587be6b4c3f93f93c489c0111bba5596147a26cb	other.txt
```

That's a whole commit: a tree, a parent, two signatures and a message. A merge commit simply has two `parent` lines. Change any of it and the hash changes, which is the reason behind the new hashes in rebase, amend and cherry-pick.

=== lesson: refs-and-packfiles | Refs, packfiles and why branches are cheap
> **In one sentence:** branches and tags are tiny files (refs) holding a hash, and the objects they point to are compressed into packfiles, which is why creating a branch is instant and a repo with years of history stays small.

## Refs

A **ref** is a name for a hash:

```text
.git/HEAD                              ref: refs/heads/development
.git/refs/heads/development            e540833626252bf561b1baaebfd1329c908678ee
.git/refs/remotes/origin/development   e540833…
.git/refs/tags/v1.4.0                  9a8b7c6…
.git/packed-refs                       many refs in one file (after gc)
```

Creating a branch writes one 41-byte file. Switching branches rewrites `HEAD` and updates your files. Nothing is copied. That's why branches are cheap: make as many as you like.

```bash
git rev-parse development
git show-ref --heads
```

## Loose objects and packfiles

New objects are first written as individual compressed files (**loose objects**) in `.git/objects/ab/cdef…`. Periodically (and on push, fetch and `git gc`), Git combines them into **packfiles** (`.git/objects/pack/*.pack`), storing similar objects as deltas against each other and compressing them.

```bash
git count-objects -vH
git gc
```

So conceptually every commit is a full snapshot (Module 1), but on disk Git saves space with deltas. Both are true at different layers.

## How it all fits

```mermaid
flowchart LR
  HEAD["HEAD"] --> BR["refs/heads/development"]
  BR --> C2["commit e540833"]
  C2 -->|parent| C1["commit 1305b65"]
  C2 --> T2["tree 0fb722a"]
  T2 --> B1["blob app.txt"]
  T2 --> B2["blob other.txt"]
  C1 --> T1["tree (previous)"]
  T1 --> B2
```

The previous tree reuses the same `other.txt` blob, because unchanged files are shared between snapshots.

## Self-check

1. Two commits contain an identical `README.md`. How many blobs store it?
2. What is a branch, physically?
3. Why does amending a commit change its hash?

<details>
<summary>Answers</summary>

1. One. Same content, same hash, stored once; both trees point to it.
2. A ref: a small file (or a line in `packed-refs`) containing a commit hash.
3. The hash is computed from the commit's contents (tree, parents, author, committer, message). Amending changes at least the committer time, often the tree or message, so it's a new object with a new hash.

</details>
