# Design review — Apex Power Solution

Screenshots: `review/desktop-full.png` (1440 px wide, full page) and `review/mobile-full.png` (390 px wide, full page).
Captured from the built site with headless Chromium, 14 Dec 2026.

## Critique as a picky creative director

**What holds up**
- The schedule rows, plate numbers and hairlines read like a drawing set, not a template. The structure itself argues that these people plan.
- Real photographs, with their own watermarks, carry more trust than any hero copy.
- Headline, location and next step are all inside the first screen. On mobile, the heading, the two actions and the opening image are all above the fold.

**What failed, in order of damage**
1. **The header logo was unreadable.** The supplied logo is a square lockup; at 40 px tall the wordmark vanished and the gold mark looked like a smudge. It read as an unfinished placeholder.
2. **The gallery did not line up.** Column spans of 7/5 and 5/7 gave every row a different image height, so captions stepped up and down. Two rows also left a two-column hole at the right edge.
3. **The hero photo was repeated as the first gallery image.** Same switchboard twice, two screens apart — the fastest way to look like a page with one photo.
4. **The hero had a dead zone.** At 1440 px the image stopped at 480 × 360 while the text column ran on, leaving an empty grey rectangle under the caption.
5. **The load check read as an empty form.** Three result figures stacked vertically on mobile with a lone gold dash for the answer, and the voltage select was cramped against its label.

## What changed

1. Header and footer now use the gold mark at 36–44 px plus a typeset **APEX / POWER SOLUTION** lockup. Legible at 360 px, no white plate.
2. Gallery is a clean 12-column rhythm: one 2:1 lead, two 6/6 rows, one 21:9 closer. Every image shares a 4:3 frame, so every caption sits on the same baseline.
3. Hero now shows the Siemens load-centre bank; the switchboard leads the gallery. Open Graph image regenerated from the same frame.
4. Hero image is 29 rem tall at desktop and crops with `object-cover`; the caption pins to the bottom of the text column instead of floating.
5. Load check results are a compact three-column readout at every width, the system select is full-width on mobile, and the summary joins the WhatsApp or email message even when the visitor types details first.
6. Extra: the mobile sticky call/quote bar now appears only after 520 px of scroll, so it no longer covers the opening image.
7. **Site films added.** Four of their own clips now sit between the photo record and the process: warehouse rough-in, service mast and meter base, accessible apartment before/after, office exit and ceiling. H.264, silent, 360 × 640, `preload="none"`, own poster frame. On mobile they form a swipe rail, from 640 px a 2 × 2 grid, from 1024 px a four-up row. Three supplied clips were left out: they are built on animated lightning and scan overlays, and would undercut the drawing-set language.

## Measured (headless Chromium, local build)

| Check | Result |
| --- | --- |
| LCP (observed, lab, production build) | ~0.44 s desktop / ~0.38 s mobile (before films: 0.34 / 0.15) |
| CLS | 0 |
| Horizontal overflow at 390 px | none |
| Console errors | none |
| Estimator | 3 × EV + 1 × range at 600 V → 36.8 kW, 39 A, 400 A service |
| Films | all four play in Chromium at 390 px and 1440 px; no failed requests; 4.2 MB on disk, none fetched before play |
| Enquiry | builds `wa.me` message with site, name, phone, load check and details; email fallback via `mailto:` |
| Build | `astro build` passes, 1 static page |

Not measured: field INP/CWV, real device performance, and Lighthouse/axe scores. Those need a deployed URL and real traffic.
