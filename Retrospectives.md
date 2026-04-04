# Retrospectives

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
