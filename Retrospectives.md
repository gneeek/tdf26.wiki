# Retrospectives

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
