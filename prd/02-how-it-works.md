# PRD — How it works

## Purpose / user

The reader who is interested but not yet convinced the loop is rigorous — typically a tech lead deciding whether to let an agent run this in a work repo. This page explains the **autoresearch loop** end to end: what the agent will actually do, what guardrails constrain it, and what artifacts it leaves behind. After reading, they should be able to predict the shape of the PR the lab produces (experimental branch, lab log, keep/ditch table) before running it.

Secondary user: someone who ran `makefaster` and wants to understand or audit what happened.

## URL path

`/how-it-works`

## Sections and copy beats

### 1. Header

- H1 beat: **"One hypothesis at a time, or it doesn't count."**
- Subhead: "Make Faster doesn't apply a checklist to your repo. It runs a lab: baseline, hypothesize, change one thing, re-measure, keep or revert. Here's the full loop."

### 2. The loop (expanded MEASURE / RESEARCH / TEST / SHIP)

Reuse the four-card visual system from the landing, but each card expands into a full block. Content per block (sourced from the README paste-prompt's hard rules):

- **MEASURE**
  - Pick **one user-felt metric**: first content, LCP, TBT, or input latency. Not a synthetic score.
  - Fixture must look like production: signed in, real asset weight, a genuinely large paste.
  - Baseline = median of several runs, recorded cold and (when relevant) warm and slow-network — *written down before touching code*.
  - Pull-quote beat: "The DiffUI lab ran every measurement at 40 ms RTT and slow-4G. Localhost numbers lie — and so do unrealistic fixtures: an empty two-card grid on Slow 3G showed none of a thumbnail win that was real on production-shaped data."
- **RESEARCH**
  - One sentence: "X is on the critical path; removing/deferring it should drop metric M."
  - Hypotheses come from the technique catalog — patterns that already moved a needle — plus profiling of *this* repo, not generic best-practice lists.
- **TEST**
  - Implement only the hypothesis. Re-measure identically. Keep or revert **on the numbers**.
  - A wash is a reject unless there's a first-principles reason, and then it's labeled as such.
  - Correctness gates every iteration: "a faster broken page is a reject."
- **SHIP**
  - Everything lands on a clearly named experimental branch marked DO NOT MERGE.
  - The keep/ditch pass scores every kept iteration on **speed / complexity / maintainability** before anything is proposed for main.
  - High-complexity keeps require a pinning test that makes the failure mode loud.

### 3. The artifacts

Show (as styled static mock, not screenshots requiring upkeep) the three things a lab leaves in your repo:

1. **The lab log** — iteration number, one-line change, before → after, verdict (kept / rejected / skipped), main tradeoff. Show 3–4 real rows from the DiffUI `SPEED_LAB.md` inventory, including at least one **rejected** row (e.g. "preload first 8 thumbnails — grid 480 → 557 ms — REVERTED") to demonstrate the loop actually rejects things.
2. **The experimental branch / PR** — marked DO NOT MERGE; harnesses and rejected variants stay there as evidence.
3. **The keep/ditch table** — the honest scoring that decides what's worth carrying to main.

### 4. Why rejection is the feature

Short manifesto block, 3–5 sentences. Beat: "Most optimization advice is a list of things to add. A lab is a machine for finding out which of them are false in *your* app. In our labs, `fetchpriority=high` was a wash, thumbnail preloading was a regression, three plausible dashboard optimizations (sparkline splits, lazy whole-tab charts, an analytics cache) got measured and ditched, and an entire migrate-off-Electron track was killed in favor of keeping Electron. One lab ran three hypotheses against a ~405 ms HUD, missed on all three, identified a −47 ms ceiling, and concluded the right move was to stop. The catalog's 'do not' column is earned, not copied."

### 5. What it needs from you

Honest requirements list:

- A coding agent that reads Agent Skills (Cursor, Claude Code, Codex — link `/docs` compatibility table).
- A way to run your app locally with a production-like fixture (the agent will ask/figure it out, but signed-in flows may need a test account).
- Tolerance for an experimental branch and some agent runtime. Beat: "A lab is iterations, not a single prompt-response."

### 6. CTA band

Repeat the `npx makefaster` chip + "then: `makefaster https://yoursite.com`" line. Secondary link: "Read a full lab log" → `/labs`.

## Primary CTA

`npx makefaster` copy chip (CTA band, also in nav).

## What to pull from the labs vs what stays generic

**From labs:**
- Lab-log sample rows: use real DiffUI iteration rows (embed-boot-payload win, thumbnail-preload rejection) and the bb PR #2 verdict ("ditch migrating off Electron; keep Electron — and keep the perf harness the track produced") as the example of *ditching an entire track*.
- bb PR #3 as the example of a lab that ends with "stop": three misses against a ~405 ms production HUD, remaining ceiling ~−47 ms (defer `@bb/server-contract` past first paint), verdict never-merge. Use it in section 4.
- Infrared's ditch list (sparkline split, lazy whole-tab charts, product-analytics cache) as the section-4 example that rejection happens in every lab, not just one.
- The measurement-conditions detail (rtt40 / slow-4G medians; DiffUI's empty-grid Slow 3G fixture failing to show a real win — "fixtures must look like production") from the DiffUI lab. That caveat belongs in the MEASURE block's pull-quote territory.

**Stays generic:**
- The four loop-step explanations (they restate README hard rules — method, not app-specific).
- "What it needs from you."

## Acceptance notes for the HTML port

- Vanilla HTML/CSS/JS. The expanded cards should be plain sections — no accordion/tab JS; the page reads top-to-bottom as a document.
- Lab-log mock is an HTML `<table>`, styled to the stamped-paper look — not an image — so it stays legible, selectable, and cheap.
- Anchor ids on each loop step (`#measure`, `#research`, `#test`, `#ship`) so the landing cards can deep-link.
- Keep the page under ~1500 words of body copy; the technique detail lives on `/techniques`, not here.
- All numeric claims must match `SKILL.md` / lab PRs exactly; add an HTML comment next to each number citing its source line so future edits don't drift.
