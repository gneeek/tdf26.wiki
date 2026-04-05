# v1.0.0-rc - Release Candidate Polish

Released 2026-04-05. Polish release preparing the site for public sharing on launch day. 5 PRs fixing visual issues, data accuracy, and missing metadata. Built on top of v0.9.0's rider experience work.

[v1.0.0-rc release](https://github.com/gneeek/tdf26/releases/tag/v1.0.0-rc) | [v0.9.0 release](https://github.com/gneeek/tdf26/releases/tag/v0.9.0)

## What went well

- **Tight scope** - 5 issues, all visual polish and data fixes. No feature creep. The "1-3 goals" principle from the v0.4.0 retro was followed: one goal (ready for public sharing), only issues that served it.
- **Sequential workflow held** - Every PR merged and verified before the next was started. No repeat of the v0.8.0 parallel PR problem or the v0.9.0 lost commit. The merge verification habit is now automatic.
- **Bug discovery from screenshots** - The fullscreen viewport issue (#272), climb marker positions (#260), and compact progress bars (#257) were all identified by looking at the actual production site. Continues the pattern from v0.9.0 where screenshots are the best bug reports.
- **Data accuracy improvements** - Climb markers now use actual GPX summit positions instead of approximate coordinates. Date labels on weather and rider stats make it clear when data was captured. Small details that matter for credibility.
- **Favicon iteration** - The redesigned favicon (correze-red background, black tyre, silver spokes, yellow hub) works on both light and dark themes at small sizes. Addressed a longstanding issue (#211) that was deferred through multiple releases.
- **Fast release cadence** - 5 PRs merged in under an hour. The workflow (issue → branch → PR → merge → verify → tag) is now smooth enough that polish releases are cheap to ship.

## What was challenging

- **Knowing when to stop** - With launch day approaching, there's always one more thing to fix. The RC could have grown to 10+ issues if we hadn't held the line. The deferred v0.9.0 issues (map jerseys #258, shared jersey composable) are still open.
- **Multiple RC tags** - 5 pre-release tags (rc.1 through rc.5) before the final v1.0.0-rc. Each was a single fix. The tagging is useful for traceability but creates noise in the tag list. Could batch more aggressively for polish-only changes.

## What we learned

- **Polish releases are a distinct category** - They're not features, not bug fixes, not infrastructure. They're "does this look right to a new visitor?" issues. Treating them as their own release with their own goal works well.
- **Deferred issues don't disappear** - The jersey composable (#240 partial), map jerseys (#258), and entry links from attractions (#207) have been carried forward through 3+ releases. They should either be scheduled or explicitly dropped.
- **The workflow is mature** - From v0.4.0's merge conflicts and lost commits to v1.0.0-rc's smooth sequential merges, the process improvements have compounded. The gitflow rules, merge verification, and sequential PR discipline are paying off.
- **Date context matters** - Adding `fetchedAt` to weather and date labels to rider stats was a small change but makes the data trustworthy. Readers can see the data isn't stale.

## What we lack

- **Shared jersey composable** - Still duplicated in RiderDashboard and ElevationChart. Identified in the v0.9.0 retro, still not extracted. Risk: next jersey logic change will need to be made in two places again.
- **Automated deploy from CI** - Still running `./scripts/publish.sh` manually. Identified in v0.4.3 retro and every retro since. The GitHub Actions workflow exists but is disabled.
- **Post-launch issue triage** - 4 open milestones remain (Map Enhancements, Polish, Cycling Content, Post-Launch). No prioritisation of what comes after launch.
- **Tag hygiene** - 5 RC pre-release tags plus the final tag. Consider whether every single-fix polish change needs its own tag, or whether batching 2-3 fixes per tag is better for the changelog.
