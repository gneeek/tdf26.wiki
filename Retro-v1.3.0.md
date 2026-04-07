# v1.3.0 - Publisher Experience

Released 2026-04-07. Prepared the publishing workflow for a second publisher joining after April 14. Image validation guardrail, attraction links with multiple URL support, image picker search suggestions, and local ESLint fix. 4 PRs (#295, #296, #299, #300).

[v1.3.0 release](https://github.com/gneeek/tdf26/releases/tag/v1.3.0)

## What went well

- **DX-first ordering applied again** - Fixed local ESLint (#289) first, then had lint feedback available for the remaining work. This is now a proven pattern across three releases.
- **Red-green-refactor for image validation** - Wrote 9 tests first, watched them fail, then implemented. Caught the right interface shape before writing the validation logic. The tests also caught Ruff lint issues early.
- **Interactive validation UX** - The image validation prompts the publisher rather than silently passing or hard failing. Setting `imagesOptional: true` in frontmatter means the decision persists and is visible in the file. Good balance between guardrail and flexibility.
- **Attraction links data model upgrade** - Changing `link` (string) to `links` (array of {url, label}) was a clean migration that supports multiple sources per attraction. 17 attractions got Wikipedia/official URLs.
- **Goal clarity helped scope** - "Prepare for second publisher" made every issue easy to evaluate: does this help a new publisher produce good content? Image validation, better image search, and attraction links all clearly yes.

## What was challenging

- **Ruff lint caught unused imports in CI** - The validate_entries.py had `datetime` and `patch` imports that weren't used. Ruff runs in CI but not locally (no local Ruff check in the workflow). Added a round trip.
- **better-sqlite3 native module crash** - Running `npm rebuild` while the dev server was running caused a segfault (exit 139). The rebuilt binary was incompatible with the running process's memory layout. Had to restart the dev server.
- **Attraction link research quality** - The research agent found 17 of 35 links, but these are based on knowledge rather than verified live URLs. Some may be broken. No automated link checking.

## What we learned

- **Stop dev server before npm rebuild** - Native module rebuilds replace the binary file that the running process has loaded. Always kill the dev server first.
- **Interactive prompts beat silent pass/fail** - For publisher-facing guardrails, asking "is this OK?" and recording the answer is better than either silently ignoring or hard blocking. The `imagesOptional` frontmatter approach lets publishers also bypass the prompt by editing the file directly.
- **Data model changes ripple** - Changing `link` to `links` required updating both NearbyAttractions.vue and SegmentMap.vue popup. A grep for the old field name caught the second one. Always grep after a data model change.

## What we lack

- **Local Ruff check** - ESLint runs locally now (after #289), but Ruff (Python linter) still only runs in CI. Could add `ruff check processing/` to a pre-commit hook or npm script.
- **Link verification** - 17 attraction URLs were added based on research, not verified as live. Could add a link checker script to validate URLs periodically.
- **Snapshot-based maps** - Entry maps show current rider positions rather than positions at publish time (#301 filed). Published entries should be frozen in time.
