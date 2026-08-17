# PRD — Labs (case studies / evidence)

## Purpose / user

The proof page. Users land here from every stat callout on the site. Two audiences:

1. **The verifier** — clicked "2642 → 367 ms" and wants to see it's real: methodology, iteration log, and a link to the actual public PR they can read line by line.
2. **The methodology learner** — wants to see what a finished lab looks like before running one, including what a *ditched* track looks like.

Framing rule: these are **labs, not testimonials**. Present them like published experiments — conditions, results, verdicts — never like customer logos.

## URL path

`/labs`

Anchors per lab: `/labs#diffui`, `/labs#bb`, `/labs#infrared`. One page for v1; split into per-lab pages only if/when there are more than ~4 labs.

## Sections and copy beats

### 1. Header

- H1 beat: **"The labs."**
- Subhead: "Every technique in the catalog traces back to one of these. The branches are public, experimental, and deliberately unmerged — the point of a lab is finding out what's worth shipping, not shipping it."

### 2. Lab 1 — DiffUI: signed-in app load (`#diffui`)

- **Status stamp:** COMPLETE — keep/ditch done. (Status stamps are a brand element: chartreuse ink-stamp look.)
- **Setup beat:** "A production web app's signed-in routes sat at ~2.6 s to content at 40 ms RTT — first paint was waiting on `/api/me`, a 2.6 MB critical JS graph, and live list fetches."
- **Headline results table:**
  - `/app/projects` cold rtt40: **2642 → 367 ms** (7.2×)
  - `/app/brands`: **2651 → 381 ms** · brand detail: **2879 → 398 ms**
  - Warm load JS requests: **107 → 0** · warm grid **1086 → 144 ms**
- **What moved it:** three bullets — route-scoped embedded boot payloads; route-aware split + modulepreloads of *this* route's subtree; content-hashed immutable JS (import map). Each bullet deep-links to its `/techniques` anchor.
- **What got rejected:** thumbnail preloading (grid 480 → 557 ms; slow-4G LCP nearly doubled), `fetchpriority=high` (wash), further JS splits (below noise floor — rejected *without implementing*, from a census).
- **Source link:** PR #139 on jjcm/diffui, branch `cursor/speed-lab-autoresearch-b738`, `SPEED_LAB.md` iteration inventory. Label: "Read the full lab log →".

### 3. Lab 2 — bb: Electron editor input + load (`#bb`)

- **Status stamp:** COMPLETE — keep/ditch done; one track ditched.
- **Setup beat:** "Pasting 1 MB of minified JS into an Electron composer froze it for two seconds and left ~20 ms of JS on every subsequent keystroke."
- **Headline results table:**
  - 1 MB Markdown parse: **2059 → 10 ms** (superlinear → linear)
  - Per-keystroke JS: **~20 ms removed** (decorations mapped not rebuilt; windowed typeahead; no per-keystroke stringify/re-render)
  - `/` route-ready load: **2494 → 1721 ms**
- **The ditched track (give this real space):** "Track B explored replacing the Electron wrapper entirely. Verdict: ditched — keep Electron. A lab that can kill its own biggest idea is the reason you can trust the ones it keeps."
- **Source link:** PR #1 on jjcm/bb.

### 4. Lab 3 — Infrared: report scheduler render/data-pull caching (`#infrared`)

- **Status stamp:** IN PROGRESS.
- Two sentences max: "A report-scheduling product's render and data-pull caching lab is running now. Results land here — and needle-movers land in the technique catalog — after the keep/ditch pass." No numbers, no promises of numbers.
- No source link while running (private repo; decide at close whether the log becomes public).

### 5. "Run one on your app" CTA band

Beat: "The catalog is what past labs learned. The next lab is yours." + `npx makefaster` chip + muted line `makefaster https://yoursite.com`.

## Primary CTA

`npx makefaster` chip in the closing band.

## What to pull from the labs vs what stays generic

**From labs:** everything in sections 2–4 — numbers verbatim from SKILL.md / README / PR descriptions; rejected-iteration details; PR links. When describing DiffUI, it's fine to name it (public repo, and it cross-promotes); describe bb as "an Electron notes/composer app" plus the PR link.

**Stays generic:** header framing, status-stamp component, CTA band.

**Explicit exclusions:**
- Do not link Infrared internals or name the client beyond "a report-scheduling product" until Jacob clears it.
- Do not present lab branches as installable improvements; every PR link carries the caption "experimental — intentionally unmerged."

## Acceptance notes for the HTML port

- Vanilla HTML/CSS/JS; results tables are `<table>`; status stamps are CSS (transform + border), not images.
- Each lab section is an `<article>` with its stable anchor; stat callouts elsewhere on the site must link to these anchors (e.g. `/labs#diffui`), so anchor names are part of the site contract — don't rename casually.
- External PR links get `rel="noopener"` and a visible "GitHub ↗" affordance so users know they're leaving the site.
- The Infrared section must be trivially updatable: structure it identically to the other two labs with the results table initially absent, so closing the lab is an additive edit.
- No screenshots of PRs (they rot); text + links only.
