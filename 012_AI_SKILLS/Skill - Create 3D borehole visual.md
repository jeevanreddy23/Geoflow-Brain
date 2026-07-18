---
type: skill
tags: [ai, skills, visuals]
status: growing
---
# Skill - Create 3D borehole visual

## Purpose
Produce a self-contained interactive 3D ground model (single HTML) from extracted log data —
for client communication, reviews and marketing.

## Inputs
Structured hole data (from [[Skill - Extract borehole data from PDF logs]]); optional plan
coordinates and RLs; audience (client / internal / public).

## Steps
1. Build cutaway soil columns per hole — strata in logged colours, wet tint below WT.
2. Add SPT bars scaled by N, coloured by density class; refusal bars capped + labelled
   blows/penetration; rings at test depths.
3. Add water table discs + labels; optional interpolated water surface between holes (labelled
   *indicative*).
4. Add correlation dashed lines only for defensible shared horizons (base of fill, top of rock,
   EOH) — labelled indicative.
5. Panel: N-vs-depth chart (one series per hole), tabbed log tables, legend, toggles, notes
   block stating every assumption.
6. Verify headlessly: screenshot light + dark, cross-check all values against source logs.
7. Anonymise before external sharing (client, address, project number stripped).

## Outputs
`*.html` (offline-capable) · optional MP4 orbit loop + stills for LinkedIn/reports.

## QA / acceptance
[[Borehole log QA checklist]] passes on the underlying data; every plotted value matches the
log; assumptions visible in the deliverable itself.

## Warnings & limits
Communication tool — **not for design**. Say so on the visual.

## Links
[[CS-001 Russell Lea - PDF logs to 3D ground model]] · `016_VISUAL_LIBRARY/`
