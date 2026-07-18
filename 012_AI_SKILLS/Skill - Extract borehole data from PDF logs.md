---
type: skill
tags: [ai, skills, logging]
status: growing
---
# Skill - Extract borehole data from PDF logs

## Purpose
Convert PDF borehole logs (text or graphical) into structured data: strata, SPTs, water levels,
termination — the front end of every visual, section or report automation.

## Inputs
PDF log(s); knowledge of the log form (e.g. STS Form I1).

## Steps
1. Extract the text layer (layout-preserving) — captures descriptions, SPT blows, headers.
2. Rasterise each sheet and **read it visually** — boundary lines, WT symbols and column marks
   often exist only as graphics.
3. Calibrate the depth scale from ruler ticks; scale off boundaries and WT (record ±0.1 m).
4. Cross-check text vs graphic for every value; resolve sheet-break restatements explicitly.
5. Emit structured JSON: per hole → layers[], spt[], wt, eoh, metadata.
6. Run [[Borehole log QA checklist]] against the extraction before use.

## Outputs
Structured per-hole dataset + list of assumptions (scaled depths, inferred boundaries).

## QA / acceptance
Every number traceable to sheet + location; assumptions logged, not silent.

## Warnings & limits
Scanned (image-only) logs need OCR first; graphical scaling carries ±0.1 m — say so downstream.

## Links
[[Skill - Create 3D borehole visual]] · [[CS-001 Russell Lea - PDF logs to 3D ground model]]
