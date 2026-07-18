---
type: reference
tags: [sts-geoflow, vision]
status: evergreen
---
# EKOS — Engineering Knowledge Operating System (Vision)

Reference vision for this vault (captured 2026-07-18). Summary of the source document:

**Concept.** Obsidian is the long-term engineering knowledge base; STS GeoFlow is the execution
platform. AI (Claude/GPT + MCP memory + vector search) is the reasoning layer between them.

**Stack.** Australian Standards (AS 1726, AS 1289, AS 2159, AS 3798, AS 2870, NCC…) → atomic
engineering knowledge graph (this vault) → AI layer → STS GeoFlow app pipeline
(Proposal → Scope → Field logging → Rock logging → QA → Report → PDF → Client → **Archive →
Knowledge extraction → back into this vault**).

**Principles**
1. Never store just PDFs — extract atomic concepts (definition, decision tree, examples,
   mistakes, report wording, clause pointers).
2. Every note links to related notes — the graph is the asset.
3. Workflows become **skills** with defined inputs/outputs (see `012_AI_SKILLS`).
4. Two separate brains: engineering knowledge (this vault) vs software documentation
   (Context7: Supabase, FastAPI, React, Cloudflare, AI SDKs). Never mixed.
5. Every completed project improves the system — extraction is a pipeline stage, not a hobby.

**Agent architecture (long-term).** Executive agent over specialised agents (Proposal,
Standards, Field, QA, Report, Calculations, GIS, Knowledge) — all consulting this vault.

**Implementation order.** 1 structure ✅ → 2 standards → 3 skills → 4 graph → 5 GeoFlow
integration → 6 Context7 (software docs only).

## Links
[[Home]] · [[WF - Knowledge extraction pipeline]] · [[012_AI_SKILLS/_index|Skills]]
