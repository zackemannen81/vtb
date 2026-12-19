# Current Task — Windows Phase 1 Browser UI Foundation

Status: Complete
Owner: mrWhite (design/product decisions) / A008 (execution and documentation)
Created: 2026-12-11
Last updated: 2026-12-18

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
- [x] Verify relevant Thorium overlay/patch owners and patch order against Chromium 159.0.8154.74, including local changes, before editing.
- [x] Implement only the approved in-browser branding and semantic color-token foundation using the smallest verified owner(s). Repaired malformed hunk counts and corrected the Windows resource insertion context in the existing `other/vtb-retro-browser-ui.patch`; it maps the approved roles in Chromium's color mixer and uses the supplied VTB art only on Windows About.
- [x] Run focused checks that are available and proportionate; compare against baseline. Record checks not run and why; avoid an unplanned full build.
- [x] Inspect the final diff and keep this charter plus `docs/VTB_UI_REDESIGN_PLAN.md` current as each item changes.

## Decisions And Notes
- Windows is the first implementation/evaluation platform; later platforms are deferred, not rejected.
- The initial implementation slice is limited to in-browser branding and semantic color roles. It does not redesign browser layout or navigation.
- User statement that Thorium works at least as well as Chrome is an opinion without independent evidence; do not claim parity or superiority as fact.
- The log and existing desktop process are observed evidence, but A008 did not run a build or automated test and made no browser-source changes during the baseline step.

## Verification
- [x] Read and record the supplied build log completion/configuration; the saved About screenshot displays Version 159.0.8154.74 (Official, 64-bit), but this is not a fresh live runtime check.
- [x] `chrome/VERSION` in the separate Chromium checkout reports `159.0.8154.74` (HEAD `b2cb8d2c34`). The four affected source paths have no staged or unstaged tracked changes. `git apply --check` against that checkout passed; it did not modify the checkout.
- [x] Run `git diff --check` for tracked documentation; it passed after removing an extra blank EOF line. Manually review the new untracked plan and its referenced paths.
- [x] A focused contrast calculation for the approved solid colors found primary, secondary and accent text roles above 4.5:1 on their mapped dark backgrounds. Muted text is 5.02:1 for the text-field placeholder, 5.21:1 on inactive tabs and 5.42:1 on the app background. Disabled text intentionally has lower contrast to distinguish disabled controls.
- [x] `git diff --check` passed for the final overlay and documentation changes.
- [x] No Chromium build, automated tests or live browser checks were run. The supplied first-build log records a 15h2m33.36s build; a full rebuild was outside this bounded task and was not justified by patch-format/applicability checks. Visual runtime results therefore remain unverified.

## Documentation Updates
- [x] Update the live checklist in `docs/VTB_UI_REDESIGN_PLAN.md` and this charter together; record the Retro direction, approved `oldscool` values, supplied logo, visual findings and remaining source-integration work.
- [x] Update `docs/CURRENT_STATUS.md` to record the active Windows UI patch as source-level work, with no build/runtime claim.
- [x] No `docs/SYSTEMDOC.md` update: this patch does not change the repository's architecture.
- [x] Update `docs/FILESTRUCTURE.md` to list the new staged plan document.
- [x] `docs/PATCHES.md` and `patch_scripts/series/series` already list this patch; series order and membership did not change.

## Handoff / Follow-Ups
- Current state: complete. The existing patch was repaired in the VTB overlay repository and applies cleanly to the relevant Chromium M159 files. It defines the approved dark Windows semantic colors and uses VTB artwork on the Windows About page only. It does not rename the product or change package identity, layout or browser behavior. The saved baseline and concept captures remain references, not fresh runtime evidence.
- Source checkout: `chrome/VERSION` reports `159.0.8154.74`, HEAD is `b2cb8d2c34`, and staged/unstaged diffs are empty for the four patch targets. The patch was checked without applying it. A full checkout status scan was slow and not completed; no Chromium source files were edited.
- Next recommended step: no follow-up is authorized by this charter. If continuing the roadmap, create a separate scoped charter for the next phase.
- Blockers: none for this task. Runtime appearance, compile validity and application through a full ordered-series dry run remain unverified. Direct applicability against the pinned checkout passed; no build or live check was run.
- Open questions: none for this bounded slice. No independent Chrome comparison evidence exists.
## Finalize When Complete
Follow `docs/TASK_WORKFLOW.md`. Do not claim a task ID. Preserve the completed charter under `docs/finished/` using its descriptive naming convention, then restore this template to `docs/CURRENT_TASK.md`. Append a journal entry only when the repository's journal conventions and accurate authorship/date are available.
