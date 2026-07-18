---
type: concept
tags: [field-test]
standards: ["AS 1289.6.3.1", "AS 1726"]
status: evergreen
---
# SPT — Standard Penetration Test

## What it is
63.5 kg hammer, 760 mm drop, driving a split-spoon sampler 450 mm in three 150 mm increments.
**N = sum of the last two increments** — the first 150 mm is the seating drive.
Method: AS 1289.6.3.1.

## Recording conventions
- Full drive: `6, 7, 11 → N = 18`
- Refusal / partial: record blows over penetration, e.g. `23 / 150 mm` or `16 / 40 mm` —
  report as refusal (R), **never invent an N**
- HB = hammer bouncing; note rod length, water balance in hole

## Interpretation
Granular density: see table in [[Sand]] / [[DT - Granular density from SPT]].
Cohesive consistency: indicative only — see [[Clay]].
Assign the interpretation to the material at the **N-interval depth (test depth + 0.3–0.45 m)**,
not the test start depth — the seating drive often sits in the layer above.

## Corrections (know they exist before quoting N in design)
Energy ratio (N60), overburden (N1)60 for liquefaction work, rod length, borehole diameter.
Raw field N is what goes on the log; corrections belong to analysis, clearly labelled.

## Where it misleads
- Fine sands below the water table can under-read (piping/loosening at hole base).
- Gravel can over-read spectacularly — one stone can double the count.
- Refusal in weathered rock is a *strength signal*, not a density.

## Report wording
> "SPTs returned N-values of 7 to 41 in the natural sands, with practical refusal (16 blows for
> 40 mm) within extremely low strength weathered bedrock at 7.5 m."

## Links
[[Sand]] · [[Clay]] · [[DT - Granular density from SPT]] · [[Skill - Interpret SPT]] ·
[[Rock weathering grades]]
