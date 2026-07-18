---
type: decision-tree
tags: [decision-tree, field-test]
standards: ["AS 1726"]
status: evergreen
---
# DT - Granular density from SPT

Answers: what density term goes on the log/report for a granular soil given an SPT result?

```mermaid
flowchart TD
  A[SPT result] --> B{Full 450 mm drive?}
  B -->|no| R["Record blows/penetration.
Report as REFUSAL (R)"]
  R --> R2{Material rock-like?}
  R2 -->|yes| R3[Interpret as weathered rock strength signal - see Rock notes]
  R2 -->|no| R4[Very dense - state basis]
  B -->|yes| C[N = last two increments]
  C --> D{Gravel in spoon / on shoe?}
  D -->|yes| E[Flag N as possibly inflated - use judgement, note on log]
  D -->|no| G{N value}
  E --> G
  G -->|0-4| H[Very loose]
  G -->|4-10| I[Loose]
  G -->|10-30| J[Medium dense]
  G -->|30-50| K[Dense]
  G -->|>50| L[Very dense]
  H & I --> M{Below water table?}
  M -->|yes| N[Check settlement / liquefaction screening triggers]
```

Correlation is the commonly adopted Terzaghi & Peck banding — state it as inferred, not
measured. Corrections: see [[SPT]].

## Links
[[SPT]] · [[Sand]] · [[Skill - Interpret SPT]]
