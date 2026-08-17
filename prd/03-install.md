# PRD — Get started (install + first run)

## Purpose / user

The conversion page. A visitor who has decided to try it needs to get from zero to a running lab with no dead ends. This page owns the two-step UX (`npx makefaster`, then tell your agent `makefaster ${mysite}`) and the per-agent specifics that would clutter the home page.

Also the page every stat-chip and CTA band on the site ultimately funnels to; it must work as a standalone target for shared links ("just go to makefaster.dev/install").

User state assumptions: has Node ≥18 and at least one of Cursor / Claude Code / Codex. Everyone else gets routed to the paste-prompt fallback, visibly, without shame.

## URL path

`/install`

(`/docs` covers reference material; this page is the happy path only. Keep them separate: a get-started page that grows reference tables stops converting.)

## Sections and copy beats

### 1. Header

- H1 beat: **"Two steps. The second one is a sentence."**
- Subhead: "Install the skill, then tell your agent what to make faster. No account, no config, nothing leaves your machine."

### 2. Step 1 — install

Large terminal block:

```
cd your-project
npx makefaster
```

- Under it, rendered sample output (styled, static — matches real CLI output verbatim once the CLI ships):

  ```
  ✓ Installed the makefaster skill for: Cursor, Claude Code, Codex
  → Next: tell your agent
      makefaster https://yoursite.com   (or just: makefaster)
  ```

- Copy beat: "This drops one folder — a `SKILL.md` and its references — into the skill directories your agents already read (`.agents/skills/`, `.claude/skills/`). Commit it or gitignore it; both work. Re-run `npx makefaster@latest` any time to update."
- Muted variant line: "Want it in every project? `npx makefaster -g` installs to your user-level skill directories instead."

### 3. Step 2 — run

- Beat: "**`makefaster` isn't a shell command after this point — it's what you say to the agent.**" (This is the one confusion to kill; give it visual weight, e.g. stamped side-note styling.)
- Agent prompt block:

  ```
  makefaster https://yoursite.com
  ```

  with alternates listed: bare `makefaster` (labs the current repo); explicit invoke `/makefaster` (Cursor, Claude Code) or `$makefaster` (Codex).
- Plain-language expectation setting, 3 bullets:
  - "Run it **in the repo that serves the site** — the lab changes code, so the agent needs the code. The URL tells it which deployed experience is the baseline."
  - "It will baseline first and show you the number before changing anything."
  - "Work lands on an experimental branch marked DO NOT MERGE, with a lab log. You decide what ships, guided by its keep/ditch table."

### 4. Per-agent notes (compact 3-column strip, not a wall)

- **Cursor** — "Skills auto-load at startup from `.agents/skills/`. Installed mid-session? Start a new Agent chat. Invoke explicitly with `/makefaster`."
- **Claude Code** — "Reads `.claude/skills/`. Mid-session, run `/reload-skills`; `/skills` lists what's loaded."
- **Codex** — "Reads `.agents/skills/`. Mention with `$makefaster`. On older builds, enable skills first (link to the exact flag in `/docs`)."
- Below the strip: "Different agent? If it supports the Agent Skills standard it probably reads `.agents/skills/` already — and if not, use the paste-prompt below."

### 5. The universal fallback

- Beat: "No skill support, or an agent we've never heard of? The whole method fits in one prompt." Collapsible `<details>` block containing the README paste-prompt verbatim, plus a copy button and a GitHub link to its canonical location.

### 6. Troubleshooting mini-list (max 4 items)

- Agent doesn't react to `makefaster` → restart the session / reload skills; check the skill folder exists.
- "It's optimizing without measuring" → tell it: "baseline first, per the makefaster skill" (the skill's hard rules say this; some models need the nudge).
- Windows: works — installer copies files, no symlinks.
- Everything else → `/docs#faq`.

## Primary CTA

The page *is* the CTA; the terminal block in Step 1 with its copy button is the primary action. No competing buttons.

## What to pull from the labs vs what stays generic

**From labs:**
- One reassurance stat under Step 2: "The same loop took a production app's signed-in load from 2642 → 395 ms — see the lab →" (links `/labs#diffui`). Exactly one; this page is procedural, not persuasive.

**Stays generic:** everything else. No Infrared mention.

## Acceptance notes for the HTML port

- Vanilla HTML/CSS/JS. Terminal blocks: `<pre><code>` + copy button (clipboard API, visible "copied" state, degrade to selectable text).
- Sample CLI output must be updated to match the real CLI byte-for-byte before launch — a screenshot-vs-reality mismatch on an install page destroys trust. Add an HTML comment marking it as a launch-gate check.
- Per-agent strip collapses to stacked cards on mobile.
- The paste-prompt in section 5 must be sourced from the repo README at build time or manually synced with a source-commit note (same policy as `/techniques`).
- Anchors: `#install`, `#run`, `#agents`, `#fallback`, `#troubleshooting`.
- Page must render fully without JS (copy buttons enhance; nothing hides content behind JS).
