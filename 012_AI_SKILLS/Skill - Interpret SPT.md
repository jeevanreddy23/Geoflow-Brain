---
type: skill
tags: [ai, skills, field-test]
status: evergreen
---
# Skill - Interpret SPT

## Purpose
Turn raw SPT records into defensible interpretation: N, density/consistency, flags, and
copy-ready report wording.

## Inputs
- Blow counts per 150 mm increment (or blows/penetration for partials)
- Test depth; groundwater depth; material description at N-interval depth

## Steps
1. Validate the record: three increments = full drive; else treat as refusal/partial.
2. Compute N = increments 2 + 3. Never include the seating drive.
3. Locate the N-interval (test depth + 0.3 to +0.45 m) and bind to the stratum at that depth.
4. Classify: granular → density table ([[Sand]]); cohesive → indicative consistency ([[Clay]]);
   rock-like refusal → strength signal ([[Rock weathering grades]]).
5. Flag: gravel inflation, below-WT loose sands, refusal, N jumps between adjacent tests.
6. Draft report wording + confidence.

## Outputs
- N (or R with blows/penetration) · class term · flags · wording · AS pointers · confidence

## QA / acceptance
- [[Borehole log QA checklist]] items for SPT pass
- Class terms cross-checked against adjacent tests and the described material

## Warnings & limits
Raw-N interpretation only — energy/overburden corrections are a separate, labelled step.
Never output a density term for a partial drive.

## Links
[[SPT]] · [[DT - Granular density from SPT]] · [[Skill - Review borehole log]]
