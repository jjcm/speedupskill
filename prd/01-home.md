# PRD — Home (landing)

## Purpose / user

Convert two kinds of visitors in under 30 seconds:

1. **The skeptical senior engineer** who has seen a hundred "make your site fast" tools and assumes this is another Lighthouse wrapper. They need to see *measured numbers from real labs* and the method (one hypothesis per iteration, keep/revert on numbers) above the fold or one scroll below it.
2. **The agent-native builder** who already lives in Cursor / Claude Code / Codex and just wants the install command. They need `npx makefaster` copyable within one viewport.

The home page is the only page most visitors will see. It must carry the thesis (this is a *method encoded as a skill*, not a service), the proof (lab numbers), and the action (install command) without requiring any other page.

## URL path

`/` (in-app, local demo site `~/code/demoBuild/speedlab`).

## Design constraints (already decided — do not redesign)

The visual design exists on the DiffUI canvas (`94b208e9-8262-4ace-b3d9-23e62b5b6cf7`). This PRD specs content and behavior only. Locked-in visual language:

- Stamped-paper texture, chartreuse + tan palette.
- Wordmark **MAKE FASTER** / makefaster.dev (never "speedlab" or "speedupskill" in user-facing copy — those are repo/internal names).
- Hero features four interlocking cards: **MEASURE / RESEARCH / TEST / SHIP**.

## Sections and copy beats

### 1. Nav

- Wordmark **MAKE FASTER** left.
- Links: **How it works · Techniques · Labs · Docs** (see `SITE_MAP.md` for order rationale).
- Right-aligned: GitHub icon link (repo), and a button-styled `npx makefaster` copy chip (click copies, shows "copied" state). The chip *is* the primary CTA; do not add a second "Sign up" style button — there is nothing to sign up for.

### 2. Hero

- H1 beat: **"Make your app faster. With receipts."** (or equivalent — the required idea: speed + proof/measurement. Avoid "blazingly fast", avoid "AI-powered" as the lead.)
- Subhead beat: "A skill for coding agents that runs a real speed lab in your repo: measure a user-felt metric, test one hypothesis at a time, keep only what the numbers keep. Distilled from labs that took a real app's signed-in load from 2.6 s to under 0.4 s."
- The four interlocking MEASURE / RESEARCH / TEST / SHIP cards (from the canvas design). Each card gets a one-line caption:
  - **MEASURE** — "Baseline a metric a user can feel. Cold, warm, slow network. Median of runs, written down first."
  - **RESEARCH** — "One hypothesis, stated in one sentence, grounded in what moved the needle before."
  - **TEST** — "Implement only that. Re-measure the same way. A wash is a reject."
  - **SHIP** — "Keep/ditch pass scores speed vs complexity vs maintainability before anything touches main."
- Terminal-style install block directly under or beside the cards:

  ```
  npx makefaster
  ```

  with the follow-up line rendered as a muted second step: `then tell your agent: makefaster https://yoursite.com`

### 3. Proof strip (numbers bar)

A horizontal band of 3 stat callouts, one per lab, each with a source label linking to its `/labs` anchor:

- **2642 → 395 ms** — signed-in app load, cold, 40 ms RTT (DiffUI lab → `/labs#diffui`)
- **2059 → 10 ms** — 1 MB Markdown paste parse (bb Electron lab → `/labs#bb`; exact figure is 10.05 ms — round only here, `/labs` shows the exact number)
- **11.2 s → 8.8 s** — product load on Slow 3G (Infrared lab → `/labs#infrared`)

Copy beat under the strip: "Every number above is a median from a measured lab, on an experimental branch, with the methodology public. Nothing here is a synthetic benchmark."

### 4. "What it actually is" (3-up explainer)

Three short columns preempting the three most likely misreadings:

- **A skill, not a SaaS.** "One `SKILL.md` your agent reads. No account, no dashboard, no uploads. Your code never leaves your machine."
- **A method, not a checklist.** "The loop rejects its own ideas: preloading thumbnails made the DiffUI grid *slower*, so the technique catalog says don't. Measured losses are documented next to measured wins."
- **Evidence, not vibes.** "The technique catalog only contains things that moved a real number in a real app — and the numbers are cited inline."

### 5. How it works (teaser)

Condensed 4-step vertical strip (reusing the card iconography), ending with link → `/how-it-works`. Keep it to one line per step; the full page carries the detail.

### 6. Techniques (teaser)

Two or three technique cards pulled from the catalog, each with its headline number, e.g. "Embed what this route needs — 1173 → 471 ms" and "Stop the warm 304 storm — 107 → 0 requests". Link → `/techniques`.

### 7. Footer

- Wordmark, `makefaster.dev`.
- Columns: Product (How it works, Techniques, Labs, Docs) · Source (GitHub repo, npm package, the three lab PRs) · Fine print.
- Fine print beat: "Lab branches are experimental and intentionally unmerged. Read the keep/ditch notes before copying anything."

## Primary CTA

The `npx makefaster` copy chip (nav + hero + repeated above footer). Secondary CTA: "See the labs" → `/labs`.

## What to pull from the labs vs what stays generic

**From labs (verbatim numbers, keep citations):**
- DiffUI: **2642 → 395 ms** projects cold rtt40 (full lab); 107 → 0 warm JS requests (techniques teaser).
- bb: **2059 → 10.05 ms** 1 MB paste parse. Do **not** use bb's load numbers (2494 → 1721) anywhere — that improvement did not reproduce in a real browser; the paste win is the user-visible story.
- Infrared: **11.2 s → 8.8 s** Slow 3G product load (proof strip). Tab-level LCP numbers stay on `/labs#infrared`.
- The "preloading thumbnails made it slower" anecdote (section 4) — it is the single most credibility-building fact we have.

**Stays generic (no lab dependency):**
- Hero copy, the four card captions, the "skill not SaaS" column, footer.

## Acceptance notes for the HTML port

- Vanilla HTML/CSS/JS, no framework, no preprocessor (house rule). The page should embarrass slow marketing sites: no webfont blocking first paint (system stack or one self-hosted subset with `font-display: swap`), no JS required for first render, images sized to slot with `srcset` capped at the slot (dogfood technique #4).
- Target: LCP < 1 s on rtt40 cold; total transfer < 200 KB. **This page is a product demo of its own advice; treat its own lab numbers as a launch gate.**
- Copy chip: clipboard copy with visible confirmation; must degrade to selectable text without JS.
- All stat callouts link to the specific lab section on `/labs`, not just the page top.
- Stat figures are hard-coded in HTML (no client-side fetch for numbers).
- Nav collapses to a simple stacked list on narrow viewports; no hamburger JS required if a `<details>` pattern suffices.
