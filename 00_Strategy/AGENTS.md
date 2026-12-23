# 00_Strategy — Study OS Rules

This folder implements the vault's 5-layer Study OS (see `STUDY OS — README.md`):

1. `Cycles/` — Preparation for a specific subject test.
2. `Tasks/` — Individual daily/actionable tasks (synced one-way to Notion).
3. `Curriculum/` — Syllabus-wide coverage, independent of the current test.
4. `Sources/` — Canonical registry of where to study each topic from.
5. `Reviews/` — Post-test reviews that feed weak areas into the revision queue.

Also contains `Templates/`, `Views/` (`.base` files), and `DASHBOARD.md`.

## Derived Views

- `DASHBOARD.md` (DataviewJS) and `Views/*.base` (Obsidian Bases) are query shells, not databases. Edit the underlying notes rather than hard-coding summary data into dashboards.
- Use `YYYY-MM-DD` for date properties (`DASHBOARD.md` computes today in `Asia/Kolkata`).

## Required YAML Schemas

- **Study Cycles (`Cycles/`):**
  - `type: study-cycle`, `subject`, `cycle_start`, `test_date`, `status`
  - Set `status: active` for the live cycle; `DASHBOARD.md` selects `status === "active"` sorted by `test_date` ascending.
- **Curriculum Units (`Curriculum/`):**
  - `type: curriculum`, `subject`, `section`, `topic`, `coverage`, `revision_count`, `last_studied`, `next_revision`, `confidence`, `primary_note`, `pyq_source`, `note_status`, `covered_in`
  - `subject` must be the syllabus subject, **not** the active test cycle. Record cross-subject overlap in `covered_in`.
  - Allowed values:
    - `coverage`: `not-started` | `in-progress` | `first-pass-complete`
    - `confidence`: `unknown` | `weak` | `moderate` | `strong`
    - `note_status`: `draft` | `needs-review` | `final` | `deprecated`
- **Study Sources (`Sources/`):**
  - `type: study-source`, `subject`, `section`, `source_type`, `note_status`, `primary_note`, `secondary_source`, `pyq_source`, `last_verified`
  - Never set `note_status: final` autonomously.

## Tasks (`Tasks/`) & Notion Sync Contract

Pushing `00_Strategy/Tasks/**/*.md` (or `scripts/notion_task_sync.py` / `.github/workflows/sync-obsidian-tasks.yml`) to `main` triggers a one-way sync to Notion. The script never modifies repository files.

- Every task note **must** include `task` in `tags` (required by both `DASHBOARD.md` and `notion_task_sync.py`).
- Mapped frontmatter properties:
  - `title` — optional; falls back to filename stem.
  - `status` — `open` / `todo` / `to-do` / `not started` → `Not started`; `in-progress` / `in progress` / `doing` → `In progress`; `done` / `completed` → `Done`. **Pitfall:** unrecognized values (e.g., `started`) silently default to `Not started` in Notion.
  - `priority` — `high` → `High`; `medium` / `normal` → `Medium`; `low` → `Low`.
  - `task type` / `task_type` / `taskType` — `Study` | `Revision` | `Questions` | `Test / Exam` | `Review` | `Administrative` (defaults to `Study`).
  - `subject` / `subjects` (or immediate subfolder under `Tasks/`) — must match the 19 `SUBJECTS` in `scripts/notion_task_sync.py`: `Anatomy`, `Physiology`, `Biochemistry`, `Pathology`, `Microbiology`, `Pharmacology`, `Forensics`, `Community Medicine`, `Medicine`, `Surgery`, `Pediatrics`, `Obs-Gyne`, `ENT`, `Ophthalmology`, `Orthopaedics`, `Anesthesiology`, `Psychiatry`, `Dermatology`, `Radiology`. Note spelling differences vs `DASHBOARD.md` (`Forensics` vs `Forensic Medicine`, `Obs-Gyne` vs `OBG`, `Orthopaedics` vs `Orthopedics`).
  - `due` (`YYYY-MM-DD`), `scheduled` (`YYYY-MM-DD`, read by `DASHBOARD.md`), `cycle` (cycle filename stem), `projects`, `description` (optional; falls back to cleaned note body up to 6,000 chars).

## Verification

```powershell
$env:DRY_RUN="true"; python scripts/notion_task_sync.py
```

Requires `pyyaml` and `requests` (local Python may not have them installed; GitHub Actions installs both on Python 3.12).
