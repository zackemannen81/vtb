# VTB Browser UI — Development Plan and Live Checklist

Status: Active roadmap; Windows Phase 1 is complete and archived. Later phases require separate scoped charters.
Owner: mrWhite (product/design direction) / A008 (execution and documentation)

## Outcome

Develop the approved browser UI concept in small, verifiable Windows-first steps. This roadmap is not blanket approval for later stages; the active charter defines current scope.

## Baseline and limits

- User-reported Windows x64 Thorium build: Version 159.0.8154.74 (Official Build, 64-bit), output `Z:\\chromium\\src\\out\\thorium`, log `Z:\\chromium\\thorium_build.log`.
- The supplied build log records Windows x64, `thorium_all`, `avx2_fma`, official/release configuration, and `15h2m33.36s Build Succeeded: 61701 steps - 1.14/s`. It includes recurring Rust target-feature warnings. This confirms the recorded build result, not independent product quality.
- Saved baseline captures under `docs/references/baseline/` show Thorium's existing browser, menus, new tab, About, settings, account and executable properties. They are supplied captures, not a fresh build or live runtime validation. Keep any profile/account data private.
- The user's comparison with Chrome is subjective and is not an independently verified benchmark.

## Approved visual direction

- Retro / green CRT with the `oldscool` palette from `docs/info/themes.css`: app `#100F0A`; sidebar `#16140D`; surfaces `#1A1810`, `#211E14`, `#292519`; text `#F3E4BC`, `#CBBD96`, `#958766`, `#625A45`; accent/success `#84FF69`; hover `#ABFF91`; on-accent `#10200E`; warning `#F3B65B`; danger `#EF7964`.
- Use the supplied VTB logo for authorized in-browser branding. This does not approve changing the Thorium name, product/executable/package/install/update identity, or Thorium Shell.
- The concept images have been visually reviewed. Their layout and effects are references only; side/bottom boxes do not prescribe browser layout. The PDF's distinct palette is not the selected palette.

## Completed phase — Windows Phase 1: browser UI foundation

**Status:** Complete. The charter is archived at `docs/finished/2026-12-18_windows-phase-1-browser-ui-foundation.md`.

- [x] Record the supplied Windows build log and baseline captures with their evidentiary limits.
- [x] Visually review the baseline and supplied concept images; resolve the in-scope visual direction.
- [x] Approve the exact `oldscool` values and supplied VTB mark for in-browser use.
- [x] Verify overlay/patch ownership and ordering against Chromium 159.0.8154.74.
- [x] Implement only Windows browser UI semantic colors and bounded in-browser branding through the VTB overlay/patch workflow; the existing patch uses the approved colors and VTB About artwork without changing product identity or layout.
- [x] Run proportionate focused checks and review the scoped diff. `git apply --check` passed against the separate M159 checkout, and the approved solid text colors were checked for contrast in their mapped contexts. No build, automated tests or live browser checks were run.

**Excluded:** frame/tab layout or behavior, new-tab/start-page content, transparency/blur/glow/scanline effects, product or package identity, installer, update channel, Thorium Shell, non-Windows platforms, broad cleanup, and an unplanned full build.

## Later roadmap (separately scoped/approved)

1. Main frame and navigation states.
2. New-tab/start page.
3. Selectable themes and effects.
4. Windows accessibility, scaling and regression pass.
5. Release identity and packaging decisions.
6. Other platforms with separate acceptance criteria.

## Change log

- 2026-12-11 — Windows Phase 1 was started after scope freeze. Baseline and design review were documented; no browser-source changes, build or tests were performed in that baseline step.
- 2026-12-12 — Handoff after session interruption: VTB overlay/patch repository is the implementation target; preserve its pre-existing local documentation/assets. Chromium source remains a separate checkout and must not be edited or run through setup as part of this patch-authoring step.
- 2026-12-18 — Completed Windows Phase 1. Repaired malformed hunk counts and the M159 theme-resource context in `other/vtb-retro-browser-ui.patch`; a non-writing applicability check passed. Updated current status and archived the charter. No Chromium build, automated test or runtime check was run.
