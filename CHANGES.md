# CHANGES

Single-file story: `index.html` (CSS and JS inline). Relative paths only. Files in `img/` are not renamed. Cache-bust id **20261129a** is appended to every local `img/` URL; bump it on each upload.

## Things still to check (TODO comments in `index.html`)

- Approximate counts: roughly 3,100 / roughly 900 / near 690 / around 300 (and estimated Figure 2 split counts).
- Byline name; CSDI / quote / context-source URLs and dates.
- Man-made / natural-hillside wording vs GEO.
- Decade date field; 7 June 2008 / about 2,400 source.
- The three “What this means” actions.

---

## Prompt 1 — Dark cinematic opening

Dark tokens (`--bg #0d1317`, ivory `--ink`, clay / teal / gold). One `.page` wrapper. 220svh sticky hero: title fade, contour SVG, rain canvas. Ivory prose and pull-quote. Nav hidden until the opening ends. `overflow-x: clip` on `body` only.

## Prompt 2 — Pinned Five Decades + Figure 1

Five Decades is one pinned 100svh scene (maps `d0–d4.webp`, progress-linked). Tableau maps use invert + hue-rotate + lighten (no dark re-exports). Figure 1 (`all.webp`) is the showcase after the scrolly.

## Prompt 3 — SVG Figure 2, Lai Ping scale, takeaway cards

`img/fig2.png` is no longer referenced (file kept). Vanilla SVG two-panel chart; FILL blanks were empty so natural = `round(total × share)`, marked **approx.** Scroll-linked bar growth (bidirectional); hover/focus/tap tooltips; “Natural slides peak here”; So-what callout with no new numbers. Lai Ping 100,000 m³ cube (edge ~46 m) placed **after Figure 2**. Three editorial cards + “What this means” actions.

Estimated splits (sum to the exact decade totals):

| Decade | Total | Natural (approx.) | Man-made (approx.) | Share |
|---|---:|---:|---:|---:|
| 1980s | 1,471 | 147 | 1,324 | 10% |
| 1990s | 3,604 | 469 | 3,135 | 13% |
| 2000s | 2,665 | 693 | 1,972 | 26% |
| 2010s | 1,843 | 405 | 1,438 | 22% |
| 2020s | 1,217 | 304 | 913 | 25% |

## Prompt 4 — Final pass (this revision)

- 8px vertical rhythm; one H3 style; captions/labels share `--fs-label` and `--ink-mute`.
- Unused old-scrolly CSS (`.stage`, `.rail`, `.step`, `.sb`, `.axis`, `.panel`, `.lead-h`) was already gone; leftover unused rules removed. `.readout` is kept (live decade counter).
- Mobile: 44px decade-dot hit areas; nav strip scrolls, no wrap; Figure 2 stacks; cards one column; sticky scene uses `svh`/`dvh`.
- One passive scroll listener, one rAF loop (reads then writes). Rain pauses off-screen and when the tab is hidden. `will-change` only while the decades scene is on screen. `prefers-reduced-motion: reduce` shows final states, no rain, no interpolated counters, no bar growth.
- Skip link, landmarks, one H1, teal focus rings, legends with text. Cache-bust `?v=20261129a` on local images.

---

## Approved text edits (prose)

Numbers and dates were not changed. Grammar and structure only, from earlier prompts:

- H1 remains **Forty Years of Hong Kong Landslides**.
- Hook: dropped dangling “respectively”.
- Quote citation: Development Bureau blog, “40 years of landslip prevention”.
- “using the percentages to analysis…” → “to analyse how often each type failed.”
- “Both count reduced.” → “Both counts fell.”; “then reduced” → “then fell”.
- 1990s Lai Ping sentence punctuated; 2000s “reduced to 2,665” → “fell to 2,665”; 2020s “up to now” → “so far”.
- Figure 2 title restored: “Both kinds of slide fell after the 1990s, but man-made slides fell faster”.
- Card 03 keeps: “At 100,000 cubic metres, is the largest landslide among more than ten thousand.”
- Figure 2 callout (no new numbers): “Man-made slides fell much faster than natural ones after the 1990s, so natural hillsides take a bigger share of a shrinking total.”

---

## Could not verify

- HTML5-Nu (`vnu`) is not installed; HTML was checked with Python’s parser (well-formed) only.
- Exact Tableau cell counts for the Figure 2 split (FILL blanks were empty).
- Tableau dark re-export: gold Lai Ping dots still shift under the invert+hue-rotate fallback.
- GitHub Pages live URL was not polled after push.
