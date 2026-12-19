# Current Task — Refresh Project Overview Documentation

Status: Complete
Owner: Codex
Created: 2026-12-18
Last updated: 2026-12-18

## Task Summary
Bring the repository's project overview documents into line with the checked-in Thorium/Chromium source tree and current documented work. The root README described an unrelated continuity-protocol project, and current-state documentation misstated the tracking status of the conflicting license files.

## Goal And Success Criteria
- **Goal:** make the root entry point and project overview documents accurately describe this browser source/build repository and its current evidence.
- **Observable conditions:** README describes the Thorium-based Chromium repository and links to the documentation/build entry points; `CURRENT_STATUS.md`, `SYSTEMDOC.md`, and `FILESTRUCTURE.md` agree on verified project identity, local UI patch status, and the unresolved tracked license-file conflict; no build/runtime claim is added.
- **Out of scope:** browser source or patch edits, licensing decisions, product renaming, build-guide changes absent a verified error, builds/tests, and external publication.

## References
- `AGENTS.md`
- `docs/CONTRIBUTING.md`, `docs/TASK_WORKFLOW.md`
- `docs/CURRENT_STATUS.md`, `docs/SYSTEMDOC.md`, `docs/FILESTRUCTURE.md`
- `docs/finished/2026-12-18_windows-phase-1-browser-ui-foundation.md`
- `README.md`, `docs/README.md`, `docs/BUILDING.md`, `docs/BUILDING_WIN.md`
- `version.py`, `patch_scripts/series/series`, `docs/PATCHES.md`
- `LICENSE`, `LICENSE.md`

## Checklist
- [x] Compare the current overview documents with repository files and the archived UI task evidence.
- [x] Update the root README and the overview documents that contain stale facts.
- [x] Review relative links and the final diff; run `git diff --check`.

## Decisions And Notes
- Both `LICENSE` and `LICENSE.md` are tracked; their texts differ (Apache-2.0 and BSD 3-Clause respectively). This task reports the conflict without resolving it.
- `version.py` pins Chromium `159.0.8154.74`; the archived Windows UI task records a successful non-writing applicability check against that pinned source checkout. No browser build or runtime verification is claimed.
- Preserved pre-existing worktree changes outside this documentation scope. No browser source, patch or build instructions were changed.

## Verification
- [x] Relative Markdown links resolve in the four updated overview files: `README.md`, `docs/CURRENT_STATUS.md`, `docs/SYSTEMDOC.md`, and `docs/FILESTRUCTURE.md`.
- [x] `git diff --check` passed with no output.
- [x] No browser build, automated test, or runtime check was run; these were outside the documentation-only scope.

## Documentation Updates
- [x] Updated `README.md` to describe this Thorium-based Chromium source fork and link to documentation/build guides.
- [x] Updated `docs/CURRENT_STATUS.md` with current repository, revision, UI patch and verification evidence; corrected the license-file tracking status.
- [x] Updated `docs/SYSTEMDOC.md` and `docs/FILESTRUCTURE.md` to match current documentation ownership and tracked files/directories.
- [x] Preserved the existing UI roadmap and archived Windows Phase 1 task record.

## Handoff / Follow-Ups
- Current state: overview documents match the verified repository evidence. The two tracked root license files still conflict.
- Next recommended step: resolve the repository-level license conflict in a separately authorized decision task.
- Blockers: none for this documentation task.
- Open questions: which license text is intended to govern the browser repository remains undecided.
- Changes were not committed or pushed. No journal entry was added because the available journal is imported docs-first project history rather than this repository's work log.

## Finalize When Complete
Follow `docs/TASK_WORKFLOW.md`. Do not claim a task ID. Preserve the completed charter under `docs/finished/` using its descriptive naming convention, then restore this template to `docs/CURRENT_TASK.md`. Append a journal entry only when the repository's journal conventions and accurate authorship/date are available.
