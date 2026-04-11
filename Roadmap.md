# Roadmap

Last updated: v1.4.0 planning (2026-04-11)

## Now

**v1.4.0 - Keeping the reader commitment** ([milestone](https://github.com/gneeek/tdf26/milestone/33))

*Goal 1: Reader experience.*

A new travelogue entry is due Sunday morning at 11:00 per the twice-weekly publishing schedule. Readers arrive expecting a reviewed, well-foreshadowed new segment with current rider standings and a reading experience that works well on phones and matches the actual geography of the stage.

This release solves the problem of shipping segment 3 (Turenne) on time and in good shape. That means a reviewed content draft, an up-to-date rider stats snapshot for the publication date, a mobile-friendly presentation of stats (currently the fullscreen stats table requires horizontal scrolling on phones), accurate town positions on the stage details card for this segment, and payoff on content foreshadowed from earlier entries that is relevant to Turenne. Deliberately narrow. Reader-facing items that are not required for segment 3 to land cleanly defer to a later release.

## Next

**v1.4.1 - Capturing process momentum from v1.3.5** ([milestone](https://github.com/gneeek/tdf26/milestone/34))

*Goal 5: Process and skills improvement.*

The v1.3.5 release and its retrospective surfaced several meta-learnings about how we work: the two-agent ownership model, the unfold site as a distillation venue for portable practices, release-ceremony friction, setup-time default risks, and observations about how our process maps onto OODA loops. These insights are perishable. They decay if they are not operationalized while fresh.

This release solves the problem of carrying forward the single most urgent process or skills improvement from the v1.3.5 retro and the current planning notes. That means one item chosen at release start that either makes subsequent releases cheaper to ship, or adds material to the portable practices published on unfold. Single item, scope narrowed at release start, finished by Sunday night so that developer-experience work can begin Monday morning.

**v1.4.2 - Removing recurring developer drag** ([milestone](https://github.com/gneeek/tdf26/milestone/36))

*Goal 4: Developer experience.*

Several developer-experience items are known to cause friction on every release cycle: manual release ceremony, missing pre-publish verification that has already allowed broken content to reach production, temporal coupling in the stats pipeline that has caused at least two production bugs, and the CLAUDE.md legibility question from #309. Not all of these are equally vital, but each adds recurring drag to every piece of work that follows.

This release solves the problem of removing the single most vital piece of recurring developer drag, chosen at release start from the open developer-experience backlog. Narrow scope, single focus, finished before the Wednesday segment 4 reader commitment.

**v1.4.3 - Protecting the incoming publisher (conditional)** ([milestone](https://github.com/gneeek/tdf26/milestone/37))

*Goal 3: Publisher experience.*

A second publisher joins the project no earlier than April 14 and no later than April 21. Before that person encounters the current admin and publishing surface, known publisher-hostile bugs should be fixed: silent corruption on the image picker save path, and silent success on the rider data save path when the underlying stats regeneration has actually failed. Both have been known since the v1.3.5 maintainability review but have not yet had a release slot.

This release solves the problem of protecting the incoming publisher from at least one of the two publisher-hostile bugs before they start using the tool. Conditional on v1.4.2 finishing before the Wednesday segment 4 deadline. If v1.4.2 runs long, segment 4 takes priority and this release slips to a later window.

**v1.5.0 - Cycling content and map jerseys** ([milestone](https://github.com/gneeek/tdf26/milestone/26))

*Goal 2: Content quality. Goal 1: Reader experience.*

As the Tour de France itself approaches in July, readers will want to see live race data alongside the travelogue. Currently no live pro cycling data is displayed and the map does not show jersey markers for the leaders. This release makes the site feel connected to the real event it has been building up to. Most valuable closer to July.

**v1.6.0 - Admin tooling for publishers** ([milestone](https://github.com/gneeek/tdf26/milestone/11))

*Goal 3: Publisher experience.*

Many publishing operations currently require code changes or direct file edits: POI editing, site settings, publish schedule management. This creates friction for any publisher who is not already familiar with the codebase. This release gives publishers UI-based control over these operations so that non-developer publishers can contribute without needing a full development environment.

## Later

**Accessibility** - Reader experience (Goal 1) extended to readers with accessibility needs. A WCAG accessibility audit and remediation across all pages and components. Not yet scoped to a release, but inherited from the broader reader-experience commitment.

## Ongoing

Foreshadowed content from segment 1 (red sandstone of Collonges, lace workshops of Tulle, Suc au May, Plateau de Millevaches, Mont Bessou) is tracked as entries are written. Each promise needs text and images in the correct segment. This is a content-quality commitment (Goal 2) that operates alongside whichever release is current.

## Completed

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
