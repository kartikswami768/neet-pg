# Canonical notes — Editing & Integration Rules

Curated, exam-oriented notes across 10 subject folders: `Biochemistry`, `Dermatology`, `Endocrinology`, `Eye`, `GIT`, `Oncology`, `Orthopaedics`, `Radiology Notes`, `Respiratory Sytem`, and `Surgery`.

## Integration Rules

- **Preserve existing outlines & section boundaries:** Insert new facts into the matching existing subsections rather than appending unintegrated blocks or spilling content across unrelated disease sections.
- **Deduplicate before adding:** Check the target note and sibling chapters to avoid repeating facts. Merge and refine instead of pasting overlapping passages.
- **Protect Markdown tables:** Always keep intact header and separator rows (`|---|---|`) when editing or expanding comparison tables.
- **Match local folder conventions:** Filename and frontmatter schemas vary by subject (e.g., `NN_Topic.md` with `chapter`/`batch` in `Biochemistry`, `NN Title.md` in `Dermatology`/`GIT`/`Oncology`, `NN - Topic.md` in `Respiratory Sytem`). Follow sibling notes in the same folder. Do not bulk-reformat untouched files or rename existing folders (including `Respiratory Sytem`).

## Formatting & Visuals

- **Scannable structure:** Prefer concise bullets, sub-points, and comparison tables over walls of prose.
- **Optional depth:** Use collapsed Obsidian callouts (`> [!question]- ...`) for contextual Q&A explanations and Mermaid diagrams for pathways where helpful.
- **Images & embeds:** Never add AI-generated medical images. Embed verified published images (e.g., Wikimedia Commons with a source/license register like `Orthopaedics/images/README.md`) and keep existing local embeds and `Attachments/*.excalidraw.md` intact.

## Clinical & Exam Accuracy

- Preserve high-yield exam distinctions (drug of choice, gold standard, classic triads, PYQ traps).
- Correct clear factual or safety errors when integrating source notes, and never invent unsupported clinical claims.
