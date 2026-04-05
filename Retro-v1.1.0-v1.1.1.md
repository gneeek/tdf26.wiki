# v1.1.0 - v1.1.1 - Post-launch Polish

Released 2026-04-05. v1.1.0 extracted the jersey composable, added component tests, and greyed out completed towns/climbs. v1.1.1 hotfixed the town/climb readability after user feedback. 4 PRs across both releases. Also included milestone triage and memory cleanup as housekeeping.

[v1.1.0 release](https://github.com/gneeek/tdf26/releases/tag/v1.1.0) | [v1.1.1 release](https://github.com/gneeek/tdf26/releases/tag/v1.1.1)

## What went well

- **Tight scope, fast delivery** - 3 issues, one goal (post-launch polish), all shipped in a single session. The "1-3 goals per release" rule continues to work.
- **Composable extraction paid off immediately** - Jersey precedence logic went from 93 duplicated lines across RiderDashboard and ElevationChart to a single shared `composables/useJerseys.ts`. The next jersey logic change only needs to happen in one place.
- **Test-first worked for the composable** - Writing JerseyIcon and UpcomingPoints tests (#276) before extracting the composable (#275) gave us confidence the refactor didn't break anything. 18 new tests, component coverage up from 7/14 to 9/14.
- **Housekeeping session was valuable** - Deleted/closed 3 stale milestones, created v1.1/v1.2/v1.3 roadmap, removed 7 stale memory files, closed a stale issue. The project is cleaner for it.
- **Quick hotfix turnaround** - v1.1.1 went from user feedback to deployed fix in minutes. The workflow (issue, branch, PR, merge, tag, deploy) is fast enough that hotfixes don't feel painful.

## What was challenging

- **CI failed twice on the composable PR** - First, ESLint caught `no-explicit-any` in the TypeScript interface. Second, `rankedRiders` was referenced before its declaration, causing a 500 during `nuxt generate`. The second bug was subtle: the original inline computed lazily resolved references, but passing it as a composable parameter required it to exist at call time.
- **Visual change shipped without being seen** - The completed towns/climbs feature (#274) was merged and deployed without anyone seeing it in production mode. StageDetails is hidden behind `v-if="!isDev"`, so `npx nuxt dev` never rendered it. The readability problem was only caught after production deploy, requiring a v1.1.1 hotfix.
- **Iterating on styling in production preview** - Three rounds of build/preview to get the right visual treatment (opacity-40 too faint, stone grey still too faint, correze-red-400 with bg-stone-50 worked). Each cycle took ~15 seconds for the build but the iteration loop was clunky compared to hot reload.

## What we learned

- **Preview production-only components before merging** - If a component is gated behind `v-if="!isDev"`, `npx nuxt dev` won't show it. Build and run `node .output/server/index.mjs` for visual PRs that touch production-only components. This would have caught the readability issue before it reached production.
- **Declaration order matters when extracting composables** - Inline `computed()` lazily resolves references, so declaration order doesn't matter. But when you pass a ref as a function argument, it evaluates immediately. Always declare refs before passing them to composables.
- **Get eyes on visual changes early** - The opacity approach seemed reasonable in code review but failed when actually viewed. User feedback caught what code review couldn't.

## What we lack

- **Production-only components block fast iteration** - StageDetails is gated behind `v-if="!isDev"`, so visual tweaks required a full `nuxt build` cycle (~15s) instead of instant hot reload. The fix is straightforward: show StageDetails in dev mode too (remove the v-else guard, or show both components). Then color/layout changes get Vite hot reload like everything else. File an issue.
- **Local ESLint parity** - ESLint didn't run locally due to a Node compatibility issue (`Object.groupBy is not a function`). CI caught the lint error but a local check would have saved a round trip.
- **Stale branch cleanup** - 100+ old feature/fix branches from pre-v1.0 still exist locally. Should prune.
