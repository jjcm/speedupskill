# PRD — Labs (case studies / evidence)

## Purpose / user

The proof page. Users land here from every stat callout on the site. Two audiences:

1. **The verifier** — clicked "2642 → 395 ms" and wants to see it's real: methodology, iteration log, and a link to the actual PR they can read line by line.
2. **The methodology learner** — wants to see what a finished lab looks like before running one, including what a *ditched* track looks like and what a lab that says "stop, you're already fast" looks like.

Framing rule: these are **labs, not testimonials**. Present them like published experiments — conditions, results, verdicts — never like customer logos. All three labs are now complete (keep/ditch done); every number below comes from the Eng-Manager-confirmed lab evidence — do not substitute or invent others.

## URL path

`/labs`

Anchors per lab: `/labs#diffui`, `/labs#bb`, `/labs#infrared`. One page for v1; split into per-lab pages only if/when there are more than ~4 labs.

## Sections and copy beats

### 1. Header

- H1 beat: **"The labs."**
- Subhead: "Every technique in the catalog traces back to one of these. The branches are public, experimental, and deliberately unmerged — the point of a lab is finding out what's worth shipping, not shipping it."

### 2. Lab 1 — DiffUI: signed-in app load (`#diffui`)

- **Status stamp:** COMPLETE — keep/ditch done; keepers extracted to a filtered PR. (Status stamps are a brand element: chartreuse ink-stamp look.)
- **Setup beat:** "A production web app's signed-in routes sat at ~2.6 s to content at 40 ms RTT — first paint was waiting on `/api/me`, a 2.6 MB critical JS graph, and live list fetches."
- **Headline results table:**
  - `/app/projects` cold rtt40, full lab: **2642 → 395 ms**
  - Warm load JS requests: **107 → 0** (content-hashed immutable modules; from the lab inventory in `SKILL.md`)
- **What the keepers were** (per the extract PR — each bullet deep-links to its `/techniques` anchor):
  - Boot embeds: `/api/me`, workspaces, first projects page, folders/brands — resolved server-side, scoped to the route.
  - Import-map versioning (content-hashed, immutable JS; kills the warm 304 storm).
  - 2× thumbnail ladder: 128/256/512/1024, with list covers pinned at 256 on both dpr1 and dpr2.
- **What got rejected or didn't reproduce** (give this equal visual weight):
  - Thumbnail preloading — grid measurably slower; reverted (from the lab inventory).
  - `fetchpriority=high` — wash; reverted rather than keep an unmeasurable change.
  - Honesty beat, verbatim caveat: "An empty-grid fixture on Slow 3G did not show the thumbnail-ladder win — two cards, no thumbnails to ladder. Fixtures have to look like production or they measure nothing."
- **Source links:** full lab: PR #139 on jjcm/diffui (`cursor/speed-lab-autoresearch-b738`, `SPEED_LAB.md` inventory). Extracted keepers: PR #141 (`cursor/speed-lab-filtered-keepers-a66a` @ `0d74c85`). Both labeled "experimental — intentionally unmerged." Label: "Read the full lab log →".

### 3. Lab 2 — Infrared: RBM Report Scheduler dashboards (`#infrared`)

- **Status stamp:** COMPLETE — keep/ditch done.
- **Setup beat:** "A report-scheduling product's dashboards were pulling and rendering everything before first paint — LCP sat between 3.5 and 4 s across every major tab, and product load on Slow 3G took over 11 seconds."
- **Headline results table (Lighthouse LCP, kept set):**
  - Performance tab: **3948 → 2801/2817 ms**
  - Campaigns: **3592 → 2732 ms**
  - NVR: **3676 → 2737 ms**
  - Search Themes: **3690 → 2567 ms**
  - Playwright Slow 3G product load: **11.2 s → 8.8 s**
- **KEEP:** SSR of the first dashboard payload · `getZonedYmd` Intl formatter cache · lazy-load dnd-kit · Performance tab warms the NVR cache.
- **DITCH:** sparkline code split · lazy-loading whole-tab charts · product-analytics cache. Beat: "Three plausible-sounding optimizations, measured, ditched. That's the loop working."
- **Source link:** PR #1 on kaenamiller/infrared, same "experimental — intentionally unmerged" label. (Confirm repo visibility before linking; if the repo is private at launch, keep the writeup and drop the link — do not paraphrase numbers differently to compensate.)

### 4. Lab 3 — bb: Electron editor input (`#bb`)

- **Status stamp:** COMPLETE — three PRs, one big win, two honest stops.
- **Setup beat:** "Pasting 1 MB of minified JS into an Electron composer froze it for two seconds. Three separate lab tracks ran; only one found a user-visible win — and the lab says so."
- **PR #1 — the paste win:**
  - 1 MB Markdown parse: **2059 → 10.05 ms** (superlinear → linear delimiter pairing; windowed scans; no per-keystroke stringify/re-render).
  - Honesty sub-beat: "A route-ready load improvement (2494 → 1721 ms) measured in the harness **did not show up in a real browser** — the harness was waiting past the HUD paint. On-Mac Playwright HUD: 323 vs 322 ms, a tie. It's in the log as exactly that."
- **PR #2 — the ditched migration:** "Track B explored migrating off Electron entirely. Verdict: **ditch the migration, keep Electron** — and keep the perf harness the track produced. A lab that can kill its own biggest idea is the reason you can trust the ones it keeps."
- **PR #3 — the loop that stopped:** "An overnight HUD-latency loop ran three hypotheses against a production HUD of ~405 ms. Three misses. Remaining ceiling identified: deferring `@bb/server-contract` past first paint, worth about −47 ms. The lab's conclusion: not worth it, stop. Marked never-merge."
- **Source links:** PRs #1, #2, #3 on jjcm/bb, each with the "experimental — intentionally unmerged" label.

### 5. "Run one on your app" CTA band

Beat: "The catalog is what past labs learned. The next lab is yours." + `npx makefaster` chip + muted line `makefaster https://yoursite.com`.

## Primary CTA

`npx makefaster` chip in the closing band.

## What to pull from the labs vs what stays generic

**From labs:** everything in sections 2–4 — numbers verbatim from the confirmed evidence above (2642→395, 107→0, the four Infrared LCP pairs, 11.2→8.8 s, 2059→10.05, 323 vs 322, ~405 ms, −47 ms). DiffUI can be named (public repo, cross-promotes). Describe bb as "an Electron notes/composer app" plus PR links. Describe Infrared as "a report-scheduling product (RBM Report Scheduler)".

**Stays generic:** header framing, status-stamp component, CTA band.

**Explicit exclusions:**
- Do not present any lab branch as installable improvements; every PR link carries "experimental — intentionally unmerged." This includes the DiffUI extract PR #141 and bb PR #3 (explicitly never-merge).
- Do not round or "clean up" the numbers beyond what's written here (e.g. don't turn 2801/2817 into "~2.8 s" in the table — prose may summarize, tables stay exact).

## Acceptance notes for the HTML port

- Vanilla HTML/CSS/JS; results tables are `<table>`; status stamps are CSS (transform + border), not images.
- Each lab section is an `<article>` with its stable anchor; stat callouts elsewhere on the site must link to these anchors (e.g. `/labs#diffui`), so anchor names are part of the site contract — don't rename casually.
- The three "honest stop" beats (DiffUI empty-grid caveat, bb harness-vs-browser correction, bb PR #3 stop) get the same stamped side-note styling — they are a repeated brand element, not footnotes.
- External PR links get `rel="noopener"` and a visible "GitHub ↗" affordance.
- No screenshots of PRs (they rot); text + links only.
- Launch-gate check: every number on this page diffed against this PRD's tables before ship.
