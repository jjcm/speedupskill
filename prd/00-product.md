# PRD — Make Faster: product plan

**Product:** Make Faster · makefaster.dev
**Source repo:** github.com/jjcm/speedupskill (skill + prompt; this repo)
**Status:** planning — this document is the packaging decision + scope for the marketing/docs site (PRDs `01`–`06`).

---

## 1. Product thesis

Make Faster turns a proven working method — the measured speed lab — into a skill any coding agent can run in any repo.

The asset is not code. It is:

1. **A method** (README paste-prompt): measure a user-felt metric → one hypothesis per iteration → keep/revert on numbers → keep/ditch pass before anything reaches main.
2. **A technique catalog** (SKILL.md): what actually moved needles in real labs — DiffUI signed-in load **2642 → 395 ms** cold rtt40, bb 1 MB paste parse **2059 → 10.05 ms**, Infrared Slow 3G product load **11.2 → 8.8 s** — *including the measured losses* ("do not preload thumbnails", "fetchpriority=high was a wash", "the Electron migration got ditched").

Every competitor in "make your site fast" is either a scanner that emits generic advice (Lighthouse and its SaaS wrappers) or a consultant. Make Faster is neither: it's the distilled judgment of finished labs, packaged so the user's own agent does the work in the user's own repo, with numbers as the referee. The honesty (documented rejections, unmerged experimental branches) is the moat — nobody selling a dashboard can afford to publish their failures.

**Positioning sentence:** *A skill for coding agents that runs a real speed lab in your repo — measure, test one hypothesis at a time, keep only what the numbers keep.*

## 2. Target UX

```
$ npx makefaster            # in the user's project (or with -g for user-global)
  ✓ Installed the makefaster skill for: Cursor, Claude Code, Codex
  → Next: tell your agent
      makefaster https://yoursite.com     (or just: makefaster)
```

Then, in any supported agent:

```
> makefaster https://mysite.example
```

The agent matches the skill by its description, loads SKILL.md, and runs the loop: baseline the named site/route (or the current repo's dev server if no argument), research one hypothesis from the catalog, implement, re-measure, log, repeat; finish with a keep/ditch pass on an experimental branch marked DO NOT MERGE.

`makefaster ${mysite}` is **not a shell command** — it's a phrase spoken to the agent. The CLI's only jobs are installing the skill files and printing that next step. This must be crisp in all docs copy, because it's the one novel bit of UX users can get wrong.

## 3. How discovery actually works today (investigated, not guessed)

| Agent | Project-level skill dirs | User-level (global) dirs | Explicit invoke | Notes |
|---|---|---|---|---|
| **Cursor** | `.agents/skills/`, `.cursor/skills/` — **plus, for compatibility, `.claude/skills/` and `.codex/skills/`** | `~/.agents/skills/`, `~/.cursor/skills/` (+ `~/.claude/skills/`, `~/.codex/skills/`) | `/makefaster` in Agent chat | Auto-discovers at startup; agent self-selects on the frontmatter `description`. Docs: cursor.com/docs/context/skills |
| **Claude Code** | `.claude/skills/` (startup dir + parents to repo root; nested dirs load on file touch) | `~/.claude/skills/` | `/makefaster`; `/skills` lists, `/reload-skills` refreshes | Also installable via plugin marketplaces (`/plugin install …`) — not needed for v1. Docs: code.claude.com/docs/en/skills |
| **Codex CLI** | `.agents/skills/` (also `.codex/skills/`) | `~/.agents/skills/`, `~/.codex/skills/` | `$makefaster` mention | Progressive disclosure: metadata up front, full SKILL.md on selection. Some builds gate skills behind an enable flag — docs page must note the version caveat. |
| **Everything else** (Copilot, Gemini CLI, Windsurf, OpenCode, ~70 more) | Most read `.agents/skills/` per the Agent Skills open standard (agentskills.io) | varies | varies | Fallback that always works: the README paste-prompt. Keep it forever. |

Shared foundation: all of these implement the **Agent Skills standard** — a folder whose name matches the frontmatter `name`, containing `SKILL.md` with YAML frontmatter (`name`, `description`, optional `scripts/`, `references/`, `assets/`). The ecosystem also has a generic installer, `npx skills add owner/repo` (vercel-labs/skills, backed by skills.sh), which detects installed agents and symlinks/copies skills into each one's directory.

**Key simplification this enables:** writing the skill folder to **`.agents/skills/` + `.claude/skills/`** covers Cursor (natively), Codex (natively), Claude Code (via `.claude/`), and most standard-compliant agents — two copies, zero configuration.

## 4. Packaging recommendation

**Ship an npm package `makefaster` (name verified unclaimed on the registry, as is `make-faster`) that is a thin, dependency-free installer with the skill files embedded in the package.** Boring and reliable, in order of importance:

### 4.1 What `npx makefaster` does

1. Locates the target: current repo root (default) or home dir (`--global` / `-g`).
2. Copies the embedded skill folder to:
   - `.agents/skills/makefaster/` (Cursor, Codex, standard-compliant agents)
   - `.claude/skills/makefaster/` (Claude Code; Cursor also reads it)
   - Global mode: `~/.agents/skills/makefaster/`, `~/.claude/skills/makefaster/`, `~/.cursor/skills/makefaster/`.
3. **Copies, never symlinks.** Symlinks break on Windows, in some sandboxes, and when repos move. Duplication of a ~15 KB markdown file is not a problem; drift isn't either, because both copies come from the same package version and are overwritten together on update.
4. Idempotent: re-running overwrites with the packaged version (that *is* the update mechanism: `npx makefaster@latest`). Never touches anything outside `*/skills/makefaster/`.
5. Prints exactly one next step: `Tell your agent: makefaster https://yoursite.com (or just "makefaster" for this repo)`. Plus a per-detected-agent hint line (`/makefaster` in Cursor & Claude Code, `$makefaster` in Codex).
6. Optional niceties, all v1.x not v1.0: `--agent cursor,claude,codex` filtering, `--dry-run`, `makefaster remove`.

No network calls, no telemetry, no postinstall scripts, no config file. Node ≥18, zero runtime dependencies. The whole CLI should be one file a reviewer can read in five minutes — that's part of the trust story.

### 4.2 What the skill itself contains

Restructure this repo so it is simultaneously the npm package source and a standard skills repo:

```
speedupskill/
├── skills/
│   └── makefaster/
│       ├── SKILL.md            # frontmatter name: makefaster + catalog (current SKILL.md content)
│       └── references/
│           └── LAB_PROTOCOL.md # the README paste-prompt as an on-demand reference
├── bin/makefaster.js           # the installer CLI
├── package.json                # name: makefaster, bin: makefaster, files: [skills, bin]
├── README.md                   # unchanged catalog framing + one-line CLI pointer
└── prd/                        # these documents
```

- Frontmatter changes: `name: makefaster` (folder must match name; `/makefaster` becomes the invoke token), and the `description` gains the explicit trigger phrase so implicit matching works: *"Use when the user says `makefaster <url>` or `makefaster`, or asks to speed up a web/Electron app's load or input…"*.
- SKILL.md gains a short **Invocation** section: how to interpret the argument (URL → measure that site's repo/dev server; bare → current repo), and "run the lab protocol in `references/LAB_PROTOCOL.md`".
- The technique catalog content itself is **not rewritten** (explicitly out of scope).

### 4.3 Why this shape and not the alternatives

- **vs. relying on `npx skills add jjcm/speedupskill`:** works today and we keep the repo layout compatible with it (that's why `skills/makefaster/`), and docs mention it as the power-user/CI path. But the brand front door must be `npx makefaster` — one word, ours, no third-party CLI UX in the middle, no prompt-flow changes we don't control.
- **vs. Claude plugin marketplace / Codex `$skill-installer` / Cursor "Remote Rule (GitHub)":** three different per-vendor flows, each worth a docs footnote, none acceptable as the primary instruction ("open Cursor sidebar → Customize → Rules → Add Rule → Remote Rule…" is not a landing-page CTA). Note that npm is not a distribution channel any of these vendors natively understand — which is fine, because our CLI just writes standard files to disk. Cheap optional add-on later: an Agent Plugins manifest (`plugin.json` per agent-plugins.org) at the repo root makes this same Git repo installable via the Cursor Marketplace and team marketplaces without changing anything else; do it post-launch if at all.
- **vs. a fat CLI that runs measurements itself:** explicitly rejected. The moment the CLI measures, we own a headless-browser dependency tree, a results format, and a support matrix — and we've rebuilt Lighthouse. The agent runs the lab; the harness belongs to the repo being measured.
- **vs. MCP server:** wrong tool — there's no external system to connect to. Skills are the native shape for method + knowledge.

### 4.4 Gaps to be honest about (surface these in docs, PRD 06)

- **Mid-session pickup:** Claude Code needs `/reload-skills` (or restart) if installed mid-session; Cursor discovers at startup; Codex per-run. Docs say: "install, then start (or restart) your agent session."
- **Version floors:** Cursor's skills system is documented as of Cursor 2.4 — treat that as the supported baseline in `/docs#agents`. Some Codex builds require enabling skills; docs carry the one-liner.
- **Bare `makefaster` vs `makefaster <url>`:** the URL form implies the agent is *in the repo that serves that site* — the skill can't fix a site whose code it can't see. Docs must state this plainly: run it in the repo; the URL just tells the lab which deployed experience is the baseline reference.
- **Non-standard agents:** the README paste-prompt remains the universal fallback and is linked from docs; it is a feature, not an embarrassment.

## 5. Site scope

Marketing/docs site at makefaster.dev, built by Frontend Eng at `~/code/demoBuild/speedlab` (no GitHub repo; specs delivered as these PRDs). Landing visual design already exists on the DiffUI canvas — stamped paper, chartreuse + tan, interlocking MEASURE / RESEARCH / TEST / SHIP cards — and is **not** redesigned here. Vanilla HTML/CSS/JS, no frameworks or preprocessors.

Pages (one PRD each, see `SITE_MAP.md` for nav order):

| PRD | Page | Path |
|---|---|---|
| `01-home.md` | Home / landing | `/` |
| `02-how-it-works.md` | The autoresearch loop | `/how-it-works` |
| `03-install.md` | Get started (install + first run) | `/install` |
| `04-techniques.md` | Technique catalog (SKILL.md rendered) | `/techniques` |
| `05-labs.md` | Labs: DiffUI, bb, Infrared | `/labs` |
| `06-docs.md` | Docs / reference (CLI, agents, FAQ) | `/docs` |

## 6. Sequencing (dependency order, no calendar estimates)

1. **Catalog update lands** — speedupskill PR #1 (adds Infrared keepers, bb results, and the 2× thumbnail ladder to SKILL.md) merges first; it is the content source for `/techniques` and part of what the npm package embeds. This is the only lab-adjacent PR that *should* merge — it's catalog, not product code.
2. **Repo restructure + npm publish** — `skills/makefaster/` layout, frontmatter rename, `bin/makefaster.js`, publish `makefaster` to npm (claim the name early even if v0). Nothing on the site can show a real install until this exists.
3. **Site build** from PRDs 01–06 (Frontend Eng; home page design already locked).
4. **Verification pass** — actually run `npx makefaster` + `makefaster <url>` in fresh Cursor, Claude Code, and Codex sessions; the compatibility table in `/docs` reports only verified behavior.
5. **Future labs** → new evidence flows into SKILL.md → npm patch release → `/techniques` re-render and `/labs` additions. All three founding labs (DiffUI, Infrared, bb) have completed their keep/ditch passes; their numbers are locked in PRDs 01/05.

## 7. Non-goals

- **Not a hosted Lighthouse SaaS.** No account, no dashboard, no URL-scanning service, no scores. The product runs in the user's repo via the user's agent; their code and numbers never touch our servers.
- **Not merging the lab product PRs.** DiffUI PRs #139/#141, bb PRs #1/#2/#3, and Infrared PR #1 are evidence, permanently experimental (bb #3 is explicitly marked never-merge). The site links to them as lab logs and labels them "intentionally unmerged." The one exception is speedupskill PR #1 (catalog additions), which should merge — it's knowledge, not product code.
- **Not a measurement harness or CI product.** No `makefaster measure` command, no GitHub Action, no perf-budget enforcement — v1 or otherwise, until the skill has earned distribution.
- **Not a rewrite of the catalog.** SKILL.md content changes only when a lab produces new evidence.
- **Not a marketplace/plugin play.** No Claude plugin, no skills.sh dependency as the primary path; standard-compliant files on disk are the distribution.
- **Not telemetry.** The CLI phones home to no one. If we want adoption numbers, npm download counts are enough.
