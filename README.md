# speedupskill

A practical skill for coding agents: **how to actually speed up a web or Electron app**, distilled from measured speed-lab runs — not generic advice.

Use it when load time, LCP, or input jank is the job. The skill (`SKILL.md`) is the technique catalog. The block below is a self-contained prompt you can drop into any agent working in *your* repo.

Sources (experimental, not merged as-is):

- DiffUI signed-in load ([PR #139](https://github.com/jjcm/diffui/pull/139), `SPEED_LAB.md` on `cursor/speed-lab-autoresearch-b738`) — projects **2642 → 367 ms** rtt40 cold; every first-class route ~5.6–7.2×; warm JS requests **107 → 0**.
- bb composer paste + load ([PR #1](https://github.com/jjcm/bb/pull/1)) — 1 MB minified-JS paste: Markdown parse **2059 → 10.05 ms** (Sol-filtered); ~20 ms of per-keystroke JS removed. Load: `/` route-ready **2494 → 1721 ms** (−31 %, Linux Chromium on the VM — not the Electron shell).
- Infrared dashboards ([PR #1](https://github.com/kaenamiller/infrared/pull/1), `KEEP_DITCH.md` on `cursor/speed-lab-infrared-7590`) — SSR’d first dashboard payload: LCP −29 % on Performance (**3948 → 2817 ms**) with comparable drops on seven other routes; `Intl.DateTimeFormat` cached per time zone: TBT **338 → 82 ms**.

---

## Paste this to an agent working in your repo

Copy everything inside the fence. Do not merge the experimental branch until the keep/ditch pass.

````markdown
You are running a **speed lab** in this repo. Goal: make a real, user-felt path faster (first load, LCP, or input), one measured change at a time. Do not ship a pile of unmeasured “optimizations.”

### Hard rules

1. **Measure first.** Pick one user-felt metric and a fixture that looks like production (signed-in, real asset weight, large paste, etc.). Record a baseline (median of several runs) on cold and, if relevant, warm / slow-network. Write the number down before you touch code.
2. **One hypothesis per iteration.** State the hypothesis in one sentence (“X is on the critical path; removing/deferring it should drop metric M”). Implement only that. Re-measure the same way. Keep or revert on the numbers — a wash is a reject unless you have a first-principles reason and you label it as such.
3. **Keep a lab log.** Iteration number, one-line change, before → after, verdict (kept / rejected / skipped), main tradeoff. Rejected work stays in the log as evidence.
4. **Do not merge experimental.** Work on a clearly named experimental branch / PR marked DO NOT MERGE. The lab is for finding what is worth taking to main, not for landing it.
5. **Correctness gates every iteration.** Smoke the path you touched. A faster broken page is a reject.

### What to look for (these moved the needle in prior labs)

**Boot / load (web app)**
- The first paint is waiting on unused workspace or list data. Resolve the *active* workspace on the server (cookie → membership → default) and **embed only the payloads that route needs** in the shell HTML (session, first list page, detail for deep links). Path-key drift must fall back to a live fetch, not a wrong payload.
- Dashboard LCP is waiting on a client fetch after hydration. SSR the first dashboard's payload on an **exact query match**, fall back to the normal fetch otherwise. Watch the FCP tradeoff — a huge embedded payload can cost hundreds of ms of FCP; decide per route.
- A hot formatter or parser is constructed per call (`Intl.DateTimeFormat` etc.). Cache one per key (time zone) — a ~20-line change can cut TBT by most of its value.
- The critical JS graph includes views this route never uses. Split by route; preload *this* route’s lazy subtree from the server so deep links are not a serial second wave. Trim chrome that is not on the first paint.
- Warm loads revalidate every module (`no-cache` / 304 storm). Content-hash the URLs (import map or equivalent) and serve them immutable. Deploy must flip hashes atomically with HTML.
- Images: serve a rung that matches the CSS slot (`srcset`/`sizes` pinned to layout, not a jump to the full board). Cache write-once `/files/` **success-only** (2xx/3xx at `WriteHeader` time — never cache 404/502). Canonical rasters can be immutable; parameter-dependent derivatives need a bounded max-age.
- Placeholders (ThumbHash etc.): paint **average color immediately**; drip full decodes on a budgeted rAF loop (chunk + yield, do not burst-decode on the main thread). Encode at **write** time, not on the list GET. Do not put the decoder under a gitignored `vendor/` path.

**Input / paste (editors, Electron)**
- Large paste: parse must be **O(n)** in document size / delimiter count. Quadratic “rescan all prior ranges per candidate” will freeze on a 1 MB minified blob.
- Do not rescan the full text per keystroke (decorations, typeahead, markdown). Map existing work through the edit; window the scan around the caret; defer full rebuilds on large docs.
- Do not `JSON.stringify` the draft or re-render the thread/timeline on every input. Serialize in the already-debounced persist; subscribe only the components that need the draft.

**Do not do these (measured losses or unrelated)**
- Preload a grid of thumbnails on a constrained pipe — they steal connections from JS/CSS.
- `fetchpriority=high` without a measured LCP win.
- Cache error responses; `immutable` on retunable derivatives.
- Encode placeholder hashes on the cold list path; burst-decode them in one frame.
- Lazy-load the chart that *is* the LCP — deferring the LCP element defers the metric.
- Add a new data cache without measuring the cold path; warm an *existing* cache (same invalidation keys) instead.
- SVG `feDisplacementMap` / ink-bleed visual work — that is a different job, not a speed lab.
- High-entanglement JS splits whose census says the win is below the noise floor.

### After the lab: keep/ditch pass (required before anything goes to main)

For every **kept** iteration, score it honestly:

- **Speed** — attributed ms / bytes, which network, which route.
- **Complexity** — new lifecycle, mirrored Go/JS logic, silent failure modes.
- **Maintainability** — will this rot (path keys, `sizes` vs CSS, gitignored vendor files)? What test pins it?

Take low-risk high-value changes. Take high-complexity ones only with the tests that make the failure mode loud. Leave lab harnesses, TLS toys, and rejected variants on the experimental branch.

Write `SPEED_LAB.md` (or append to the existing lab log) with the inventory table and the keep/ditch recommendation. Do not open a “ready to merge” PR for the experimental branch.
````
