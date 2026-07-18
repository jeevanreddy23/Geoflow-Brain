# Geoflow-Brain — STS GeoFlow Engineering Knowledge OS

The second brain for geotechnical engineering at STS GeoFlow: an Obsidian vault that turns
standards, field experience and completed projects into **atomic, linked, AI-retrievable
engineering knowledge**.

## How to use

1. Open this folder as a vault in Obsidian (`Open folder as vault`).
2. Start at [[Home]] (000_HOME).
3. Capture knowledge as **atomic notes** using the templates in `009_TEMPLATES` — one concept
   per note, heavily linked, never a raw PDF dump.
4. Every completed project ends with a knowledge-extraction pass: lessons → `020_LEARNINGS`,
   reusable examples → concept notes, workflow improvements → `018_WORKFLOWS` / `012_AI_SKILLS`.

## Structure

| Folder | Contents |
|---|---|
| 000_HOME | Dashboard and conventions |
| 001_STANDARDS | Clause-pointer notes per standard (AS 1726, AS 1289, AS 2159, AS 3798, AS 2870, NCC…) |
| 002_SOILS | Atomic soil concepts (Sand, Clay, Fill, Alluvium…) |
| 003_ROCK | Weathering, strength, defects, RQD/TCR |
| 004_FIELD_TESTS | SPT, DCP, CPT, density, CBR… |
| 005_FOUNDATIONS | Footings, piles, CFA, anchors |
| 006_REPORTS | Report types and their required content |
| 007_CASE_STUDIES | Completed work distilled into reusable stories |
| 008_REPORT_LIBRARY | Exemplar report extracts and wording |
| 009_TEMPLATES | Note templates (concept, clause, skill, project, checklist…) |
| 010_CHECKLISTS | QA checklists used on live jobs |
| 011_DECISION_TREES | Mermaid decision trees for repeatable judgements |
| 012_AI_SKILLS | Reusable AI workflows with defined inputs/outputs |
| 013_STS_GEOFLOW | Product vision, architecture, EKOS roadmap |
| 014_PROJECTS | Per-project notes (see confidentiality warning below) |
| 015_PROMPTS | Proven prompts |
| 016_VISUAL_LIBRARY | 3D models, diagrams, figures |
| 017_PHOTOS | Field and core photos worth keeping |
| 018_WORKFLOWS | End-to-end operating procedures |
| 019_COMPANY | Internal conventions, boilerplate, branding |
| 020_LEARNINGS | Dated lessons learned |

## Two rules that keep this vault valuable

**Copyright.** Never commit purchased standards (AS/NCC PDFs) or paste their text verbatim.
Write your own atomic summaries with clause *pointers* (e.g. "see AS 1726—2017 for the
consistency table"). Licensed PDFs stay outside git — the `.gitignore` blocks them.

**Confidentiality.** `014_PROJECTS` and `007_CASE_STUDIES` reference real clients and addresses.
Keep this repository **private**, or strip identifiers before making anything public.

## Roadmap (implementation order)

1. ✅ Vault structure, templates, first atomic notes and skills (this commit)
2. Convert owned standards into linked clause-pointer notes (AS 1726 first)
3. Grow the skills library from live jobs — one new/improved skill per project
4. Wire STS GeoFlow so every archived project runs the knowledge-extraction workflow
5. Add embeddings/vector search once note count justifies it (don't build this first)
