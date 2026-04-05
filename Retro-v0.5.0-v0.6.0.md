# v0.5.0 - v0.6.0 - Streamlined Workflow and Content Enrichment

Released 2026-04-04. v0.5.0 eliminated the dev branch. v0.5.1-v0.5.3 improved test coverage and fixed bugs. v0.6.0 added content enrichment (rider markers, historical context, 34 map attractions). 9 tags shipped across the session.

[v0.5.0 release](https://github.com/gneeek/tdf26/releases/tag/v0.5.0) | [v0.6.0 release](https://github.com/gneeek/tdf26/releases/tag/v0.6.0)

## What went well

- **Dropping dev branch eliminated merge conflicts entirely** - Every release since v0.5.0 has been friction-free. No more close-reopen-resolve cycles. The single biggest process improvement of the project.
- **Continuous tagging** - Tagging every PR merge (v0.5.1, v0.5.2, etc.) gives fine-grained release history without ceremony. Every change is traceable to a tag.
- **One goal per release** - v0.5.0 (reduce friction), v0.6.0 (content enrichment) each had a clear goal. Issues stayed focused. No scope creep.
- **Research agents added real value** - The POI research produced 30 specific, real attractions with coordinates and descriptions. The archaeology research added 4 more. This would have taken hours manually.
- **Bug found by using the product** - The time unit display bug (hr:min vs min:sec) and the riders-at-0km issue were both found by looking at the actual production site. Shipping fast and checking the result catches things tests don't.

## What was challenging

- **Data format decisions during coding** - The time unit fix went through three approaches (static label, guessing from the string, data-driven field) before landing on the right one. Deciding where the unit belongs (Python data vs Vue display logic) took iteration.
- **Async component testing** - RiderDashboard couldn't be unit tested because its async setup with `await import()` requires Suspense/Nuxt runtime. Dropped it from the coverage target rather than fighting the framework.
- **Branch cleanup** - 40+ stale branches accumulated before we noticed. Now part of the workflow, but it was a one-time cleanup.

## What we learned

- **Tag on merge, clean up branches immediately** - Added to gitflow rules. Prevents stale branch accumulation and gives instant traceability.
- **Put the unit in the data, not the display** - The time_unit field in elevation JSON is more reliable than the Vue component trying to guess from the formatted string. Data should carry its own context.
- **Research before coding** - The POI research produced a richer result (34 attractions with coordinates, descriptions, and links) than ad-hoc addition during development would have.
- **Accept coverage limits** - Some components (async setup, page-level, admin) aren't practical to unit test. Setting realistic targets (85% Python, 32% JS components) is better than chasing 100%.

## What we lack

- **Automated deploy** - Still running `./scripts/publish.sh` manually. The GitHub Actions deploy workflow exists but is disabled. Each deploy requires the right Node version and branch.
- **Attraction data quality** - The 34 POIs use approximate coordinates from research. Some may be slightly misplaced. Need to verify against the actual map.
- **Entry link from attractions** - POI popups don't link to the relevant blog entry (#207 filed). Readers can't navigate from a map attraction to the article.
