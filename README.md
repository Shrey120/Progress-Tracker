# Prep Tracker

A study tracker for two parallel tracks — DSA and non-DSA interview prep — organised as
sections → topics → problems. Static pages, no build step; an optional sign-in keeps a copy in the cloud.

## Run it

Open `index.html`. To serve locally: `python3 -m http.server 8000`

## Deploy

Push, then Settings → Pages → source `main` / root.
Live at `https://<username>.github.io/<repo>/`.

## What's loaded

**DSA — the full Striver A2Z sheet**, extracted from the live page: 18 sections, 60
topics, 473 problems with their real titles and difficulties.

The official total is 474. One problem in "Learn the basics" didn't extract — the page's
intro paragraph occupied the row where its title should have been. Every other section
matches its official count exactly. Add the missing one using the "Add a problem" row
inside any topic.

**Python for DSA** — 19 topics, 53 lessons, matching the Learn site, at the start of the DSA track.

**Interview prep** — 3 sections, 30 topics, 446 items, grouped by how much they actually
decide an interview outcome:

- **High leverage** (14 topics, 221 items) — JavaScript core, TypeScript, React, Next.js
  and rendering, SQL and Postgres, API design, auth and web security, testing, the Git
  course in four parts (Git 1: Foundations, Git 2: Branches and remotes, Git 3: Merge, rebase,
  cherry-pick, Git 4: Recovery and advanced), behavioural and remote, job search and offers
  (resume, referrals, CTC, negotiation).
- **Mid leverage** (12 topics, 185 items) — Node and backend, system design, caching,
  performance, browser and networking, HTML and CSS, Docker/CI-CD/cloud, Git and
  workflow (branching strategy, PR review, commit messages, secrets, monorepos; the
  rest moved into the Git course), design and engineering practice, AI application layer,
  machine coding round, low-level design.
- **Lower leverage** (4 topics, 40 items) — CS fundamentals, NoSQL, frontend system
  design, accessibility.

Every item carries a priority tier:

- `★★★` decides the outcome — must be automatic and cold
- `★★` will come up — needs working fluency and a real answer
- `★` recognise and reason about live; won't sink you

Items are ordered by tier inside each topic, and due dates are assigned in list order, so
`★★★` material always lands on the first days of a topic. If you fall behind, what slips
is the low-tier material — which is the right thing to lose.

## Views

**Module** — three levels. A section (e.g. Dynamic Programming) opens to its topics
(1D DP, DP on Strings…), and a topic opens to its problems. `–` and `+` change a topic's
length; later topics *in the same track* shift to match, so DSA and prep stay independent.
Search matches sections, topics and problem titles, and auto-expands to the hits.

The topic names and individual problems shown in the "Today" strip are clickable — clicking
one opens its section and topic below and scrolls to it, with a brief highlight so you can
find it in the full list immediately.

**Kanban Flow** — a live view of what's actually due, not the whole 700-item plan.
Each problem gets its own due date (see below), and:
- **Backlog** — its due date has passed and it's still not done. This happens whether
  or not you ever touched it — overdue is overdue.
- **In progress** — only problems you've explicitly marked in progress (via the checkbox
  in the exploded topic row). A problem due exactly today that you haven't touched yet
  does **not** appear here — it lives in the Today strip until you check it.
- **Completed** — done, regardless of when.

A problem not yet due, and not manually started, doesn't appear on this board at all —
it's still visible in the Module view and Calendar, just not cluttering the working set.

## How long things take

Every item carries an **estimate in minutes**, and every track has a **daily time budget**
(default: DSA 80 min, interview prep 40 min, which is 2 hours a day). A topic's length is its total
minutes divided by its track's daily minutes, rounded up. Change the budget with **Daily time** in
the footer and every topic's length is recomputed; the footer also shows hours left per track.

Where the estimates come from: each item is judged on its own, not by an Easy/Medium/Hard
bucket. The number is the time to learn it properly the first time: study the lesson or solve the
problem, try the code, take a short note, and be able to say or write it again. Revision is tracked
separately (the Revision tab). What drives each number:

- **Python for DSA**: the lesson's length, its runnable examples and how many practice exercises it
  has (15 to 90 minutes; the DP lesson is the longest).
- **Striver A2Z**: what the problem actually takes someone relearning DSA in Python, including a
  first attempt and studying the optimal idea. Trivial ones (Linear Search, Pattern 1) are 10
  minutes; standard ones 20 to 60; heavy ones get their real cost: Median of 2 sorted arrays and
  LFU Cache 120, Word Ladder II 150. Repeats of a pattern you just learned (Painter's Partition
  after Book Allocation) are short.
- **Interview prep**: how deep the concept is and what practising it involves. A small fact
  (optional chaining, `:has()`) is 10 to 15 minutes; core concepts 30 to 60; the event loop and
  OAuth 75; a system design or machine coding exercise 60 to 120, because you have to actually do
  it; behavioural stories 30 to 60 because you write your own; real tasks take what they take:
  the resume 4 hours, the portfolio 5.
- **Git course**: each lesson's reading plus its hands-on "Try it" in a practice repo (15 to 60
  minutes; promoting with cherry-picks is the longest).

Totals: DSA track about 341 hours (Python 36 + A2Z 305), interview prep about 282 hours (High
leverage 139 including the Git course's 28, Mid 120, Lower 23). At the default 80 + 40 minutes a
day the DSA track takes about 293 days and prep about 438. To finish both at the same time on 2
hours a day, set **Daily time** to about 65 minutes DSA and 55 minutes prep (about 315 days).

Times are shown at every level: each item, each topic header and each section header (with
what's left once you've started). The Progress tab has a **Time** panel (hours done, total and left
overall, by Easy/Medium/Hard and by track), and each section there shows its hours by difficulty and
each topic its hours done / total.

Item dates are coloured: overdue ones in red as "Due on <date>", today's in a glowing green-edged
pill ("Today · <date>"), future ones in grey.

Inside a topic, items are spread across its days in proportion to their minutes, so a run of long
items takes more calendar than a run of short ones. `-` and `+` still add or remove days by hand.

## Upgrading a saved plan

The plan is saved in the browser. When the built-in plan changes (new items, the Python section,
estimates), it carries a version number; on first load after an update, the saved plan is upgraded
in place: matching topics keep their items, statuses, dates and extra days, items take the current
built-in estimates, new built-in items and topics are added, and topics you imported yourself are
kept. Items the plan retires (the Git basics now covered by the Git course) are removed only if you
never touched them: no status, note, link, revision or pattern.

## Sync across browsers and laptops

Progress always lives in the browser first. Sign in from the chip in the top bar (tracker, note
pages and the Learn site) and `sync.js` also keeps a copy in your Supabase account:

- It uses the **fitness-hub** Supabase project (same email and password as the fitness site).
  Tables `public.prep_sync` (one row per saved copy: `tracker`, `learn`) and
  `public.prep_sync_history`, both locked to the signed-in user by row-level security.
- Changes upload a few seconds after you make them. The cloud is checked on load, when you return
  to the tab, and every minute.
- A new, empty browser never overwrites the cloud: after signing in it downloads your copy.
- If the same copy changed in two places, it asks which to keep; the other goes to history.
- The database also snapshots the previous version at most once a day (last 30 kept), so a bad
  overwrite can be undone from the Supabase table editor.
- Signing out keeps everything in that browser.
- `.github/workflows/keep-supabase-awake.yml` pings the project twice a week so a quiet free
  project is never paused.

## Backing up

**Backup** gives you the whole state as JSON to copy or download, plus a box to paste one back.
Keep one now and then as well as the cloud copy.

## Notes

JSX is compiled ahead of time to plain `React.createElement` calls, so there is no Babel
and no build step — the page only pulls React and ReactDOM from unpkg.com. It needs a
connection on first load and says so plainly if the CDN is blocked, rather than showing a
blank screen.
## LeetCode links

Every A2Z problem title that matches a LeetCode problem links straight to it (274 of 473). Titles
are unchanged; the mapping lives in `LC` next to the plan data, keyed by exact title, and was
checked against LeetCode's full problem list. 16 of them need LeetCode Premium and say so. The
rest carry a tag: **Not on LeetCode** (142 problems that live on GfG, Coding Ninjas or TUF) or
**Concept** (57 theory and algorithm lessons). Problems you add yourself show no tag.

## Links to lessons and problems

Every Python-for-DSA and interview-prep item opens its lesson on the Learn site; every A2Z problem
that exists on LeetCode opens it there. The lesson map (`LEARN`, keyed by `topic|title`) is
generated together with the plan data, and generation fails if any Learn lesson has no tracker
item, so the two can't drift apart and every lesson is timed.

## Notes, links and revision

Every problem and topic row has small buttons next to the remove ×:

- **↻ revision**: adds the item to the **Revision** tab (the count shows on the tab). DSA problems and
  interview-prep topics are listed separately, oldest-revised first, with "Mark revised" (counts
  how many times and when) and "Remove". Stored on the item as `rev`.
- **✎ note**: opens the note as its own page in a new tab (`note.html?id=<item id>`) to write, read, edit or delete it (and, for DSA problems, pick the
  pattern it used). The ✎ turns yellow when a note exists; Revision cards have a "Read note" button.
  Notes never expand the rows. Stored as `note` and `pattern`.
  Paste an Excalidraw selection (Ctrl+C in Excalidraw, Ctrl+V in the note) and it's stored as
  Excalidraw data and drawn with Excalidraw's own renderer (`vendor/excalidraw`, loaded only when
  a drawing is shown); "Copy for Excalidraw" puts it back on the clipboard to edit there. Pasted or
  picked images are scaled to 1400 px and stored as WebP. Both live in the item's `media`. Notes written earlier on the Learn
  site's Patterns page are moved onto their problems automatically.
- **🔗 link**: paste any URL (LeetCode, GfG, a video) and the title opens it. Your link wins over
  the built-in LeetCode one; clear it to go back. Stored as `link`.

All of these survive plan upgrades, backups and reloads.

## Design

The tracker uses the Learn site's design: same colours, fonts, top bar (Learn · Patterns · Tracker)
and light/dark theme, which is shared between the two pages (`prep-notebook.theme`). The pattern
list for notes comes from `learn/patterns.js`.

## Learn

`learn/` is a separate lesson site (Python for DSA, then the interview-prep topics) with
in-browser Python exercises, linked from the tracker's **Learn** button and served at
`/learn/`. See `learn/README.md`.
