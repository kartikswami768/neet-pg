# 01_Study Material — Source Notes & Flashcards Rules

Contains raw/cleaned source notes (`00_Notes/`), `01_inbox/`, `02_index/`, `03_pyq/`, `Concepts/`, `First aid/`, `Flashcards/`, `Attachments/`, and gitignored `PDFs/`.

## OCR & Source Note Cleaning (`00_Notes/`, `First aid/`)

Follow `00_Strategy/Prompt to Make Notes.md`:

- Strip PDF/OCR noise: watermarks, account emails, platform branding, URLs, download links, repeated headers/footers, page numbers, timestamps, and promotional/copyright boilerplate.
- Preserve all substantive content and the source's original hierarchy (headings, lists, tables, definitions, formulas) without summarizing, omitting, reorganizing, or adding external facts.
- Repair OCR typos only when unambiguous from surrounding context; mark genuinely unreadable text as `[UNCLEAR OCR]` rather than guessing.

## Flashcards & Spaced Repetition (`Flashcards/`)

Vault Spaced Repetition settings (`.obsidian/plugins/obsidian-spaced-repetition/data.json`):

- Card tag: `#flashcards` | Note-review tag: `#review`
- Single-line separators: `::` / `:::` | Multiline separators: `?` / `??`
- Highlight clozes: `==...==`

Subfolder conventions:

- `Marrow Pearls/` — Zero-padded numeric IDs (`PM####`, digits only — never letter `O`), valid YAML frontmatter, `#review/...` tags, `?` multiline separators, and `images/PM####_*.svg` embeds.
- `My Pearls/` — `MY####` IDs. Strictly source-bound: mark unstated indications explicitly rather than inferring them.
- `Pharmacology/` — Identify cards via Markdown headings rather than arbitrary HTML comments so the Spaced Repetition parser detects cards cleanly.
- Never delete or corrupt `<!--SR:...-->` scheduling comments or alter `#review` / `#flashcards` tags unless explicitly asked.

## PDFs (`PDFs/`)

- `01_Study Material/PDFs/` is gitignored. Do not commit PDFs or modify `.gitignore` exclusions unless requested.
