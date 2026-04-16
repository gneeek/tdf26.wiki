# Roadmap

Last updated: 2026-04-16 after the v1.4.2 retrospective and re-planning.

## Now

**v1.4.3 - Audit points system** ([milestone](https://github.com/gneeek/tdf26/milestone/36))

*Goal 2: Content quality.*

Single-issue release. The segment 4 retrospective surfaced a data divergence: `data/segments.json` assigns the Puy Boubou climb to segment 4, while `data/competition/points-config.json` places it in segment 5 at km 32.8. The segment 4 narrative followed the first source. Same class of divergence likely affects other climbs and sprints. This release audits all 10 climbs and 5 sprints across the two files, reconciles to a single source of truth, and adds validation to catch future divergence.

Per the content-change rule agreed during the v1.4.2 retro, this release does not modify any published content. Corrections pick up in later entries.

## Next

**v1.4.4 - Removing recurring developer drag** ([milestone](https://github.com/gneeek/tdf26/milestone/37))

*Goal 4: Developer experience.*

Several developer-experience items are known to cause friction on every release cycle. This release removes the single most vital piece, chosen at release start from the candidate list. Narrow scope, single focus.

Candidates attached to the milestone: #358 (destructive-git hook), #322 (pre-publish verification), #328 (stats pipeline temporal coupling), #339 (release ceremony skill), #309 (CLAUDE.md legibility).

**v1.4.5 - Segment 5 and homepage layout** ([milestone](https://github.com/gneeek/tdf26/milestone/39))

*Goal 2: Content quality. Goal 1: Reader experience.*

Publishes segment 5 entry on Sun 2026-04-19 (blocked on v1.4.3 completing, since the Puy Boubou assignment decision changes what segment 5 covers). Also ships the homepage layout fix (#361) so that recent entries are visible near the top of the page on desktop and mobile — currently readers scroll past the introduction, the race rules, the DayCounter, the route map, and the elevation chart before seeing any entry links.

**v1.4.6 - Protecting the incoming publisher (conditional)** ([milestone](https://github.com/gneeek/tdf26/milestone/40))

*Goal 3: Publisher experience.*

Conditional on v1.4.3, v1.4.4, and v1.4.5 finishing with time before the publisher introduction window (Apr 20-21 soft limit). Protect the incoming publisher from known publisher-hostile bugs: silent corruption on the image picker save path (#327) and silent success on the admin API rider data save path (#330). If the preceding releases run long, this slips to a later window.

## Later

**v1.5.0 - Cycling content and map jerseys** ([milestone](https://github.com/gneeek/tdf26/milestone/26))

*Goal 2: Content quality. Goal 1: Reader experience.*

As the Tour de France itself approaches in July, readers will want to see live race data alongside the travelogue. Currently no live pro cycling data is displayed and the map does not show jersey markers for the leaders. This release makes the site feel connected to the real event it has been building up to. Most valuable closer to July.

**v1.6.0 - Admin tooling for publishers** ([milestone](https://github.com/gneeek/tdf26/milestone/11))

*Goal 3: Publisher experience.*

Many publishing operations currently require code changes or direct file edits: POI editing, site settings, publish schedule management. This creates friction for any publisher who is not already familiar with the codebase. This release gives publishers UI-based control over these operations so that non-developer publishers can contribute without needing a full development environment.

**Accessibility** - Reader experience (Goal 1) extended to readers with accessibility needs. A WCAG accessibility audit and remediation across all pages and components. Not yet scoped to a release, but inherited from the broader reader-experience commitment.

## Ongoing

Foreshadowed content from segment 1 (red sandstone of Collonges, lace workshops of Tulle, Suc au May, Plateau de Millevaches, Mont Bessou) is tracked as entries are written. Each promise needs text and images in the correct segment. This is a content-quality commitment (Goal 2) that operates alongside whichever release is current.

## Completed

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
