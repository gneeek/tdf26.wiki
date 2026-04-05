# v0.8.0 - v0.9.0 - Segment Alignment and Rider Experience

Released 2026-04-05. v0.8.0 changed from 26 equal segments to 27 alternating (8km/6km). v0.9.0 improved rider competition visibility with jersey precedence, classification cards, elevation markers, and zoom controls. ~20 PRs across both milestones.

[v0.8.0 release](https://github.com/gneeek/tdf26/releases/tag/v0.8.0) | [v0.9.0 release](https://github.com/gneeek/tdf26/releases/tag/v0.9.0)

## What went well

- **Single-goal releases** - v0.8.0 (segment alignment) and v0.9.0 (rider experience) each had a clear goal. Issues stayed focused.
- **Sequential PRs after v0.8.0 lesson** - v0.9.0 was done one PR at a time, each merged and verified before starting the next. No lost commits.
- **Merge verification** - After the PR #255 incident, we started checking `mergeCommit` via the GitHub API before proceeding. Caught the problem and established a new workflow rule.
- **Quick bug fixes** - The jersey precedence order was wrong twice (polka dot before green), caught and fixed both times within the same session.
- **Complexity estimation** - Rating each v0.9.0 issue by complexity/risk before starting helped order the work and correctly identified #258 (map jerseys) as the riskiest to defer.

## What was challenging

- **Parallel PRs caused a missed bug** - v0.8.0 had the odd/even segment lengths swapped (6km odd instead of 8km). Multiple PRs were created in parallel before the first was verified, so the mistake propagated through all of them before being caught. Required a full rework across 82 files.
- **Lost commit** - PR #255 (jersey precedence fix) was reported as merged but was actually closed. We tagged v0.9.2 on code that didn't include the fix. The bug persisted through two more releases before being caught via a screenshot. Root cause: relying on user reports instead of verifying merge state.
- **Jersey logic duplicated** - The jersey precedence computation exists in both RiderDashboard (for display) and ElevationChart (for markers). When the logic was wrong, it was wrong in both places independently. Should be a shared composable.
- **Dev server stale code** - The dev server repeatedly showed old code because it wasn't restarted after merges. Multiple rounds of "I still see the bug" were actually stale server issues, not code bugs.

## What we learned

- **Verify merges, don't trust reports** - Always check `gh pr view NNN --json mergeCommit` before proceeding with post-merge steps. A closed PR is not a merged PR.
- **Don't batch parallel PRs for data changes** - v0.8.0's segment swap mistake would have been caught at PR #1 if we'd verified before creating PRs #2-5. Sequential with verification beats parallel for data-intensive changes.
- **Complexity estimation before starting saves time** - Rating issues and deferring the riskiest one (#258 map jerseys) avoided a third jersey logic bug.
- **Screenshots are powerful bug reports** - The jersey precedence bug was definitively identified from a screenshot showing the wrong state, cutting through ambiguity about stale servers vs real bugs.
- **Extract shared logic early** - The jersey precedence computation should have been a composable from the start, not duplicated. File an issue for the refactor.

## What we lack

- **Shared composable for jersey logic** - Same computation in RiderDashboard and ElevationChart. Should be `composables/useJerseys.ts`.
- **Automatic dev server restart** - Dev server requires manual restart after each merge. A file watcher or hook would help.
- **PR merge polling** - We discussed proactively polling PR status every 1-2 minutes instead of relying on manual "merged" reports. Not implemented yet.
- **Workflow for parallel vs sequential PRs** - No clear heuristic for when it's safe to work on the next issue in parallel vs when to block on the current PR being approved and merged. Data changes and logic changes should block (v0.8.0 segment swap, v0.9.0 jersey precedence). UI additions and independent features can safely proceed in parallel. Need a rule: if the next issue reads or modifies the same files or data as the current PR, wait for merge before starting.
- **Retro before wiki** - Previous retros were discussed internally rather than shown for discussion before publishing. This retro was reviewed first. Good pattern to keep.
