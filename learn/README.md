# Prep Notebook

Lessons with runnable exercises: Python for DSA first, then the interview-prep topics from the
Prep Tracker, then a Git course from zero to advanced (`content/git/`, 20 modules, 52 lessons)
with Mermaid history diagrams and hands-on "Try it" exercises in a practice repo. A static site with no build step at deploy time; Python runs in the browser with
Pyodide inside a web worker.

The **Patterns** page (`#/patterns`, data in `patterns.js`) trains problem recognition: a cheat
guide: how to go from brute force to optimal (method + moves table), then a card per pattern with
its signals, the brute force it replaces, and classic LeetCode problems to practise on. The tracker
loads the same `patterns.js` for the pattern picker in its per-problem notes.

Notes and revision live in the tracker (✎ and ↻ on any problem or topic), not here.

## Run locally

    python3 -m http.server 8000      # then open http://localhost:8000

## Edit content

Lessons live in `content/<course>/*.md`. After editing, rebuild `content.js` and check every
exercise:

    python3 build.py --verify

`--verify` runs each reference solution against its tests and confirms each starter does not
already pass. The file format is documented at the top of `build.py`. `content/courses.json`
holds course descriptions and the planned interview-prep outline; written lessons replace their
planned entries by id.

## Deploying changes

`index.html` loads `styles.css`, `content.js`, `app.js` and `patterns.js` with a `?v=` date.
Bump it when you change any of them, so browsers fetch the new files instead of a cached copy.

## Diagrams, callouts and copy buttons

- A ```` ```mermaid ```` block renders as a diagram (git graphs, flowcharts). Mermaid 11
  (`vendor/mermaid/`, MIT) loads only when a slide has one, and redraws when you switch theme.
- A blockquote starting **Danger zone** is shown in red, **In one sentence** in blue, and
  **Try it** in green.
- `bash`, `sh` and `text` code blocks get a **Copy** button. Keep `# comments` out of command
  blocks: zsh pastes them as arguments.

## How exercises run

`runner-worker.js` loads Pyodide from jsDelivr (or from `vendor/pyodide/` if present, which is
git-ignored and only used for offline testing). Each run gets 8 seconds; after that, or after a
browser stack overflow, the worker is replaced. An `assert a == b` test with no message reports
the expected and actual values.

In-browser recursion limits: plain functions nest past 16,000 calls; functions wrapped in
`@cache`/`lru_cache` about 450, so keep memoised tests at or below that depth.

## Progress

Stored in this browser's localStorage (read lessons, solved exercises, your code). Use
"Backup progress" in the sidebar to copy or download it.

## Moving to its own repo and Vercel

The folder is self-contained. Copy it to a new repo and import that repo in Vercel as a static
site (framework preset "Other", no build command, output directory = root).

## Sync

Progress is saved in the browser (`prep-notebook.v2`). Signing in from the chip in the top bar
also keeps it in your account, through `../sync.js` shared with the tracker; see the tracker's
README for how it works.
