# Retrospectives

## v0.8.0 - v0.9.0 - Segment Alignment and Rider Experience

Released 2026-04-05. v0.8.0 changed from 26 equal segments to 27 alternating (8km/6km). v0.9.0 improved rider competition visibility with jersey precedence, classification cards, elevation markers, and zoom controls. ~20 PRs across both milestones.

[v0.8.0 release](https://github.com/gneeek/tdf26/releases/tag/v0.8.0) | [v0.9.0 release](https://github.com/gneeek/tdf26/releases/tag/v0.9.0)

### What went well

- **Single-goal releases** - v0.8.0 (segment alignment) and v0.9.0 (rider experience) each had a clear goal. Issues stayed focused.
- **Sequential PRs after v0.8.0 lesson** - v0.9.0 was done one PR at a time, each merged and verified before starting the next. No lost commits.
- **Merge verification** - After the PR #255 incident, we started checking `mergeCommit` via the GitHub API before proceeding. Caught the problem and established a new workflow rule.
- **Quick bug fixes** - The jersey precedence order was wrong twice (polka dot before green), caught and fixed both times within the same session.
- **Complexity estimation** - Rating each v0.9.0 issue by complexity/risk before starting helped order the work and correctly identified #258 (map jerseys) as the riskiest to defer.

### What was challenging

- **Parallel PRs caused a missed bug** - v0.8.0 had the odd/even segment lengths swapped (6km odd instead of 8km). Multiple PRs were created in parallel before the first was verified, so the mistake propagated through all of them before being caught. Required a full rework across 82 files.
- **Lost commit** - PR #255 (jersey precedence fix) was reported as merged but was actually closed. We tagged v0.9.2 on code that didn't include the fix. The bug persisted through two more releases before being caught via a screenshot. Root cause: relying on user reports instead of verifying merge state.
- **Jersey logic duplicated** - The jersey precedence computation exists in both RiderDashboard (for display) and ElevationChart (for markers). When the logic was wrong, it was wrong in both places independently. Should be a shared composable.
- **Dev server stale code** - The dev server repeatedly showed old code because it wasn't restarted after merges. Multiple rounds of "I still see the bug" were actually stale server issues, not code bugs.

### What we learned

- **Verify merges, don't trust reports** - Always check `gh pr view NNN --json mergeCommit` before proceeding with post-merge steps. A closed PR is not a merged PR.
- **Don't batch parallel PRs for data changes** - v0.8.0's segment swap mistake would have been caught at PR #1 if we'd verified before creating PRs #2-5. Sequential with verification beats parallel for data-intensive changes.
- **Complexity estimation before starting saves time** - Rating issues and deferring the riskiest one (#258 map jerseys) avoided a third jersey logic bug.
- **Screenshots are powerful bug reports** - The jersey precedence bug was definitively identified from a screenshot showing the wrong state, cutting through ambiguity about stale servers vs real bugs.
- **Extract shared logic early** - The jersey precedence computation should have been a composable from the start, not duplicated. File an issue for the refactor.

### What we lack

- **Shared composable for jersey logic** - Same computation in RiderDashboard and ElevationChart. Should be `composables/useJerseys.ts`.
- **Automatic dev server restart** - Dev server requires manual restart after each merge. A file watcher or hook would help.
- **PR merge polling** - We discussed proactively polling PR status every 1-2 minutes instead of relying on manual "merged" reports. Not implemented yet.
- **Workflow for parallel vs sequential PRs** - No clear heuristic for when it's safe to work on the next issue in parallel vs when to block on the current PR being approved and merged. Data changes and logic changes should block (v0.8.0 segment swap, v0.9.0 jersey precedence). UI additions and independent features can safely proceed in parallel. Need a rule: if the next issue reads or modifies the same files or data as the current PR, wait for merge before starting.
- **Retro before wiki** - Previous retros were discussed internally rather than shown for discussion before publishing. This retro was reviewed first. Good pattern to keep.

---

## v0.5.0 - v0.6.0 - Streamlined Workflow and Content Enrichment

Released 2026-04-04. v0.5.0 eliminated the dev branch. v0.5.1-v0.5.3 improved test coverage and fixed bugs. v0.6.0 added content enrichment (rider markers, historical context, 34 map attractions). 9 tags shipped across the session.

[v0.5.0 release](https://github.com/gneeek/tdf26/releases/tag/v0.5.0) | [v0.6.0 release](https://github.com/gneeek/tdf26/releases/tag/v0.6.0)

### What went well

- **Dropping dev branch eliminated merge conflicts entirely** - Every release since v0.5.0 has been friction-free. No more close-reopen-resolve cycles. The single biggest process improvement of the project.
- **Continuous tagging** - Tagging every PR merge (v0.5.1, v0.5.2, etc.) gives fine-grained release history without ceremony. Every change is traceable to a tag.
- **One goal per release** - v0.5.0 (reduce friction), v0.6.0 (content enrichment) each had a clear goal. Issues stayed focused. No scope creep.
- **Research agents added real value** - The POI research produced 30 specific, real attractions with coordinates and descriptions. The archaeology research added 4 more. This would have taken hours manually.
- **Bug found by using the product** - The time unit display bug (hr:min vs min:sec) and the riders-at-0km issue were both found by looking at the actual production site. Shipping fast and checking the result catches things tests don't.

### What was challenging

- **Data format decisions during coding** - The time unit fix went through three approaches (static label, guessing from the string, data-driven field) before landing on the right one. Deciding where the unit belongs (Python data vs Vue display logic) took iteration.
- **Async component testing** - RiderDashboard couldn't be unit tested because its async setup with `await import()` requires Suspense/Nuxt runtime. Dropped it from the coverage target rather than fighting the framework.
- **Branch cleanup** - 40+ stale branches accumulated before we noticed. Now part of the workflow, but it was a one-time cleanup.

### What we learned

- **Tag on merge, clean up branches immediately** - Added to gitflow rules. Prevents stale branch accumulation and gives instant traceability.
- **Put the unit in the data, not the display** - The time_unit field in elevation JSON is more reliable than the Vue component trying to guess from the formatted string. Data should carry its own context.
- **Research before coding** - The POI research produced a richer result (34 attractions with coordinates, descriptions, and links) than ad-hoc addition during development would have.
- **Accept coverage limits** - Some components (async setup, page-level, admin) aren't practical to unit test. Setting realistic targets (85% Python, 32% JS components) is better than chasing 100%.

### What we lack

- **Automated deploy** - Still running `./scripts/publish.sh` manually. The GitHub Actions deploy workflow exists but is disabled. Each deploy requires the right Node version and branch.
- **Attraction data quality** - The 34 POIs use approximate coordinates from research. Some may be slightly misplaced. Need to verify against the actual map.
- **Entry link from attractions** - POI popups don't link to the relevant blog entry (#207 filed). Readers can't navigate from a map attraction to the article.

---

## v0.4.1 / v0.4.2 / v0.4.3 - Small Batch Releases

Released 2026-04-04. Three point releases shipped in quick succession after the v0.4.0 retro. One goal per release, 1-2 issues each.

- v0.4.1: Mobile-ready (1 issue)
- v0.4.2: CI safety net (2 issues, no code changes)
- v0.4.3: Publishing polish (2 issues)

[v0.4.1 release](https://github.com/gneeek/tdf26/releases/tag/v0.4.1) | [v0.4.2 release](https://github.com/gneeek/tdf26/releases/tag/v0.4.2) | [v0.4.3 release](https://github.com/gneeek/tdf26/releases/tag/v0.4.3)

### What went well

- **Small batches worked** - Each release was scoped to one goal, shipped in minutes, and had minimal merge friction. Contrast with v0.4.0 which had 15 issues and multiple merge conflicts.
- **New workflow applied immediately** - The gitflow improvements from the v0.4.0 retro (assign issues, add acceptance criteria, comment with approach, close on dev merge) were used from v0.4.1 onward.
- **CI validation proved the safety net** - The intentional break exercise (v0.4.2) confirmed CI catches regressions in 45 seconds with clear error messages. The project is ready for contributors.
- **Bugs found by using the product** - The missing Rules link on mobile (#24) and the wrong time format on segment 0 (#186) were both caught by actually using the site on a phone and reading the content. Shipping to production early surfaced real issues.
- **Release process is fast** - Tag, release, deploy, update wiki takes under 5 minutes. No ceremony slowing things down.

### What was challenging

- **Merge conflicts persist** - Even with small releases, every dev-to-main PR had conflicts. The pattern of closing the PR, resolving locally, and opening a new one works but adds friction. This is a structural issue from having divergent main and dev histories.
- **Issue discovered during fix** - The time units issue (#186) turned out to be deeper than expected. The Python format_time function was wrong for long segments, not just missing a label. What looked like a 2-line fix became a Python change, data regeneration, new tests, and a component update.

### What we learned

- **One goal per release is the right size** - Forces prioritisation and prevents scope creep. If something doesn't serve the goal, it's a new issue for later.
- **Goal labels on issues show progress without updating the wiki** - The `goal: mobile-ready` label links directly to a filtered issue view. No manual wiki tracking needed.
- **Validation releases have value** - v0.4.2 had zero code changes but confirmed the CI pipeline works. That confidence is worth a release tag.
- **Check the product on real devices** - Mobile testing on an actual phone found the Rules link issue instantly. Dev tools responsive mode didn't catch it because the link was functionally hidden, not broken.

### What we lack

- **Merge conflict resolution** - The dev/main divergence creates conflicts on almost every release. Consider whether squash merges or a different branching strategy would help.
- **Automated deploy** - Manual `./scripts/publish.sh` works but requires the right Node version, nvm sourced, and the correct branch checked out. The GitHub Actions deploy workflow exists but is disabled. Consider enabling it for main pushes.

---

## v0.4.0 - Theme, Navigation, Competition System

Released 2026-04-04. 15 issues across colour theme, navigation, jersey competition system, introduction content, and stats snapshots.

[Milestone](https://github.com/gneeek/tdf26/milestone/14?closed=1) | [Release notes](https://github.com/gneeek/tdf26/releases/tag/v0.4.0)

### What went well

- **Velocity** - 15 issues shipped in a single session. The one-issue-per-PR workflow kept things reviewable and merge-ready.
- **Gitflow improved as we went** - Rules added during the release (close issues on dev merge, comment on every PR push, verify local environment) helped avoid problems later in the release. The rules already in place caught issues early.
- **Pipeline works end-to-end** - Stats, points, snapshots, weather, narrative, build, deploy all chain together. First real production deploy went smoothly.
- **Tests shipped with features** - New business logic (points calculation, narrative generator) got tests from the start. 30 new tests added naturally alongside features.
- **Theme cohesion** - The sandstone/forest palette, typography, and amber accents came together into something that feels like a travelogue rather than a generic blog.
- **Data integrity** - Caught the stats snapshot issue before it caused real problems in production.

### What was challenging

- **Merge conflicts on dev-to-main** - The gray-to-stone bulk rename touched 20 files and created conflicts in every subsequent merge to main. Two PRs had to be closed and reopened with conflict resolution.
- **Node version mismatch** - Started on Node 20 locally while the project targets 22. Caused a wrong dependency choice and a native module rebuild issue.
- **Publish script assumptions** - The script tried to git push to main (blocked by branch protection) and didn't source nvm (wrong Node version). Only discovered when actually deploying.
- **Scope creep** - v0.4.0 started as 9 issues and grew to 15 as we discovered things (stats snapshots, footer changes, marker fix, introduction content). Each was small but the release became large.
- **Velocity constrained by approval steps** - Steps waiting for human response (PR reviews, design decisions) created idle time. Work that could proceed independently should be batched.

### What we learned

- **Deploy early, deploy often** - The publish script bugs only surfaced when we actually ran it. Testing the full pipeline earlier would have caught issues sooner.
- **Bulk renames cause merge pain** - A rename touching 20 files should be its own release, not bundled with features.
- **Don't assume dependency updates won't cause conflicts** - Dependabot or other contributor PRs can create unexpected merge issues. Plan for this.
- **Close issues on dev merge** - Don't wait for the main merge. Keeps milestone tracking accurate.
- **Comment on every PR push** - Future contributors need to understand the commit history, not just the current collaborators.
- **Verify local environment first** - Check Node/Python versions match project targets before starting any work.

### What we lack

- **Release goals** - Define 1-3 goals per release upfront. Only add issues that directly serve those goals. v0.4.0 lacked this and grew from 9 to 15 issues.
- **Red-green-refactor for business logic** - Points calculation and narrative scripts were written code-first. For business logic, writing failing tests first catches design issues earlier and gives contributors a clear spec. Add a `test-first` label for calculation/data issues.
- **Problem-oriented issue titles** - Current titles prescribe solutions ("Add entries dropdown"). Better: state the problem ("No way to navigate between entries"). Leaves room for the implementer to choose the approach.
- **Test coverage targets** - JS coverage is effectively 0%, Python ~1%. Set >80% target for business logic. Don't chase UI component coverage.
- **CI validation** - Haven't verified CI catches a real regression. Do the planned exercise before opening to contributors.
