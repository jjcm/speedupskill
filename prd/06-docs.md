# PRD — Docs (reference)

## Purpose / user

The reference page for people already using Make Faster: exact CLI behavior, what gets written where, agent compatibility detail, how the skill decides things, and the FAQ. Where `/install` is a funnel, `/docs` is a lookup table — organized for ctrl-F, not for reading top to bottom.

Also serves the pre-adoption auditor ("what exactly does this write to my repo?") and the contributor ("how do techniques get into the catalog?").

## URL path

`/docs`

Single page with anchored sections for v1 (`/docs#cli`, `/docs#files`, `/docs#agents`, `/docs#skill`, `/docs#contributing`, `/docs#faq`). Split into multiple pages only when a section outgrows the page — not before.

## Sections and copy beats

### 1. Header

- H1 beat: **"Reference."**
- Subhead: one line, links to `/install` ("setting up for the first time? Start there").

### 2. CLI (`#cli`)

- `npx makefaster` — what it does, step by step; explicit statement: **no network calls, no telemetry, no postinstall scripts; skill files ship inside the npm package.**
- Flags table: `-g/--global`, plus flags as they actually ship (`--agent`, `--dry-run`, `remove`). Docs list only shipped flags — no "coming soon" rows.
- Updating: `npx makefaster@latest` re-copies; version note ("the skill folder contains the package version in its frontmatter metadata").
- Uninstalling: delete `*/skills/makefaster/` (list exact paths), or `makefaster remove` when it ships.

### 3. What gets written where (`#files`)

The audit table — exact paths and their consumers:

| Path | Read by |
|---|---|
| `.agents/skills/makefaster/` | Cursor, Codex, most Agent Skills-standard agents |
| `.claude/skills/makefaster/` | Claude Code (Cursor reads it too) |
| `~/.agents/skills/makefaster/` etc. (with `-g`) | user-level equivalents |

- Contents listing: `SKILL.md` (catalog + invocation rules), `references/LAB_PROTOCOL.md` (the lab loop prompt).
- Beat: "Commit it or gitignore it — both are fine. Committed means teammates and CI agents get it for free."

### 4. Agent compatibility (`#agents`)

The full matrix, expanding the `/install` strip. Columns: agent · where it reads the skill · explicit invoke syntax · session pickup behavior · caveats.

- Cursor: `.agents/skills/`, `.cursor/skills/`, plus `.claude/` and `.codex/` dirs for compatibility; `/makefaster`; discovered at startup; also listed in Customize → Skills.
- Claude Code: `.claude/skills/` (startup dir and parents; nested dirs load on file touch); `/makefaster`; `/reload-skills` mid-session.
- Codex CLI: `.agents/skills/`, `.codex/skills/`; `$makefaster`; version caveat with the exact enable flag for older builds.
- Other standard agents: one row — "reads `.agents/skills/` per agentskills.io" — plus link to the paste-prompt fallback.
- **Policy beat printed above the table:** "Every row here is verified by actually running it. Unverified = not listed." (Matches product plan step 3.)

### 5. How the skill behaves (`#skill`)

Plain-language contract of what the agent will do — condensed from the skill's hard rules, so users know what to expect and what to demand:

- Interprets `makefaster <url>` vs bare `makefaster` (url = baseline reference; work happens in the current repo).
- Always baselines before changing code; medians, cold + warm + slow-network where relevant.
- One hypothesis per iteration; keeps or reverts on numbers; a wash is a reject.
- Writes a lab log; works on an experimental branch marked DO NOT MERGE; ends with a keep/ditch pass.
- What it will *not* do: merge to main, ship unmeasured changes, "optimize" without a fixture.
- Link: full technique catalog → `/techniques`; full protocol text → GitHub.

### 6. Contributing evidence (`#contributing`)

- Beat: "The catalog only grows from measured labs. Ran one? Open an issue on GitHub with your lab log — before/after, conditions, verdicts. Numbers without methodology can't be accepted, and that's the point."
- Link to repo issues. No promise of a community marketplace.

### 7. FAQ (`#faq`)

Seed list (each answer ≤ 3 sentences):

- Is this a Lighthouse replacement? ("No — no scores, no scanner. It changes code and measures the change.")
- Does my code or URL get sent anywhere? ("No. No servers, no telemetry. The npm package is an offline file copy.")
- Which agents work? (→ `#agents`)
- Can I use it without an agent? (→ paste-prompt, and `/techniques` is human-readable.)
- Why won't it merge its own PR? (→ keep/ditch philosophy, link `/how-it-works`.)
- Who's behind the numbers? (→ `/labs`.)
- Is `npx skills add jjcm/speedupskill` the same thing? ("Yes — same skill via the ecosystem installer, if you already use it. `npx makefaster` is ours and stays boring.")

## Primary CTA

None beyond nav — reference pages shouldn't sell. Persistent nav chip (`npx makefaster`) is available on every page anyway.

## What to pull from the labs vs what stays generic

**From labs:** nothing directly. This page cites `/labs` and `/techniques` rather than repeating numbers, so it never drifts when labs update.

**Stays generic:** everything. The compatibility matrix comes from the verification pass (product plan §6.3), not from vendor docs alone.

## Acceptance notes for the HTML port

- Vanilla HTML/CSS/JS; same sticky-CSS table-of-contents pattern as `/techniques`.
- All tables are `<table>`; all sections have stable anchor ids (listed above — they're part of the site contract since `/install` and error messages link to them).
- The files-written table and CLI section must be regenerated against the shipped CLI before launch (same launch-gate comment convention as `/install`).
- FAQ uses `<details>`/`<summary>` — no JS accordion.
- Searchable = one page, semantic headings, no content behind JS.
