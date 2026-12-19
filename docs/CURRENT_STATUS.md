# Current Status

This is a verified summary of the repository tree and the latest archived work.
It distinguishes repository evidence from checks reported by a completed task;
it does not claim that the browser has been built or run in this review.

## Project identity

The source tree and Thorium documentation identify this project as Thorium, a
cross-platform Chromium fork. This checkout is maintained as the `vtb` fork.
The repository name and local UI work do not approve a different product name
or release identity. The root [README](../README.md) is the project entry point.

## Current state

| Area | Current evidence |
| --- | --- |
| Browser source and overlays | Chromium source is under `src/`; Thorium source/resources are under `thorium_shell/`; project overlays and patch tooling are present. |
| Chromium revision | `version.py` selects `159.0.8154.74`. This is the repository's configured revision, not evidence that a local Chromium checkout is synchronized. |
| Windows UI foundation | `other/vtb-retro-browser-ui.patch` is listed in `patch_scripts/series/series`. The completed [Windows Phase 1 charter](finished/2026-12-18_windows-phase-1-browser-ui-foundation.md) records the approved dark semantic colors and VTB About-page artwork, plus a non-writing applicability check against the pinned M159 checkout. The patch does not change the product name or package identity. |
| Build and release guidance | Linux, Windows, macOS, Windows cross-build, ARM/Android and release guides are present under `docs/` and `arm/`. They document checkout/setup/build procedures; they do not establish that a build was completed here. |
| Local project workflow | `AGENTS.md` and the governance documents under `docs/` define the documentation-first task workflow used in this repository. |
| Root license files | Both `LICENSE` and `LICENSE.md` are tracked. `LICENSE` contains Apache-2.0 terms and `LICENSE.md` states BSD 3-Clause; the repository-level conflict is unresolved. |

## Open verification and documentation issues

- The archived Windows UI task records that `git apply --check` passed against
  Chromium `159.0.8154.74`. No browser build, automated tests or live browser
  check were run for that task, so compiled and runtime appearance remain
  unverified.
- The Windows UI patch and the project overview documentation changes are in
  the working tree and have not been committed or pushed.
- `docs/JOURNAL.md` and ADR 0001 contain imported docs-first project history.
  ADR 0001's Apache-2.0 decision applies to that source project and does not
  resolve this repository's two tracked license files; see
  [`docs/adr/README.md`](adr/README.md).
- The conflicting root license files need a separate repository decision.
  This status report records their contents without choosing one.

## Boundaries

- Use the source, build scripts and relevant technical guides for browser and
  build claims; distinguish configured procedures from completed checks.
- Keep the browser repository's identity distinct from imported governance
  history and from undecided future product direction.
- Record task scope and verification in `docs/CURRENT_TASK.md`; keep this file
  to verified current state and known gaps.
