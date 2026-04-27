# Roadmap

Last updated: 2026-04-27 — v1.4.10 in flight (segs 8 / 9 / 10 drafts in PR); v1.4.11 scoped at planning as a security and bug-class intervention release between segment 8 and segment 9 publication; segment-9 and segment-10 publish releases renumber to v1.4.12 and v1.4.13.

## Principle: publish better each time

From v1.4.5 onward, every release anchored by a publish combines content with at least one reader-experience improvement and at least one developer-experience improvement. Content alone is not a release. Pure reader or pure developer releases may still happen when the calendar allows, but the default shape pairs them with the next publish so every reader-facing drop demonstrably moves the project forward on multiple goals at once.

Intervention releases *between* publishes (single-goal, urgency-driven, like v1.4.7) are not held to this shape. They exist to address concrete publisher-hostile or correctness issues on a sharp deadline, and are scoped accordingly.

## Now

**v1.4.10 - Publish better: segment 8** ([milestone](https://github.com/gneeek/tdf26/milestone/45))

*Goal 2 (content quality) + Goal 1 (reader experience) + Goal 4 (developer experience).*

The first release organised as three parallel strands of Claude work, each in its own session. Targets segment 8's publication on Wed 2026-04-29 alongside a landing-page reader improvement and a clearance pass on the open dependency-update queue. Each strand uses this roadmap as its starting point; per-strand briefs live in `docs/strands/` in the repo.

- **Content strand.** Research the 20km block from Beynat foothills through the Corrèze valley descent into Tulle (segments 8, 9, and 10 together), then split into three diverging narratives. Segment 8 drafts and ships inside v1.4.10; segments 9 and 10 produce drafts that will ship in their own subsequent releases. The cultural payload concentrates at the Tulle end (lace, accordion-making, WWII memory); segments 8 and 9 set up that arrival. Block research up front amortises the expensive context-building across three publishes.
- **Reader-experience strand.** Improve the experience for readers landing on the homepage. The strand picks one improvement from a candidate set, ships it, and stops; the goal is a noticeably better landing page, not a particular feature.
- **Developer-experience strand.** Clear the open dependency-update queue. Verify each pending update against a real build and a real test run, merge what is safe, close what is not. Runs in its own git worktree to keep its branch-switching off the shared checkout.

The release tags after segment 8 publishes Wed 2026-04-29; the developer and reader items can land before or after the publish as long as they sit inside the milestone.

## Next

**v1.4.11 - Security and bug-class cleanup** ([milestone](https://github.com/gneeek/tdf26/milestone/46))

*Goal 5 (process) + Goal 4 (developer experience) + Goal 3 (publisher experience).*

Intervention release in the four-day gap between segment 8 publication (v1.4.10, Wed 2026-04-29) and segment 9 publication (v1.4.12, Sun 2026-05-03). No content anchor; the publish-better-each-time shape does not apply to interventions, following the v1.4.7 precedent. Three goals:

- **Process: clear high-severity CodeQL alerts.** Two trackers covering the eight remaining high-severity / hygiene alerts opened 2026-04-25: image-attribution sanitization (#440, seven alerts) and deploy-workflow GITHUB_TOKEN permissions (#442, one alert). Closes the security-tab queue down to one parked item (#441, low-severity admin shell-injection, deferred per not-internet-exposed context).
- **Developer experience: close lingering bug-classes.** Two parallel-source-of-truth and silent-failure cleanups, each of which has bitten the project once. #422 derives `CATEGORIZED_CLIMBS` from `points-config.json` (root cause of the #369 Côte de Malemort display bug). #426 adds explicit exit-code handling to `publish.sh` Step 8 (root cause of the seg 7 false-success deploy print).
- **Publisher experience (stretch): reduce publish-day interrupts.** #425 automates `better-sqlite3` rebuild on install or dev/publish startup. Drops out of scope if the four commit-tier items consume the available window. Stretch tier.

Success bar is three of the four commit-tier items landing; stretch is all five (publisher item ships too). Release tags when items ship; cadence is set by the items, not by a publication date.

**v1.4.12 - Publish better: segment 9** — The descent toward Tulle. Segment 9 draft is in flight from v1.4.10's content research; ships Sun 2026-05-03. Reader and developer items will be scoped at the v1.4.11 retro.

**v1.4.13 - Publish better: segment 10** — Tulle: lace, accordion, memory. Segment 10 draft is also in flight from v1.4.10's content research; ships Wed 2026-05-06. Reader and developer items scoped at the v1.4.12 retro.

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

- **v1.4.9** - Segment 7 publication: The road through Beynat ([retro](https://github.com/gneeek/tdf26/wiki/Retro-v1.4.9)) - segment 7 published Sun 2026-04-26, anchored by the Cabane de la Fée Neolithic dolmen. First retro produced under formal `/retro` skill enforcement; pair-writing disclosure footer introduced on entries from segment 7 onward.
- **v1.4.8** - Segment data correctness audit ([retro](https://github.com/gneeek/tdf26/wiki/Retro-v1.4.8)) - end-to-end verification of every town, climb, and attraction in `data/segments.json` against the master GPX, with per-segment corrections and root-cause fixes to `processing/split_gpx.py` (route-proximity assignment) and `processing/validate_points.py` (summit-km cross-check). Closes the class-of-bug that produced segment 6's Beynat/Lanteuil correction.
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
