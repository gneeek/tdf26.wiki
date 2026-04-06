# v1.2.0 - Reader Experience

Released 2026-04-06. Sticky navigation, clickable entry cards, consistent fullscreen overlays, and two DX quick wins (StageDetails in dev mode, branch cleanup). 3 PRs (#290, #291, #292) plus one issue closed without a PR (#288).

[v1.2.0 release](https://github.com/gneeek/tdf26/releases/tag/v1.2.0)

## What went well

- **Issue ordering paid off** - DX quick wins first (#287 StageDetails in dev mode, #288 branch cleanup) meant we had hot reload for visual iteration when working on the visual issues. The v1.1 retro lesson was applied immediately.
- **Fast visual iteration** - Entry card hover states (#282) were confirmed in one round via the dev server. No production preview needed because the component renders in dev mode.
- **Fullscreen consistency caught during review** - The sticky nav PR surfaced an existing inconsistency: map used z-50, elevation z-9999, rider standings z-9999. All three were standardised to z-[1200] in the same PR rather than filing a separate issue.
- **Tight scope held** - 4 issues, one goal (reader experience), no scope creep. The fullscreen fix was folded into #286 since it was directly caused by the sticky nav change.
- **New roadmap style** - Switched from issue number lists to goal/outcome descriptions. More readable, communicates intent rather than implementation details.

## What was challenging

- **z-index layering required thought** - The sticky header needed z-[1100] to sit above Leaflet maps (~1000), then fullscreen overlays needed z-[1200] to sit above the header. Getting the layering right required understanding Leaflet's internal z-index usage.
- **Commits landing on main instead of feature branch** - Happened twice during the session (issues #276 and #287). The local branch name `main` doesn't match the remote `master`, causing confusion when `git checkout -b feature/x main` fails silently and the commit goes to the current branch.
- **Elevation profile fullscreen gap** - After standardising z-index, the elevation profile still didn't fill the viewport because it was missing `margin:0` in its fullscreen style. A small inconsistency between components that only surfaced during testing.

## What we learned

- **Order issues to maximise tooling for later issues** - Doing DX improvements first (dev mode StageDetails) directly improved the workflow for the visual issues that followed. This should be standard practice.
- **Fix related inconsistencies in the same PR** - When the sticky nav exposed the fullscreen z-index problem, fixing all three components together was cleaner than separate issues. If the fix is directly caused by the change, bundle it.
- **Goal/outcome roadmap style communicates better** - Issue numbers on the roadmap are noise for anyone not actively working the milestone. Brief outcome descriptions tell readers what a release is for.

## What we lack

- **Branch naming consistency** - Local repo uses `master`, memory says prefer `main`. The mismatch causes commits landing on the wrong branch. Should either rename local master to main, or update the workflow to be explicit.
- **z-index documentation** - The layering is now: Leaflet ~1000, header 1100, fullscreen overlays 1200. This isn't written down anywhere. If a new component needs a z-index, they'd have to read the code to find the right value. Could add a comment in tailwind.config.ts or the How We Work wiki.
