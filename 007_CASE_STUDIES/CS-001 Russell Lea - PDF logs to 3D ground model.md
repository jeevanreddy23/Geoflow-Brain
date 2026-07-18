---
type: case-study
tags: [case-study, visuals, logging]
status: evergreen
---
# CS-001 Russell Lea — PDF logs to 3D ground model

## Context
Two-hole residential investigation ([[P-33580 Russell Lea]]). Client questions: fill depth,
rock depth, groundwater. Deliverable experiment: could the flat PDF logs become an interactive
3D ground model good enough for client communication and LinkedIn?

## What we did
1. Extracted both logs per [[Skill - Extract borehole data from PDF logs]] — text layer +
   rasterised sheets; boundaries and WT scaled off graphics (±0.1 m, stated).
2. Built the 3D visual per [[Skill - Create 3D borehole visual]] — cutaway columns, SPT bars,
   water tables + interpolated water surface, correlation lines, tabbed log panel.
3. QA: every value cross-checked against the source PDF; headless render checks light + dark.
4. Anonymised export for LinkedIn (client/address/project number stripped) + 12 s orbit MP4.

## Findings worth remembering
- The two holes correlate cleanly at base-of-fill (2.25 m) and base-of-estuarine (3.0 m) —
  correlation lines were defensible; rock top steps 7.5 → 6.75 m.
- BH2's loose zone (N=7 at 1.5 m and 3.0 m) sits below its shallow WT (▽1.0 m) — the exact
  kind of feature clients miss in tables and see instantly in 3D.
- Sheet-break restatements (BH1 at 6.0 m) can masquerade as unit changes — resolve explicitly.
- SPT-to-stratum binding must use the N-interval depth (+0.3 m), or thin layers grab the wrong test.

## What we'd reuse
The whole pipeline (skills above), the QA checklist, the anonymisation pass for public sharing.

## What we'd change
Get plan coordinates + RLs up front (hole spacing was schematic); capture crew consent for
photos on the day.

## Links
[[Fill]] · [[Estuarine Sand]] · [[Sand]] · [[SPT]] · [[Borehole log QA checklist]] ·
`016_VISUAL_LIBRARY/russell_lea_BH1_BH2_3D.html`
