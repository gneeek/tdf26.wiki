# Roadmap

Last updated: 2026-04-21 — v1.4.6 planning amended with segment 6 data correctness (#395) and v1.4.8 segment data audit milestone added. First planning session under the retro-precedes-planning cadence (established in the v1.4.5 retro).

## Principle: publish better each time

From v1.4.5 onward, every release anchored by a publish combines content with at least one reader-experience improvement and at least one developer-experience improvement. Content alone is not a release. Pure reader or pure developer releases may still happen when the calendar allows, but the default shape pairs them with the next publish so every reader-facing drop demonstrably moves the project forward on multiple goals at once.

Intervention releases *between* publishes (single-goal, urgency-driven, like v1.4.7) are not held to this shape. They exist to address concrete publisher-hostile or correctness issues on a sharp deadline, and are scoped accordingly.

## Now

**v1.4.6 - Publish better: segment 6** ([milestone](https://github.com/gneeek/tdf26/milestone/41))

*Goal 2 (content quality) + Goal 1 (reader experience) + Goal 4 (developer experience).*

The second release under the "publish better each time" principle. Segment 6 publishes Wed 2026-04-22.

Contents:

- **#382 segment 6 entry** — the quiet segment. Madrid-review voice, with Machado as implicit literary frame (Generation of '98 poet who died in exile in France, 1939) and Blondin as the cycling-lineage reference; a one-sentence Barthes reference foreshadows the Tour-as-epic argument to be developed at seg 15 (Suc au May).
- **#361 homepage layout fix** — recent entries appear above the fold on desktop and mobile. Slipped from v1.4.5.
- **#381 Stage 9 summary stats block** — a scannable summary (distance, elevation, categorized climbs, stage date, segments published) on the homepage, coordinated with #361 so the layout supports both.
- **#383 publish.sh commits its own frontmatter changes** — closes the publish-to-git reconciliation gap so `main` matches the deployed artifact immediately after deploy. Surfaced in the v1.4.5 retro: segment 5 deploy and repo reconciliation separated by 18 hours.
- **#384 drop admin nav links** to `/admin/schedule` and `/admin/settings` (target pages do not yet exist; restored in v1.6.0 when they ship).
- **#385 local branch cleanup** — remove stale squash-merged feature branches from the tdf26 checkout. Pairs with #383 on the "keep `git status` load-bearing" theme.
- **#395 segment 6 data correctness** — added 2026-04-21 during seg 6 publish prep. Beynat and Lanteuil town km values were wrong in `data/town-positions.ts` and `data/segments.json`; the chart label for "Beynat" at km 37.5 was actually Lanteuil's position (38.35), while the real Beynat village is at km 46.23 (seg 7). Surgical per-segment fix. Root-cause fix promoted to v1.4.8.

Publish sequence: segment 6 ships Wed 2026-04-22 carrying #382 + #361 + #381. The developer and data items (#383, #384, #385, #395) land during the window, with v1.4.6 tagged by Thu 2026-04-23.

## Next

**v1.4.7 - Protecting the incoming publisher** ([milestone](https://github.com/gneeek/tdf26/milestone/40))

*Goal 3: Publisher experience.*

Intervention release before segment 7 (Sun 2026-04-26), where the second publisher's onboarding window opens. Addresses three known publisher-hostile bugs. Test-first discipline required: failing tests land before implementation. The retro will measure how well the discipline held and whether the cost was worth the signal.

Contents:

- **#327 silent image frontmatter corruption** on the image picker save path — swap the single-line regex for a proper YAML parser so multi-line `images:` lists round-trip correctly. Must ship.
- **#330 admin API silent failures** on the rider data save path — propagate subprocess exit codes; also re-run `calculate_points.py` after stats updates so rankings cannot fall out of sync. Must ship.
- **#380 admin picker attribution fix** — Wikipedia article-search path should resolve full Commons metadata rather than writing placeholder attribution. Cut candidate if the window tightens.

## Later

**v1.4.8 - Segment data correctness audit** ([milestone](https://github.com/gneeek/tdf26/milestone/42))

*Goal 4 (developer experience) and Goal 2 (content quality).*

Front-loads the verification work that has been happening reactively, one segment at a time (#218, #321, #353, #165, #260, #362, #395). Verifies every town, climb, and attraction in `data/segments.json`, `data/town-positions.ts`, and `data/attractions.json` against the master GPX; produces an audit report for publisher review before any data is mutated; lands per-segment corrections where discrepancies appear; and closes the root-cause gaps in `processing/split_gpx.py` (#341, route-proximity assignment rather than bounding box) and `processing/validate_points.py` (#369, summit-km cross-check) so this class of bug stops recurring. Scoping at the planning session after v1.4.7 ships.

Contents: epic #396 (all 26 segments) and audit-script sub-issue #397, plus the promoted root-cause issues #341 and #369.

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
