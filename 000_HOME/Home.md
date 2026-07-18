---
type: index
tags: [home]
---
# GeoBrain — Home

The engineering second brain behind **STS GeoFlow**. Standards knowledge, field judgement and
project history stored as small, linked notes that both engineers and AI agents can retrieve
precisely.

## Map of content

- Standards → [[001_STANDARDS/_index|Standards]] · start with [[AS 1726 - overview and note map]]
- Soils → [[002_SOILS/_index|Soils]] · [[Sand]] · [[Clay]] · [[Fill]] · [[Estuarine Sand]]
- Rock → [[003_ROCK/_index|Rock]] · [[Rock weathering grades]]
- Field tests → [[004_FIELD_TESTS/_index|Field tests]] · [[SPT]]
- Skills → [[012_AI_SKILLS/_index|AI skills]] · [[Skill - Interpret SPT]] · [[Skill - Create 3D borehole visual]]
- Checklists → [[Borehole log QA checklist]]
- Decision trees → [[DT - Granular density from SPT]]
- Case studies → [[CS-001 Russell Lea - PDF logs to 3D ground model]]
- Workflows → [[WF - Knowledge extraction pipeline]]
- Vision → [[EKOS - Vision]]

## Conventions

1. **Atomic notes.** One concept per note. If a note answers two questions, split it.
2. **Link on write.** Every note links to at least 3 related notes — links are the graph.
3. **Frontmatter.** `type` (concept/skill/case-study/checklist/template/index), `tags`,
   `standards`, `status` (seed → growing → evergreen).
4. **Standards are pointers.** Summarise in your own words; cite the clause, never paste it.
5. **Report wording sections.** Concept notes carry a "Report wording" block — sentences you can
   lift straight into deliverables.
6. **Templates first.** New note = start from a `009_TEMPLATES` template (Templater plugin).

## Recommended plugins

Dataview · Templater · Excalidraw · Omnisearch. Mermaid is built in — decision trees render
natively.

## This week

- [ ] Import AS 1726 clause map into `001_STANDARDS/AS1726/`
- [ ] Add one soil note from the current job
- [ ] Run [[WF - Knowledge extraction pipeline]] on the latest archived project
