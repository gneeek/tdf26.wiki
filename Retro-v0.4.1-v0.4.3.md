# v0.4.1 / v0.4.2 / v0.4.3 - Small Batch Releases

Released 2026-04-04. Three point releases shipped in quick succession after the v0.4.0 retro. One goal per release, 1-2 issues each.

- v0.4.1: Mobile-ready (1 issue)
- v0.4.2: CI safety net (2 issues, no code changes)
- v0.4.3: Publishing polish (2 issues)

[v0.4.1 release](https://github.com/gneeek/tdf26/releases/tag/v0.4.1) | [v0.4.2 release](https://github.com/gneeek/tdf26/releases/tag/v0.4.2) | [v0.4.3 release](https://github.com/gneeek/tdf26/releases/tag/v0.4.3)

## What went well

- **Small batches worked** - Each release was scoped to one goal, shipped in minutes, and had minimal merge friction. Contrast with v0.4.0 which had 15 issues and multiple merge conflicts.
- **New workflow applied immediately** - The gitflow improvements from the v0.4.0 retro (assign issues, add acceptance criteria, comment with approach, close on dev merge) were used from v0.4.1 onward.
- **CI validation proved the safety net** - The intentional break exercise (v0.4.2) confirmed CI catches regressions in 45 seconds with clear error messages. The project is ready for contributors.
- **Bugs found by using the product** - The missing Rules link on mobile (#24) and the wrong time format on segment 0 (#186) were both caught by actually using the site on a phone and reading the content. Shipping to production early surfaced real issues.
- **Release process is fast** - Tag, release, deploy, update wiki takes under 5 minutes. No ceremony slowing things down.

## What was challenging

- **Merge conflicts persist** - Even with small releases, every dev-to-main PR had conflicts. The pattern of closing the PR, resolving locally, and opening a new one works but adds friction. This is a structural issue from having divergent main and dev histories.
- **Issue discovered during fix** - The time units issue (#186) turned out to be deeper than expected. The Python format_time function was wrong for long segments, not just missing a label. What looked like a 2-line fix became a Python change, data regeneration, new tests, and a component update.

## What we learned

- **One goal per release is the right size** - Forces prioritisation and prevents scope creep. If something doesn't serve the goal, it's a new issue for later.
- **Goal labels on issues show progress without updating the wiki** - The `goal: mobile-ready` label links directly to a filtered issue view. No manual wiki tracking needed.
- **Validation releases have value** - v0.4.2 had zero code changes but confirmed the CI pipeline works. That confidence is worth a release tag.
- **Check the product on real devices** - Mobile testing on an actual phone found the Rules link issue instantly. Dev tools responsive mode didn't catch it because the link was functionally hidden, not broken.

## What we lack

- **Merge conflict resolution** - The dev/main divergence creates conflicts on almost every release. Consider whether squash merges or a different branching strategy would help.
- **Automated deploy** - Manual `./scripts/publish.sh` works but requires the right Node version, nvm sourced, and the correct branch checked out. The GitHub Actions deploy workflow exists but is disabled. Consider enabling it for main pushes.
