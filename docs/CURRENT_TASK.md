# Current Task — Windows Phase 1 Browser UI Foundation

Status: In Progress
Owner: mrWhite (design/product decisions) / A008 (execution and documentation)
Created: 2026-12-11
Last updated: 2026-12-11

## Read First
- `AGENTS.md`
- `docs/CONTRIBUTING.md`
- `docs/TASK_WORKFLOW.md`
- `docs/CURRENT_STATUS.md`
- `docs/SYSTEMDOC.md`
- `docs/VTB_UI_REDESIGN_PLAN.md`
- `docs/finished/2026-12-10_vtb-ui-phase-0-discovery.md`
- `docs/BUILDING_WIN.md`, `docs/PATCHES.md`, and the source/patch owners verified for the pinned revision
- `docs/FILESTRUCTURE.md`

## Task Summary
Deliver the first, Windows-only implementation slice from mrWhite's approved UI redesign plan: verify and record the existing build baseline, visually inspect the supplied concept, define the in-scope visual choices, then implement only approved browser-UI branding and a semantic color-token foundation. The reported 15-hour-plus initial build makes small, verifiable changes preferable to repeated full builds.

This is an implementation task, not an approval of a new product name, release identity, or unreviewed design detail. The boxes on the design page are behavioral/appearance descriptions; their shapes or positions do not prescribe browser layout.

## Goal And Success Criteria
- **Goal:** establish the approved branding and semantic color roles in the Windows full-browser UI, using existing Thorium/Chromium owners where verified.
- **Observable completion conditions:**
  - Existing baseline details and limitations are recorded with their evidence source; the user-reported Chrome comparison remains explicitly subjective, not a benchmark.
  - The concept images have been visually reviewed and the specific in-scope branding, semantic roles, and visible states are documented before edits.
  - Changes are limited to approved in-browser branding and color-token wiring; no parallel source of truth or unsupported product identity is introduced.
  - Focus/selected/inactive and other applicable states remain legible against the agreed criteria, and the focused checks actually run are recorded.
  - Final diff and documentation are reviewed; no full rebuild is claimed unless it was run and observed.
- **Out of scope:** window/frame or tab layout/behavior redesign; start/new-tab implementation; autohide, transparency, blur, or other effects; app/executable/package/install/update identity; Thorium Shell; non-Windows platforms; broad cleanup; full rebuild unless separately justified and explicitly recorded.

## Frozen Scope Notes
- Target platform: Windows x64, based on the user's reported existing build.
- Existing user-reported build: output `Z:\chromium\src\out\thorium`; first full build log `Z:\chromium\thorium_build.log`. The supplied `docs/references/baseline/about.png` visually displays Version 159.0.8154.74 (Official, 64-bit), corroborated by the version and product-version fields in `docs/references/baseline/windows_egenskaper.png`. These are observations from supplied screenshots, not a fresh live runtime check.
- mrWhite has explicitly approved the `oldscool` semantic palette listed below and supplied a VTB logo at `logos/vtb-logo.png` (also copied to `docs/references/vtb-logo.png`). These choices authorize in-browser UI colors and use of the supplied mark only; they do not approve a product-name, executable/package/install identity, update-channel, or Thorium Shell change.
- mrWhite has selected **Retro** (“green CRT retro style with ASCII logo”) and has now explicitly approved the `oldscool` semantic palette from `docs/info/themes.css`: accent/success `#84FF69`, hover `#ABFF91`, on-accent `#10200E`, app `#100F0A`, sidebar `#16140D`, surfaces `#1A1810`, `#211E14`, `#292519`, primary/secondary/muted/disabled text `#F3E4BC`, `#CBBD96`, `#958766`, `#625A45`, warning `#F3B65B`, danger `#EF7964`. Green marks activity, focus and success; warm beige carries text; muted olive-brown surfaces and gold-brown edges add depth. The palette is a user-approved direction; implementation still must map these roles through verified Chromium owners and preserve readable native states.
- mrWhite resolved the logo question by providing a VTB logo, present as `logos/vtb-logo.png` and `docs/references/vtb-logo.png` (both reported as 391,772 bytes); use the supplied artwork for in-browser branding without inferring a product-name, executable, package or installer identity change. The earlier ASCII-vs-geometric-mark ambiguity is no longer a blocker for choosing the supplied logo.
- Inspect current source/patch state before edits. Do not run destructive checkout/sync/setup or reset operations over existing user work.
- This task freezes the scope, not unreviewed implementation details: derive them from the referenced design and source evidence without expanding the scope.

## References
- `docs/VTB_UI_REDESIGN_PLAN.md` — live staged roadmap and progress checklist.
- `docs/info/VTB_UI_Design_Specification.pdf` and sibling `docs/info/` files — user-supplied design/reference material. The approved palette is `oldscool` from `docs/info/themes.css` as recorded above; the PDF's distinct palette remains a proposal, not the selected implementation values.
- `docs/finished/2026-12-10_vtb-ui-phase-0-discovery.md` — prior read-only findings and known verification gaps.
- `docs/BUILDING_WIN.md` — Windows build workflow; full setup/sync may mutate a Chromium checkout.
- `docs/PATCHES.md` and `patch_scripts/series/series` — patch inventory and authoritative patch order.
- `version.py` — repository's Chromium revision selection; confirm against the actual checkout before patch edits.

## Checklist
- [x] Record mrWhite's report of successful runtime, version, output path, and build log as user-supplied baseline evidence only.
- [x] Read the first-build log without modifying it. It records `build.py --no-installer --expect-os win --expect-cpu x64`, `thorium_all`, Windows x64, `avx2_fma`, official/release args and ends `15h2m33.36s Build Succeeded: 61701 steps - 1.14/s`; repeated Rust target-feature warnings appear, but the final logged status is successful.
- [x] Locate the already-running Thorium About window (PID 8268) and make one 1920×1080 desktop capture. The capture is an ephemeral gateway artifact, not in the repository; its pixels were not available in the returned text for visual assessment.
- [x] Visually inspect supplied runtime baseline captures in `docs/references/baseline/`: `normal.png`/`normal2.png` show the browser with tabs/address bar, `menu.png` an open browser menu, `start.png` the new-tab surface, `about.png` About Thorium, `settings.png` and `settings_lightTheme.png` dark/light settings, `account.png` the profile surface, and `windows_egenskaper.png` executable properties. The capture set and `docs/references/thorium_build.log` are present; no rebuild was needed. These are user-supplied captures, not a fresh live process inspection.
- [x] Read the extracted text in `docs/info/VTB_UI_Design_Specification.pdf` and inspect the supplied `docs/info/` CSS/ASCII example sources. Record mrWhite's Retro selection and keep proposed PDF values separate from the other project's sample tokens; this is not pixel review.
- [x] Visually review the collage and both concept images, applying mrWhite's clarification that side/bottom boxes describe behavior/appearance and not layout. The Retro concept's phosphor-green/dark treatment and illustrated VTB mark have been observed; the Neon Glass alternative is blue/cyan/violet. These are references only and do not approve exact browser tokens or resolve the ASCII-logo interpretation.
- [x] Finalize the bounded Windows Phase 1 visual specification: use the approved `oldscool` palette and supplied VTB logo for in-browser branding; target the existing Windows browser chrome and its applicable toolbar/menu/control states, without prescribing a new layout. Keyboard focus must be visibly marked in green; normal text must use the approved text roles and retain readable contrast across app/sidebar/surface backgrounds; inactive and disabled states must remain distinguishable without introducing effects or changing behavior.
- [ ] Verify relevant Thorium overlay/patch owners and patch order against Chromium 159.0.8154.74, including local changes, before editing.
- [ ] Implement only the approved in-browser branding and semantic color-token foundation using the smallest verified owner(s).
- [ ] Run focused checks that are available and proportionate; compare against baseline. Record checks not run and why; avoid an unplanned full build.
- [ ] Inspect the final diff and keep this charter plus `docs/VTB_UI_REDESIGN_PLAN.md` current as each item changes.

## Decisions And Notes
- Windows is the first implementation/evaluation platform; later platforms are deferred, not rejected.
- The initial implementation slice is limited to in-browser branding and semantic color roles. It does not redesign browser layout or navigation.
- User statement that Thorium works at least as well as Chrome is an opinion without independent evidence; do not claim parity or superiority as fact.
- The log and existing desktop process are observed evidence, but A008 did not run a build or automated test and made no browser-source changes during the baseline step.

## Verification
- [x] Read and record the supplied build log completion/configuration; the saved About screenshot displays Version 159.0.8154.74 (Official, 64-bit), but this is not a fresh live runtime check.
- [ ] Review relevant code/patch changes and target applicability against the actual pinned checkout.
- [x] Run `git diff --check` for tracked documentation; it passed after removing an extra blank EOF line. Manually review the new untracked plan and its referenced paths.
- [ ] Run focused browser/source checks and inspect visual results; state explicitly whether any full build or automated tests were/weren't run.

## Documentation Updates
- [x] Update the live checklist in `docs/VTB_UI_REDESIGN_PLAN.md` and this charter together; record the Retro direction, approved `oldscool` values, supplied logo, visual findings and remaining source-integration work.
- [ ] Update `docs/CURRENT_STATUS.md` only if verified current-state facts change.
- [ ] Update `docs/SYSTEMDOC.md` only if actual system/architecture changes warrant it.
- [x] Update `docs/FILESTRUCTURE.md` to list the new staged plan document.
- [ ] Update `docs/PATCHES.md` if the active patch series changes.

## Handoff / Follow-Ups
- Current state: the task remains In Progress and scope-frozen. The saved runtime captures are present under `docs/references/baseline/`; the About capture displays Version 159.0.8154.74 (Official, 64-bit), and the concept and baseline image pixels have now been visually reviewed. These are saved artifacts, not a fresh build or live runtime check.
- Chromium checkout verification: read-only `git status -uno --short --branch` returned exit 0 with `## HEAD (no branch)`, so no tracked changes were reported; untracked files are omitted by `-uno`. `git log -4 --oneline --decorate` showed `b2cb8d2c34 (HEAD) build`, `3909c82649 baseline`, and `56b8dfb121 (grafted, tag: 159.0.8154.74)` as the parent. The checkout is on the pinned M159 source line; A008 ran no sync, setup, build, or test.
- Next recommended step: inspect and confirm the relevant Windows Chromium/Thorium color and in-browser logo owners against the pinned M159 checkout, then make the smallest patch/overlay change that applies the approved palette and logo without changing product or package identity.
- Blockers: none on the selected palette or logo. The pinned source checkout was verified read-only, but A008 has not run sync/setup, edits, a build, or tests there. Preserve this separate checkout and put authorized changes in the VTB overlay/patch repository; review untracked files before any source-side operation.
- Open questions: confirm the exact existing Windows color-mixer and in-browser logo resource owners, then validate that the approved values and supplied logo can be wired without touching excluded identity or layout. Review untracked files before operations in `Z:\chromium\src`. The user's clarification that side/bottom boxes describe behavior/appearance rather than layout is recorded. No independent Chrome comparison evidence exists.

## Finalize When Complete
Follow `docs/TASK_WORKFLOW.md`. Do not claim a task ID. Preserve the completed charter under `docs/finished/` using its descriptive naming convention, then restore this template to `docs/CURRENT_TASK.md`. Append a journal entry only when the repository's journal conventions and accurate authorship/date are available.
