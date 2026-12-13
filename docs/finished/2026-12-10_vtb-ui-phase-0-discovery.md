# VTB UI Phase 0 — Discovery and Proposed Implementation Map

Status: Complete
Owner: mrWhite (approval) / A008 (discovery)
Completed: 2026-12-10

## Outcome

Read-only discovery is complete for the user-supplied **VTB — Browser UI & Visual Identity Specification** (`docs/references/VTB_UI_Design_Specification.pdf`, draft 0.1). The PDF is seven pages. It defines two themes (Retro CRT and Neon Glass), native browser chrome, deterministic chrome autohide, a local start page, preferences and optional native transparency/effects. Its own Phase 0 gate says to stop after documenting the plan and present it for approval. No application source was changed; the proposed map below is not an adopted architecture or an authorization for implementation.

The PDF's visual notes describe the Retro CRT direction as the primary reference and the earlier Thorium-branded blue/cyan/violet concept as inspiration for Neon Glass, not final product branding. This follows the document's descriptions; the design images themselves were not separately extracted from the PDF.

## Repository Findings (Observed)

- The checked-out project is the Thorium/Chromium browser source/build repository for `zackemannen81/vtb`; `origin` is `https://github.com/zackemannen81/vtb.git`.
- `patch_scripts/series/series` is the authoritative order for applying Thorium patches from `other/` onto a separate Chromium checkout. `setup.py` and the build guides describe that workflow. Therefore Chromium UI paths named in the PDF are patch targets in Chromium, not paths currently present in this repository's `src/` overlay.
- The local `src/` tree contains selected overlays, including app theme assets, old Thorium vector icons and small browser/UI component overlays. It does not contain Chromium's complete `chrome/browser/ui/views`, theme/color implementation or New Tab Page source tree.
- The inspected workspace has no Chromium checkout at `C:\src\chromium\src` (the documented Windows default) or `C:\code\chromium\src`; `CR_DIR` is unset. `version.py` pins Chromium `159.0.8154.74`. No source-level validation against that checkout, build or runtime test was possible or attempted.
- Reusable Thorium UI work is already present: `other/thorium-2024-ui-core.patch` changes browser frame/layout and Chrome color mixer code; `other/thorium-2024-menu-interactions.patch` adjusts native menu behavior; `other/thorium-browser-ui-default-prefs.patch` changes existing browser preference defaults. The series also includes `other/expand-chrome-color-choices.patch`, `other/rectangular-tabs.patch`, `other/custom-tab-width.patch`, `other/prominent-active-tab-titles.patch`, `other/classic-omnibox.patch`, and `other/add-flag-for-custom-ntp.patch`. Presence in the series does not establish that any patch can be reused unchanged for VTB.
- Existing branding owners include overlay assets in `src/chrome/app/theme/` and vector icons under `src/chrome/app/vector_icons/`, plus patch-series entries for application metadata, browser resource branding, common branding paths, install branding, version/About page, first-run welcome, and Thorium theme resources. Exact target coverage must be checked against the pinned Chromium checkout before editing.
- `thorium_shell/` is explicitly a branded Chromium Content Shell harness, not the full browser UI. It should not be treated as the owner of VTB browser chrome; whether its separate product identity remains Thorium is an approval/scope question.
- Build procedures are documented in `docs/BUILDING.md` and `docs/BUILDING_WIN.md`. On Windows, the guide uses the separate Chromium checkout, `version.py`, `setup.py`, GN configuration and `build.py`. Setup/sync commands can alter/reset the Chromium checkout; do not run them until the correct local source tree and preservation requirements are established.
- `docs/adr/README.md` requires decisions that constrain future work to be recorded as ADRs. No architectural ADR was created: Phase 0 identified candidates, but no technical architecture has been approved.

## Proposed File-Level Map (Hypotheses to Validate in Pinned M159 Source)

This is a narrow map of likely ownership; it is not a complete list of files to change. Prefer adapting existing Thorium patches and overlays over new parallel infrastructure.

| Work | Candidate repository-owned files/areas | Chromium-side targets to validate |
| --- | --- | --- |
| Product/application identity and app icon | `src/chrome/app/theme/`; existing patch owners `other/thorium-app-metadata-branding.patch`, `other/thorium-browser-resource-branding.patch`, `other/thorium-common-branding-paths.patch`, `other/thorium-install-static-branding.patch`, and platform installer/shortcut patches. Use and update the existing owners rather than making a second branding source. | Application metadata/resources, `chrome/app/theme/`, install/static branding, About/version UI and platform packaging. Exact path coverage is unverified without the checkout. |
| First-run/welcome/About identity | Existing `other/thorium-first-run-branding.patch`, `other/thorium-first-run-welcome.patch`, and `other/thorium-version-page-branding.patch`. | Existing Chromium first-run, welcome/intro and version/About WebUI resources touched by these patches. Inspect each patch against M159 before changing it. |
| Semantic baseline theme and native chrome | Existing UI/color changes in `other/thorium-2024-ui-core.patch`, `other/expand-chrome-color-choices.patch`, `other/rectangular-tabs.patch`, `other/custom-tab-width.patch`, `other/prominent-active-tab-titles.patch`, and `other/classic-omnibox.patch`; vector-icon overlays under `src/chrome/app/vector_icons/`, `src/components/vector_icons/`, `src/components/omnibox/browser/vector_icons/`, and `src/ui/views/vector_icons/`. | Likely areas from the spec and inherited patch targets: `chrome/browser/ui/color/`, `chrome/browser/ui/views/frame/` (including `BrowserView`, frame views and tabbed layout), `chrome/browser/ui/views/toolbar/`, `chrome/browser/ui/views/tabs/`, `chrome/browser/ui/views/location_bar/`, `chrome/browser/themes/`, `chrome/app/theme/`, `components/vector_icons/`, `components/omnibox/browser/` and `ui/views/`. Confirm exact classes, target build files and M159 API compatibility before proposing edits. |
| Autohide/visibility controller | No VTB implementation identified. First inspect/reuse Chromium's existing immersive/fullscreen reveal machinery; express any Thorium-specific behavior as the smallest ordered patch in `other/`, registered in `patch_scripts/series/series`, with build/tests in Chromium targets as needed. | The spec explicitly names `chrome/browser/ui/views/frame/` and the inherited UI patch includes `immersive_mode_controller_mac.mm`; inspect platform-specific immersive-mode controllers and BrowserView/layout before choosing an owner. Do not assume fullscreen-only immersive behavior satisfies normal-window autohide. |
| Local start/new-tab page | Existing `other/add-flag-for-custom-ntp.patch`, `other/thorium_webui.patch`, `other/thorium-theme-resources.patch` and `other/thorium-webui-image-resources.patch`; no new rendering runtime. | `chrome/browser/resources/new_tab_page/`, its browser-side resource/controller code, and relevant WebUI resources/build definitions. Verify the existing NTP override/theme support and offline behavior first. |
| Persisted configuration | Extend existing browser preference registration through the established preference owners; `other/thorium-browser-ui-default-prefs.patch` is a default-value patch, not by itself a VTB preference implementation. Add only necessary registration/handler/UI files after exact ownership is established. | Browser pref registration/service, settings or native chrome controls, and any new-tab preference bridge. Scope starts with active theme, autohide, activation region/delay, transparency, density/background/effects and reduced-motion only if the accepted UI exposes them. |
| Transparency/effects | No local capability confirmed. Keep all effects inside native browser chrome and use platform composition APIs only after platform-by-platform capability review. | Existing native frame/compositor/platform window composition paths (`chrome/browser/ui/views/frame/`, `ui/compositor/`, and platform-specific frame/window code). Retain opaque fallback; do not alter site rendering, sandbox or security boundaries. |

Potential platform package owners to review only if VTB branding is approved across those artifacts include `other/thorium-linux-installer-packaging.patch`, `other/mini_installer.patch`, `other/thorium-install-static-branding.patch`, platform application-resource patches and shell assets. The current task must decide whether “replace user-facing Thorium branding” includes Content Shell, installers, package names, update channels, bundle IDs and all platforms; those are not assumed here.

## Risks and Constraints

1. **No matching Chromium source checkout is available in the inspected workspace.** Candidate classes, target files, build labels and test suites cannot yet be validated; M159 code can differ materially from current upstream or inherited patch context.
2. **Inherited UI patch overlap and ordering.** `other/thorium-2024-ui-core.patch` is large and touches frame/layout/color code. New styling/autohide hunks may conflict with Thorium behavior or other series patches. The series—not filenames alone—must govern patch placement and inventory updates (`docs/PATCHES.md`).
3. **Autohide is security- and interaction-sensitive.** Menus, permission prompts, downloads, extensions, dialogs, focus traversal, keyboard navigation and origin/security signals must pin/reveal the chrome correctly. A chrome overlay must preserve the page viewport and avoid event/focus traps.
4. **Native composition is platform-specific.** Frame ownership, blur/acrylic availability, hardware acceleration and fallback behavior vary. No supported first platform or cross-platform parity expectation was supplied; avoid committing to a platform API before that decision and evidence.
5. **The spec is a target, not a detailed implementation design.** Token ownership, exact geometry, transition/state semantics, activation-region units, theme preference model and start-page data/privacy behavior need validation. Keep proposals minimal and do not introduce a parallel runtime/framework.
6. **Branding can exceed the visible browser UI.** Package IDs, executable names, update channels, signing, extension compatibility, legal notices and Thorium Shell may have compatibility or attribution implications. Preserve licensing/upstream attribution and limit identity changes to explicitly approved surfaces.
7. **Large-checkout setup is potentially destructive.** The documented version/setup workflow may reset or mutate a Chromium checkout. Locate the correct tree and check its status before invoking those commands.
8. **Performance is an acceptance criterion, not yet measurable.** Effects must be off/static by default unless approved otherwise; a baseline and target platform need to be defined before performance claims.

## Verification Approach for Approved Implementation

- Before coding: locate the preserved Chromium checkout, record its revision and clean/dirty state, compare it with `version.py`'s pin (`159.0.8154.74`), inspect setup ownership and patch order, and validate the candidate target files/classes/test labels. Do not run a reset/sync/setup operation over unpreserved work.
- Phase 1: verify brand resources/product metadata and a single semantic token source; inspect generated resource/GRD integration and preserve required attribution. Build the narrow browser/app targets and launch smoke test on the approved platform.
- Phase 2: verify both themes use the same native components; test compact chrome, menus, keyboard traversal, focus indication, contrast, high-DPI assets and existing browser commands.
- Phase 3: add state-transition tests for HIDDEN/REVEALED/FOCUSED/MENU_OPEN/PINNED and timing, plus browser/integration tests for pointer and keyboard reveal, normal/maximized windows, fullscreen independence, popup/security pinning, accessibility/focus, and unchanged viewport dimensions. Use fake clocks/timers for deterministic delay tests where existing test patterns allow.
- Phase 4: test a clean-profile offline start page, search/navigation, optional shortcuts, theme/background selection and no external request during initial render.
- Phase 5: test supported native composition per approved platform, GPU-disabled/unsupported fallback, effect-disable and reduced-motion behavior; verify site rendering/security boundaries remain untouched.
- Phase 6: verify pref persistence/migration, accessibility and regressions for downloads, extension menus, permissions, browser dialogs and shortcuts. Measure idle CPU/GPU/memory and compare the same build/profile/platform to unmodified Thorium; record method and baseline.
- Final: apply the repository's patch-series/inventory and docs-first rules; run relevant unit/browser tests and build/launch checks, `git diff --check`, review upstream attribution/licensing, and report exactly what was and was not verified. Exact commands/targets await checkout inspection.

No build, test, visual inspection of a running browser, or performance measurement was performed in Phase 0.

## Approval Gate / Open Questions

1. Approve or revise the map and staged order before any source changes.
2. Which platform is the first implementation and verification target? Is later cross-platform parity required for V1?
3. Does branding replacement include installers, package/executable/bundle identity, update channels and Thorium Shell, or only full-browser user-facing UI/resources?
4. Should the first implementation task remain Phase 1 only (branding + baseline semantic tokens), with separate approval gates for native chrome/autohide/start page/effects/configuration?
5. Are the untracked copies of the design PDF in `docs/info/` and `docs/references/` both intentionally retained, with `docs/references/` authoritative?

**Stop condition:** do not create implementation patches, modify browser/application source, run Chromium checkout/setup/build/test operations, commit, push, or create a PR until mrWhite reviews this record and approves the next scoped task. Any future commits/PRs target `zackemannen81/vtb`, never upstream Thorium.

## Verification Record

- Read the seven-page PDF at `docs/references/VTB_UI_Design_Specification.pdf` and extracted its text. Its image payload was not separately rendered/inspected during this pass.
- Read `AGENTS.md`, `docs/CURRENT_TASK.md`, `docs/CONTRIBUTING.md`, `docs/TASK_WORKFLOW.md`, `docs/CURRENT_STATUS.md`, `docs/SYSTEMDOC.md`, `docs/FILESTRUCTURE.md`, `docs/BUILDING.md`, `docs/BUILDING_WIN.md`, `docs/PATCHES.md` and `docs/adr/README.md`.
- Inspected `patch_scripts/series/series`, `version.py`, the relevant UI/prefs patches, existing app overlay directories, Thorium Shell description and Git status/remote.
- Chromium checkout path checks: `C:\src\chromium\src` absent, `C:\code\chromium\src` absent, `CR_DIR` unset.
- No application source, supplied PDF or reference asset was modified. Git changes made to record Phase 0 only are documentation governance files.
- Not run: Chromium sync/setup, build, browser launch, automated tests, accessibility or performance tests.
