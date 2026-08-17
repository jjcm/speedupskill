# Make Faster — site map

Site: **makefaster.dev** · built at `~/code/demoBuild/speedlab` (local, no GitHub repo) · vanilla HTML/CSS/JS · visual system from the locked DiffUI canvas design (stamped paper, chartreuse + tan, MEASURE / RESEARCH / TEST / SHIP cards).

## Nav order (left → right)

| # | Nav label | Path | PRD | Where it lives |
|---|---|---|---|---|
| — | **MAKE FASTER** (wordmark → home) | `/` | `prd/01-home.md` | in-app |
| 1 | How it works | `/how-it-works` | `prd/02-how-it-works.md` | in-app |
| 2 | Techniques | `/techniques` | `prd/04-techniques.md` | in-app (rendered from `SKILL.md`; GitHub is canonical) |
| 3 | Labs | `/labs` | `prd/05-labs.md` | in-app (links out to lab PRs on GitHub) |
| 4 | Docs | `/docs` | `prd/06-docs.md` | in-app |
| 5 | GitHub ↗ (icon) | github.com/jjcm/speedupskill | — | GitHub |
| — | `npx makefaster` copy chip (right-aligned, persistent) | → `/install` on click-through; copies on click | `prd/03-install.md` | in-app |

Nav rationale: the order mirrors the visitor's trust journey — understand the method (How it works), audit the knowledge (Techniques), verify the evidence (Labs), then look things up (Docs). Install is deliberately *not* a nav item; it's the persistent chip plus every CTA band's destination, so it's reachable from everywhere without spending a nav slot.

## Pages not in nav

| Page | Path | PRD | Reached from |
|---|---|---|---|
| Get started | `/install` | `prd/03-install.md` | nav chip, every CTA band, shared links |

## External surfaces (not pages, but part of the product's public shape)

| Surface | URL | Role |
|---|---|---|
| Source repo | github.com/jjcm/speedupskill | Canonical `SKILL.md` + paste-prompt + CLI source; issues = contribution channel. PR #1 (catalog additions: Infrared + bb + 2× thumbs) must merge before `/techniques` is built |
| npm package | npmjs.com/package/makefaster | Distribution; README there = condensed `/install` with links back to the site |
| DiffUI full lab | github.com/jjcm/diffui/pull/139 | Evidence, linked from `/labs#diffui`; labeled "experimental — intentionally unmerged" |
| DiffUI extracted keepers | github.com/jjcm/diffui/pull/141 (`cursor/speed-lab-filtered-keepers-a66a` @ `0d74c85`) | Evidence, linked from `/labs#diffui`; same label |
| bb paste lab | github.com/jjcm/bb/pull/1 | Evidence, linked from `/labs#bb`; same label |
| bb wrapper track | github.com/jjcm/bb/pull/2 | Evidence of a ditched track (keep Electron, keep the harness); same label |
| bb HUD loop | github.com/jjcm/bb/pull/3 | Evidence of an honest stop (3 misses, −47 ms ceiling); explicitly never-merge |
| Infrared lab | kaenamiller/infrared PR #1 | Evidence, linked from `/labs#infrared` if the repo is public at launch; otherwise writeup without link |

## Cross-page contracts

- Anchor names are load-bearing (linked across pages): `/labs#diffui`, `/labs#bb`, `/labs#infrared`, `/how-it-works#measure|research|test|ship`, `/techniques#<technique-slug>`, `/install#fallback`, `/docs#agents|#faq`.
- Every stat callout site-wide links to its lab anchor, not just `/labs`.
- Content synced from the repo (`/techniques` ← `SKILL.md`, `/install#fallback` ← README paste-prompt) carries a source-commit note; GitHub stays canonical.
- 404 page: wordmark + "This page isn't on the critical path." + links home and to `/docs`. No PRD needed.
