# Roadmap

Last updated: v1.3.5 planning (2026-04-10)

## Now

**v1.3.5 - Unfold v1** ([milestone](https://github.com/gneeek/tdf26/milestone/35))

Ship first version of unfold, a separate repository and GitHub Pages site for portable practices refined through this project. Single fleshed-out home page with philosophy and principles section; three stub pages for future drafts. Metablog dialogues move from tdf26 to unfold/notes/.

- unfold repo exists with Jekyll and GitHub Pages enabled
- Home page with philosophy section aligned with wiki Home.md
- Three stub pages for five goals, work loops, PR workflow
- Three notes entries migrated from tdf26 metablog/
- tdf26 wiki and MEMORY.md point at unfold for portable practices

Remaining three content pages queued for v1.3.6 and later. Unblocks #329 (publish pipeline principles) and reduces #309 scope before v1.4.1.

## Next

**v1.4.0 - Segment 3 + polish** ([milestone](https://github.com/gneeek/tdf26/milestone/33))

Write segment 3 entry (Turenne), fix reader-facing bugs found during segment 2 publishing, and review foreshadowed content.

- Segment 3 narrative content with research-driven detail
- Mobile fullscreen stats usable without horizontal scrolling
- Town positions audited against route data
- PowerStats gradient display clear for both uphill and downhill segments
- Foreshadowed content reviewed for segment 3 relevance

**v1.4.1 - Developer experience** ([milestone](https://github.com/gneeek/tdf26/milestone/34))

Pre-publish verification, production version indicator, and reduced-scope agent context refactor.

- Build-and-preview step before deploy, plus CI tests for rendered pages
- Version indicator visible in production
- `.agent/` directory with thin stubs pointing at unfold (portable practices) and wiki (project-specific); full CLAUDE.md migration not required as part of #309 after v1.3.5

**v1.5.0 - Cycling content and map jerseys** ([milestone](https://github.com/gneeek/tdf26/milestone/26))

Live race data, map jersey markers, and daily rider distance visibility. Most valuable closer to the Tour in July.

**v1.6.0 - Admin Tooling** ([milestone](https://github.com/gneeek/tdf26/milestone/11))

POI editor, site settings editor, publish schedule editor.

## Later

**Accessibility** - WCAG accessibility audit and remediation across all pages and components.

## Ongoing

Foreshadowed content from segment 1 (red sandstone of Collonges, lace workshops of Tulle, Suc au May, Plateau de Millevaches, Mont Bessou) is tracked as entries are written - each promise needs text and images in the correct segment.

## Completed

- **v1.3.4** - Segment 2 content, gradient fix, dataCutoff bug fix, CI draft check fix ([release](https://github.com/gneeek/tdf26/releases/tag/v1.3.4) | [retro](https://github.com/gneeek/tdf26/wiki/Retro-v1.3.1-v1.3.4))
- **v1.3.3** - Snapshot consistency - dataCutoff field, map uses snapshot data, stats recalculated from filtered log ([release](https://github.com/gneeek/tdf26/releases/tag/v1.3.3))
- **v1.3.2** - Content licensing - dual license, structured image attribution for CC compliance ([release](https://github.com/gneeek/tdf26/releases/tag/v1.3.2))
- **v1.3.1** - Maintenance - dependency updates, vitest and marked ([release](https://github.com/gneeek/tdf26/releases/tag/v1.3.1))
- **v1.3.0** - Publisher experience - image validation, attraction links, image picker search suggestions ([release](https://github.com/gneeek/tdf26/releases/tag/v1.3.0) | [retro](https://github.com/gneeek/tdf26/wiki/Retro-v1.3.0))
- **v1.2.0** - Reader experience - sticky nav, clickable entry cards, consistent fullscreen overlays ([release](https://github.com/gneeek/tdf26/releases/tag/v1.2.0) | [retro](https://github.com/gneeek/tdf26/wiki/Retro-v1.2.0))
- **v1.1.0-v1.1.1** - Post-launch polish - jersey composable, completed towns/climbs, test coverage ([release](https://github.com/gneeek/tdf26/releases/tag/v1.1.0) | [retro](https://github.com/gneeek/tdf26/wiki/Retro-v1.1.0-v1.1.1))
- **v1.0.0** - First public release ([release](https://github.com/gneeek/tdf26/releases/tag/v1.0.0) | [retro](https://github.com/gneeek/tdf26/wiki/Retro-v1.0.0-rc))
- **v0.9.0** and earlier - see [release history](https://github.com/gneeek/tdf26/releases)
