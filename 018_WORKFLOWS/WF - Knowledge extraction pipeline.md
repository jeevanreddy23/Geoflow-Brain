---
type: workflow
tags: [workflow, knowledge]
status: evergreen
---
# WF - Knowledge extraction pipeline

The last stage of every project. Target: ≤30 minutes per archived job.

1. **Harvest** — final report, logs, photos, client Q&A, review comments.
2. **Lessons** — anything that surprised us → dated note in `020_LEARNINGS`, linked to project.
3. **Concepts** — new/changed ground knowledge → update or create notes in
   `002_SOILS` / `003_ROCK` / `004_FIELD_TESTS` (use [[T - Atomic concept]]).
4. **Wording** — sentences the reviewer approved → `008_REPORT_LIBRARY`.
5. **Skills** — any step done manually twice → skill note in `012_AI_SKILLS` ([[T - Skill]]).
6. **Visuals** — reusable figures/models → `016_VISUAL_LIBRARY` with a pointer from the project note.
7. **Case study** — if the job taught a transferable story → `007_CASE_STUDIES` ([[T - Case study]]).
8. Tick the "Extraction done?" block in the project note.

For document-heavy sources (standards, guidelines): text extraction → section detection →
atomic notes with clause pointers → cross-links → (later) embeddings. PDFs are inputs, never
the store.

## Links
[[EKOS - Vision]] · [[CS-001 Russell Lea - PDF logs to 3D ground model]]
