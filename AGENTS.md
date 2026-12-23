# AGENTS.md

Obsidian vault for NEET-PG / INI-CET exam preparation, git-synced across desktop, mobile, and iPad. Includes a one-way GitHub Actions sync from Obsidian task notes to Notion (`scripts/notion_task_sync.py` + `.github/workflows/sync-obsidian-tasks.yml`).

## Workspace Map

- `00_Strategy/` — Study OS: cycles, tasks, curriculum tracking, source registry, test reviews, templates, Bases views, and `DASHBOARD.md`. See `00_Strategy/AGENTS.md`.
- `Canonical notes/` — Curated exam-oriented study notes across 10 subject folders. See `Canonical notes/AGENTS.md`.
- `01_Study Material/` — Source/OCR notes (`00_Notes/`), `01_inbox/`, `02_index/`, `03_pyq/`, `Concepts/`, `First aid/`, `Flashcards/`, `Attachments/`, and gitignored `PDFs/`. See `01_Study Material/AGENTS.md`.
- `scripts/` & `.github/workflows/` — One-way Notion task sync (`scripts/notion_task_sync.py`), triggered on push to `main` for `00_Strategy/Tasks/**/*.md`. Contract documented in `00_Strategy/AGENTS.md`.
- `Amyra/` — Separate unrelated side-project notes. Keep out of scope for NEET-PG tasks and searches unless explicitly requested.
- `TaskNotes/`, `Excalidraw/`, `.obsidian/`, `.handwriting/`, `.trash/` — Plugin/app-managed directories; do not edit unless explicitly asked.

## Global Rules

- **Medical accuracy & source fidelity:** Never fabricate medical facts, dosages, classifications, or citations. Mark unreadable source or OCR text `[UNCLEAR OCR]` rather than guessing.
- **No AI-generated medical images:** Never generate or commit AI medical, anatomical, or radiological PNGs (24 inaccurate generated images were previously removed from `Canonical notes/Orthopaedics/images/`). Use verified published sources with attribution or Mermaid diagrams.
- **Human gate on `note_status: final`:** Never set `note_status: final` autonomously. `final` means personally reviewed and accepted by the user; use `draft` or `needs-review`.
- **Obsidian & encoding safety:** Write UTF-8 (no BOM). Preserve `[[wikilinks]]`, `![[embeds]]`, YAML frontmatter, `<!--SR:...-->` Spaced Repetition comments, `#review` / `#flashcards` tags, and Excalidraw attachments. Do not rename folders or files casually (note existing folder spelling `Canonical notes/Respiratory Sytem` — do not rename without updating links).
- **Git & secrets hygiene:** Respect `.gitignore` (do not commit `01_Study Material/PDFs/`, `.trash/`, or device-specific `.obsidian/*.json`; leave intentionally tracked plugin bundles/settings alone unless asked). Never commit secrets such as `NOTION_TOKEN`.

## Verification

- Run `git status --short` and `git diff` after edits to confirm valid YAML frontmatter, intact Markdown table headers, and no unintended file changes.
- For task or sync changes, dry-run the sync script in PowerShell:
  ```powershell
  $env:DRY_RUN="true"; python scripts/notion_task_sync.py
  ```
  Requires `pyyaml` and `requests` (CI installs both on Python 3.12).
