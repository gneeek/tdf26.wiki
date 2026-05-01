# Roadmap

Last updated: 2026-05-01 — v1.4.10 and v1.4.11 closed (segment 8 published 2026-04-30 and a security/bug-class cleanup burst tagged v1.4.11 the same day); three-milestone shape locked for the week ahead (v1.4.12 Friday, v1.4.13 Saturday, v1.4.14 Sunday for segment 9 publication).

## Principle: publish better each time

From v1.4.5 onward, every release anchored by a publish combines content with at least one reader-experience improvement and at least one developer-experience improvement. Content alone is not a release. Pure reader or pure developer releases may still happen when the calendar allows, but the default shape pairs them with the next publish so every reader-facing drop demonstrably moves the project forward on multiple goals at once.

Intervention releases *between* publishes (single-goal, urgency-driven, like v1.4.7) are not held to this shape. They exist to address concrete publisher-hostile or correctness issues on a sharp deadline, and are scoped accordingly.

## Now (2026-05-01 to 2026-05-03)

**v1.4.12 - Release ceremony foundation and publish-day pain fix** ([milestone](https://github.com/gneeek/tdf26/milestone/49)) — Friday 2026-05-01

*Goal 3 (publisher experience), with Goal 5 (process) carrying small additions.*

Reduces recurring publisher pain on publish day and lays the foundation for release-as-ceremony. The publish.sh push-back step that broke under branch protection during the seg 8 publish gets fixed so it stops requiring manual reconciliation on every future publication. Production state becomes visible to readers and contributors via backfilled GitHub Releases for the four tags that shipped without one (v1.4.8 → v1.4.11), and via a new release-creation step inside publish.sh that fires automatically on every publication going forward. Two small How-We-Work additions land alongside: a late-add policy for publish-day work (no documented ceiling existed; an ad-hoc judgement call landed safely on the seg 8 publish only because the change was three lines), and a slip-rate tally so future retros can answer "is the rider-driven slip rate climbing?" without reconstructing it from frontmatter dates.

**v1.4.13 - Reader improvements and segment 9 prep** ([milestone](https://github.com/gneeek/tdf26/milestone/47)) — Saturday 2026-05-02

*Goal 1 (reader experience) + Goal 2 (content quality).*

Lands one substantive reader-experience improvement: an in-page lightbox for entry images, replacing the current behaviour where image clicks open the source URL in a new tab and pull readers off the entry. A content-quality data correction in the seg-10 area also lands here, surfaced during seg-8 block research. Segment 9's entry gets its final publisher review pass and dataCutoff prep on Saturday; the entry stays in draft and ships under v1.4.14 on Sunday.

**v1.4.14 - Publish better: segment 9** ([milestone](https://github.com/gneeek/tdf26/milestone/48)) — Sunday 2026-05-03

*Goal 2 (content quality) + Goal 1 (reader experience).*

Segment 9 publishes: the descent from the Beynat plateau down into the Corrèze valley toward Tulle. The new release-creation step in publish.sh (from v1.4.12) fires the GitHub Release automatically as part of the deploy — first publication under the release-as-ceremony foundation. Also the first publication after the publish.sh push fix lands, so the manual-reconciliation pattern that fired during the seg 8 publish should not recur.

## Next

**v1.4.15 - Publish better: segment 10** — Wed 2026-05-06. Tulle: lace, accordion, memory. Segment 10 draft is already in the repo from v1.4.10's content research; reader and developer items will be scoped at the v1.4.14 retro.

## Later

**v1.5.0 - Cycling content and map jerseys** ([milestone](https://github.com/gneeek/tdf26/milestone/26))

*Goal 2: Content quality. Goal 1: Reader experience.*

As the Tour de France itself approaches in July, readers will want to see live race data alongside the travelogue. Currently no live pro cycling data is displayed and the map does not show jersey markers for the leaders. This release makes the site feel connected to the real event it has been building up to. Most valuable closer to July.

**v1.6.0 - Admin tooling for publishers** ([milestone](https://github.com/gneeek/tdf26/milestone/11))

*Goal 3: Publisher experience.*

Many publishing operations currently require code changes or direct file edits: POI editing, site settings, publish schedule management. This creates friction for any publisher who is not already familiar with the codebase. This release gives publishers UI-based control over these operations so that non-developer publishers can contribute without needing a full development environment. Ships the schedule editor (#73) and site settings editor (#71), at which point v1.4.6's dropped nav links get restored.

**Accessibility** — Reader experience (Goal 1) extended to readers with accessibility needs. A WCAG accessibility audit and remediation across all pages and components. Not yet scoped to a release, but inherited from the broader reader-experience commitment.

## Ongoing

Foreshadowed content from segment 1 (red sandstone of Collonges, lace workshops of Tulle, Suc au May, Plateau de Millevaches, Mont Bessou) is tracked as entries are written. Each promise needs text and images in the correct segment. This is a content-quality commitment (Goal 2) that operates alongside whichever release is current.

Literary through-lines are also tracked ongoing. The Barthes "Tour as epic" argument is staged across segments 6, 12, and 15 (see `project_barthes_callback.md` in memory). The Saintsbury voice is reserved for segment 24 (Meymac abbey), with advance notice to the voices project so sample development can happen first (see `project_meymac_voice.md`).

## Completed

- **v1.4.11** - Security and bug-class cleanup ([release](https://github.com/gneeek/tdf26/releases/tag/v1.4.11)) - tagged 2026-04-30 alongside the segment 8 publish-day window. Cleared the high-severity CodeQL alerts (image-attribution sanitization across four hand-rolled stripHtml call-sites, deploy-workflow GITHUB_TOKEN permissions), closed two parallel-source-of-truth and silent-failure bug-classes (CATEGORIZED_CLIMBS now derived from points-config, publish.sh deploy-success now gated on actual exit code), and landed the better-sqlite3 postinstall rebuild. Five-of-five commit-tier items shipped (success bar was three-of-four). The publish.sh push-back failure surfaced during the seg 8 publish landed under v1.4.12 because the v1.4.11 tag had already pinned to the cleanup-burst commit before that issue was filed.
- **v1.4.10** - Publish better: segment 8 with three-parallel-strands experiment ([release](https://github.com/gneeek/tdf26/releases/tag/v1.4.10) | [mid-flight retro](https://github.com/gneeek/tdf26/wiki/Retro-v1.4.10) | [closure retro](https://github.com/gneeek/tdf26/wiki/Retro-v1.4.10-closure)) - Segment 8 (Côte de Miel) published 2026-04-30, the project's first one-day rider-driven publication slip. Three reader-experience improvements (homepage thumbnails, entry-archive page reachable from the homepage, entry-page rider-stats strip) plus one late-arriving site-wide reader fix (external links open in a new tab); Dependabot wave cleared (seven PRs, zero source changes); segment 9 and 10 drafts produced via single-pass block research across km 50–70. First release organised as three parallel strands of Claude work; the parallelism produced real throughput compression without rework. Surfaced the publish.sh step-9 push-back failure under branch protection (carries forward into v1.4.12).
- **v1.4.9** - Segment 7 publication: The road through Beynat ([release](https://github.com/gneeek/tdf26/releases/tag/v1.4.9) | [retro](https://github.com/gneeek/tdf26/wiki/Retro-v1.4.9)) - segment 7 published Sun 2026-04-26, anchored by the Cabane de la Fée Neolithic dolmen. First retro produced under formal `/retro` skill enforcement; pair-writing disclosure footer introduced on entries from segment 7 onward.
- **v1.4.8** - Segment data correctness audit ([release](https://github.com/gneeek/tdf26/releases/tag/v1.4.8) | [retro](https://github.com/gneeek/tdf26/wiki/Retro-v1.4.8)) - end-to-end verification of every town, climb, and attraction in `data/segments.json` against the master GPX, with per-segment corrections and root-cause fixes to `processing/split_gpx.py` (route-proximity assignment) and `processing/validate_points.py` (summit-km cross-check). Closes the class-of-bug that produced segment 6's Beynat/Lanteuil correction.
- **v1.4.7** - Protecting the incoming publisher ([release](https://github.com/gneeek/tdf26/releases/tag/v1.4.7) | [retro](https://github.com/gneeek/tdf26/wiki/Retro-v1.4.6-v1.4.7)) - intervention release before the second publisher's onboarding window opened. Image frontmatter corruption fixed with a YAML parser; rider-data save path silent failures replaced with subprocess exit-code propagation; admin picker attribution corrected. Test-first discipline measured in retro.
- **v1.4.6** - Publish better: segment 6 ([release](https://github.com/gneeek/tdf26/releases/tag/v1.4.6) | [retro](https://github.com/gneeek/tdf26/wiki/Retro-v1.4.6-v1.4.7)) - second release under the publish-better-each-time principle. Segment 6 published 2026-04-22 with a homepage layout fix surfacing recent entries above the fold, a Stage 9 summary stats block, `publish.sh` self-committing its own frontmatter changes, admin nav cleanup, and stale-branch hygiene.
- **v1.4.5** - Publish better: segment 5 with reader and dev improvements ([release](https://github.com/gneeek/tdf26/releases/tag/v1.4.5) | [retro](https://github.com/gneeek/tdf26/wiki/Retro-v1.4.5)) - first full execution of the "publish better each time" shape. Segment 5 published on schedule 2026-04-19; inline visual primitives (InlineFigure, StreetViewEmbed) invented under content pressure; climb/sprint points audit with CI validation; destructive-git PreToolUse hook paired with `.gitignore` curation.
- **v1.4.2** - Correct Collonges ([release](https://github.com/gneeek/tdf26/releases/tag/v1.4.2) | [retro](https://github.com/gneeek/tdf26/wiki/Retro-v1.4.2)) - Collonges-la-Rouge positioning, display, and narrative corrections. The retro covers the period through the segment 4 publish on Wed 2026-04-15 and the lost-commit incident that preceded it.
- **v1.4.1** - Capturing process momentum - nested OODA loops and parallel branches/sessions notes entries on unfold, label hygiene audit ([release](https://github.com/gneeek/tdf26/releases/tag/v1.4.1) | [retro](https://github.com/gneeek/tdf26/wiki/Retro-v1.4.1))
- **v1.4.0** - Keeping the reader commitment - segment 3 (The Causse Between), town positions verified against GPX, nearby attractions deduplicated via route-proximity, dropdown subtitles + em-dash cleanup, rider stats mobile fullscreen fix ([release](https://github.com/gneeek/tdf26/releases/tag/v1.4.0) | [retro](https://github.com/gneeek/tdf26/wiki/Retro-v1.4.0))
- **v1.3.5** - Unfold v1 ([release](https://github.com/gneeek/tdf26/releases/tag/v1.3.5) | [retro](https://github.com/gneeek/tdf26/wiki/Retro-v1.3.5) | [site](https://gneeek.github.io/unfold) | [source](https://github.com/gneeek/unfold)) - first version of the portable practices companion site, home page with philosophy section, three stub pages, three migrated notes entries, pretty permalinks
- **v1.3.4** - Segment 2 content, gradient fix, dataCutoff bug fix, CI draft check fix ([release](https://github.com/gneeek/tdf26/releases/tag/v1.3.4) | [retro](https://github.com/gneeek/tdf26/wiki/Retro-v1.3.1-v1.3.4))
- **v1.3.3** - Snapshot consistency - dataCutoff field, map uses snapshot data, stats recalculated from filtered log ([release](https://github.com/gneeek/tdf26/releases/tag/v1.3.3))
- **v1.3.2** - Content licensing - dual license, structured image attribution for CC compliance ([release](https://github.com/gneeek/tdf26/releases/tag/v1.3.2))
- **v1.3.1** - Maintenance - dependency updates, vitest and marked ([release](https://github.com/gneeek/tdf26/releases/tag/v1.3.1))
- **v1.3.0** - Publisher experience - image validation, attraction links, image picker search suggestions ([release](https://github.com/gneeek/tdf26/releases/tag/v1.3.0) | [retro](https://github.com/gneeek/tdf26/wiki/Retro-v1.3.0))
- **v1.2.0** - Reader experience - sticky nav, clickable entry cards, consistent fullscreen overlays ([release](https://github.com/gneeek/tdf26/releases/tag/v1.2.0) | [retro](https://github.com/gneeek/tdf26/wiki/Retro-v1.2.0))
- **v1.1.0-v1.1.1** - Post-launch polish - jersey composable, completed towns/climbs, test coverage ([release](https://github.com/gneeek/tdf26/releases/tag/v1.1.0) | [retro](https://github.com/gneeek/tdf26/wiki/Retro-v1.1.0-v1.1.1))
- **v1.0.0** - First public release ([release](https://github.com/gneeek/tdf26/releases/tag/v1.0.0) | [retro](https://github.com/gneeek/tdf26/wiki/Retro-v1.0.0-rc))
- **v0.9.0** and earlier - see [release history](https://github.com/gneeek/tdf26/releases)
