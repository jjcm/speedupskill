# PRD — Techniques (the catalog)

## Purpose / user

Two users:

1. **The engineer who won't run an agent** but wants the knowledge. The catalog is genuinely useful read by a human; this page is the shareable, linkable rendering of it. It's also the page most likely to earn organic links ("here's a catalog of perf techniques with attributed numbers and documented failures").
2. **The prospective user auditing quality.** Before letting a lab loose on their repo, they read what it knows. Density and honesty here *is* the sales pitch.

This page is a **rendering of `SKILL.md`**, not a fork of it. The repo file stays the source of truth; the page adds navigation, hierarchy, and the brand frame.

## URL path

`/techniques`

Optional anchors per technique (`/techniques#embed-boot-payloads`, `/techniques#warm-304-storm`, …). Single page, not a page-per-technique — the catalog is ~7 techniques and reads best as one document with a sticky table of contents.

## Sections and copy beats

### 1. Header

- H1 beat: **"Techniques with receipts."**
- Subhead: "Everything below moved a real number in a real lab — or measurably failed, and says so. Copy the shape of the fix, not the file names."
- Provenance line with links: "Source: `SKILL.md` on GitHub · distilled from the DiffUI, Infrared, and bb labs."

### 2. Impact-tiered technique sections (mirror SKILL.md structure)

Render the catalog's existing hierarchy — do not reorder or editorialize:

- **Largest impact: boot payload and critical JS** (techniques 1–3: embed what this route needs; cut the critical JS graph; stop the warm 304 storm)
- **Large: images, LCP, cache** (techniques 4–5: rung matches the CSS slot; immutable/success-only `/files/` cache)
- **Input path: Electron / editors** (technique 6: O(n) parse, no per-keystroke full-text rescan)
- **Placeholders: UX with a measured price** (technique 7: ThumbHash done right — framed exactly as SKILL.md frames it: a feature with a cost, not a speedup)

Per-technique layout: technique name · one-line hypothesis shape · "What worked" bullets · attributed-numbers table · **"Do not"** callout styled as a stamped warning label (this styling is a brand moment — the chartreuse stamp on tan paper).

### 3. "What not to do" table

Render SKILL.md's temptation → what-actually-happened table in full. Header beat: **"Measured losses. We paid for these so you don't."** This is the most differentiated content on the site; give it visual weight equal to the wins.

### 4. Keep/ditch guidance

Short section rendering the "usually take / usually ditch / take only with pinning tests" triage from SKILL.md.

### 5. Footer CTA band

Beat: "Your app's bottleneck isn't in this list? That's what the lab is for." + `npx makefaster` chip.

## Primary CTA

`npx makefaster` chip (band at bottom + nav). This page converts by depth, not by button placement — don't interrupt the catalog with mid-scroll CTAs.

## What to pull from the labs vs what stays generic

**From labs (this page is ~90% lab material):**
- The entire technique catalog including every attributed number, table, and "do not" — from `SKILL.md`, kept verbatim in substance.
- Keep SKILL.md's honesty markers intact: "Lab warm wins for images can be a lie (some headless Chromes never disk-cache image requests)", "rejected without implementing — win below the noise floor". Do not smooth these into marketing tone; they are the tone.

**Stays generic:**
- Header/subhead framing, section intros (one sentence each), CTA band.

## Sync policy (content ops, not HTML)

- `SKILL.md` in the GitHub repo is canonical. When labs update it, this page is regenerated/re-edited from it. Acceptable v1 process: manual port with a checked-in note of the source commit hash. Do **not** build a live fetch/render pipeline for v1.
- **Pending at PRD time:** speedupskill PR #1 (unmerged) adds the Infrared keepers (SSR first dashboard payload, `getZonedYmd` Intl cache, lazy dnd-kit, cross-tab cache warming), the bb results, and the 2× thumbnail ladder (128/256/512/1024, list covers pinned at 256 on both dpr) to the catalog. This page renders **merged** SKILL.md only — build it after that PR lands, and update the DiffUI ladder technique (currently 128/256/512) from the merged text rather than hand-porting these notes.

## Acceptance notes for the HTML port

- Vanilla HTML/CSS/JS. Tables are real `<table>` elements; the sticky table of contents is CSS (`position: sticky`) with no scroll-spy JS in v1.
- Every technique gets a stable `id` anchor; home-page teaser cards and docs deep-link to them. Anchor names are content-derived (`#embed-boot-payloads`), not numbered, so reordering the catalog doesn't break links.
- Code/header snippets (`Cache-Control`, `srcset` examples) in `<pre><code>` — no syntax-highlighting library; a single accent color for code blocks is enough.
- The "Do not" warning-label styling must remain readable when printed / in reader mode (semantic `<aside>` or `<strong>`, not color alone).
- Page will be long (~3000 words). That's fine — it's a reference. Budget: still < 250 KB transfer, no images required except the stamp/texture assets shared site-wide.
- Footer includes the source-commit note: "Rendered from SKILL.md @ <short-hash>".
