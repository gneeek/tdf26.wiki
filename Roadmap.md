# Roadmap

Last updated: 2026-05-28 — planning session closed v1.4.19 (segs 12-16 shipped) and themed v1.4.20 as Publish-pipeline hardening. See [docs/planning/NEXT.md](https://github.com/gneeek/tdf26/blob/main/docs/planning/NEXT.md) for the current handoff and [docs/planning/v1.4.20-scope.md](https://github.com/gneeek/tdf26/blob/main/docs/planning/v1.4.20-scope.md) for what v1.4.20 set out to do.

## Principle: publish better each time

From v1.4.5 onward, every release anchored by a publish combines content with at least one reader-experience improvement and at least one developer-experience improvement. Content alone is not a release. Pure reader or pure developer releases may still happen when the calendar allows, but the default shape pairs them with the next publish so every reader-facing drop demonstrably moves the project forward on multiple goals at once.

Intervention releases *between* publishes (single-goal, urgency-driven, like v1.4.7) are not held to this shape. They exist to address concrete publisher-hostile or correctness issues on a sharp deadline, and are scoped accordingly.

## Naming note: tags vs milestones

Production-deploy tags moved to a date-based ISO-week scheme on 2026-05-07 (PR [#532](https://github.com/gneeek/tdf26/pull/532)). Publication deploys tag as `W<NN>-seg<N>` (e.g. `W19-seg11`); non-publication deploys tag as `W<NN>.<N>` (e.g. `W19.1`). Existing semver milestone *names* (v1.4.18, v1.4.19, v1.4.20) stay as-is — future-only migration. Milestones are now issue-bags decoupled from tags; one milestone can span multiple production deploys, and each deploy gets its own retro per [Topic 9c](https://github.com/gneeek/tdf26/wiki/Retro-v1.4.17) (production-deploy-bounded retros).

## Now (~2026-05-28 to ~2026-06-10)

**v1.4.20 — Publish-pipeline hardening** ([milestone](https://github.com/gneeek/tdf26/milestone/53)) — spans the seg 17-20 run-in deploys

*Goal 3 (publisher experience) + Goal 1 (reader reliability) + Goal 5 (process).*

Segment 16 reached production a day late and briefly returned 404: publish.sh deployed a still-draft entry, and the release step has aborted on the last two publishes. With eleven entries still to ship twice weekly to the race, the publish path itself is now the largest reader-reliability risk. This cycle makes publishing safe and correct without hand-holding.

- publish.sh refuses to deploy a still-draft or broken entry, and stops surprising the publisher at the merge/release step.
- Weather lands on the segment being published, never retroactively on an already-published one.
- The release ceremony's manual steps move toward automation, guarded by a test harness for the publish scripts.

Running alongside — and setting the real cadence — is the content line: the segs 17-27 drafting run-in continues twice weekly (seg 17 publishes 2026-05-31), block-research dossiers for segs 20-22 and 23-27 land ahead of their drafts, and a standalone Tour-history essay is prepared for a July-2 publication between seg 26 and seg 27.

## Next (~mid-June)

**Data reaches the reader** — candidate spine for the milestone after v1.4.20.

*Goal 2 (content quality) + Goal 4 (developer experience).*

Climb lengths, gradients, and summit positions are corrected in the data layer, but several reader-facing surfaces still render hardcoded copies, so the corrections don't reach the page. This cycle makes the rendered entry read from the verified data, so that a data fix is a reader fix.

- Entry pages and stage details show the same climb figures the data holds.
- The parallel-source-of-truth class is closed everywhere it still renders.

## Later

**v1.5.0 — Cycling content and map jerseys** ([milestone](https://github.com/gneeek/tdf26/milestone/26))

*Goal 2: Content quality. Goal 1: Reader experience.*

As the Tour de France itself approaches in July, readers will want to see live race data alongside the travelogue. Currently no live pro cycling data is displayed and the map does not show jersey markers for the leaders. This release makes the site feel connected to the real event it has been building up to. Most valuable closer to July. Now also carries the Tour-history reader surface — a standalone essay on the Stage 9 area's Tour history, published July 2 between segments 26 and 27, drawing on research already gathered.

**v1.6.0 — Admin tooling for publishers** ([milestone](https://github.com/gneeek/tdf26/milestone/11))

*Goal 3: Publisher experience.*

Many publishing operations currently require code changes or direct file edits: POI editing, site settings, publish schedule management. This creates friction for any publisher who is not already familiar with the codebase. This release gives publishers UI-based control over these operations so that non-developer publishers can contribute without needing a full development environment. Recently absorbed [#468](https://github.com/gneeek/tdf26/issues/468) (admin image picker HTML+UTM hygiene) from v1.4.18 close-out.

**Accessibility** — Reader experience (Goal 1) extended to readers with accessibility needs. A WCAG accessibility audit and remediation across all pages and components. Not yet scoped to a release, but inherited from the broader reader-experience commitment.

## Ongoing

Foreshadowed content from segment 1 (red sandstone of Collonges, lace workshops of Tulle, Suc au May, Plateau de Millevaches, Mont Bessou) is tracked as entries are written. Each promise needs text and images in the correct segment. This is a content-quality commitment (Goal 2) that operates alongside whichever release is current.

Literary through-lines are also tracked ongoing. The Barthes "Tour as epic" argument staged across segments 6, 12, and 15 (see `project_barthes_callback.md`) is now complete — all three beats landed, the argument earned at Suc au May in seg 15. The Saintsbury voice is reserved for segment 25 (Meymac abbey), with advance notice to the voices project so sample development can happen first (see `project_meymac_voice.md`); the segs 23-27 research dossier settles the voice ahead of drafting. A geological-transition story originally framed for seg 11 is homed in the segs 20-22 research dossier — a Plateau de Millevaches segment or Mont Bessou, where the geology actually changes; sources captured in `project_next_planning_notes.md`.

## Completed

- **v1.4.19 / `W20-seg12`–`W22-seg16`** — Reader uplift and segs 14-16 prep ([retro](https://github.com/gneeek/tdf26/wiki/Retro-v1.4.19) | [seg15-16 retro](https://github.com/gneeek/tdf26/wiki/Retro-W21-seg15-W22-seg16) | [milestone](https://github.com/gneeek/tdf26/milestone/52)) — Segments 12 through 16 published 2026-05-15 → 2026-05-28 (`W20-seg12`, `W20-seg13`, `W21-seg14`, `W21-seg15`, `W22-seg16`). Reader uplift shipped as editorial entry-card thumbnail selection; data-layer work landed the climb summit-km drift assertion, the MDC pre-render validator, the rider-stats temporal-coupling fix, segs 17-27 data verification, and the tour-history corridor expansion. Closed after the `W22-seg16` deploy. Scope snapshot at [docs/planning/v1.4.19-scope.md](https://github.com/gneeek/tdf26/blob/main/docs/planning/v1.4.19-scope.md).
- **v1.4.18 / `W19-seg11`** — Data-layer stability and seg 11 prep ([release](https://github.com/gneeek/tdf26/releases/tag/W19-seg11) | [retro](https://github.com/gneeek/tdf26/wiki/Retro-v1.4.18) | [milestone](https://github.com/gneeek/tdf26/milestone/51)) — Segment 11 (Côte des Naves) published 2026-05-11 with extensive pre-publish corrections (Stade Cueille chronology, Tintignac compass, geological framing reframed as topographic, bocage block with sourced footnotes). First production deploy under the date-based ISO-week tag scheme. Post-publish hotfix cycle: rider-stats time-of-day bug surfaced ([#541](https://github.com/gneeek/tdf26/issues/541)), EntryCard objectPosition pass-through landed (PR [#540](https://github.com/gneeek/tdf26/pull/540)), snapshot-files gitignore lifted (PR [#542](https://github.com/gneeek/tdf26/pull/542)). EntryCard component extracted (PR [#536](https://github.com/gneeek/tdf26/pull/536), [#522](https://github.com/gneeek/tdf26/issues/522)); CodeQL shell-injection alerts cleared (PR [#533](https://github.com/gneeek/tdf26/pull/533), [#441](https://github.com/gneeek/tdf26/issues/441)); tour-history research dossier landed (PR [#526](https://github.com/gneeek/tdf26/pull/526), refs [#502](https://github.com/gneeek/tdf26/issues/502)); date-based tag scheme shipped (PR [#532](https://github.com/gneeek/tdf26/pull/532), [#519](https://github.com/gneeek/tdf26/issues/519)).
- **v1.4.17** — Segment 10 publication, data-layer regime first run, strands becoming first-class ([release](https://github.com/gneeek/tdf26/releases/tag/v1.4.17) | [retro](https://github.com/gneeek/tdf26/wiki/Retro-v1.4.17)) — Segment 10 (Tulle) published Wed 2026-05-06. Three v1.4.18-milestoned strands shipped under this tag (Strand A segs 11-13 verification, Strand B per-source-of-truth assertions, Strand C JSON Schema validation), surfacing the milestone-vs-tag drift that motivated Topic 9. First clean run of the strand-as-first-class pattern at three-strand parallelism.
- **v1.4.16** — Same-day chore release (HistoricalContext component + Tulle TdF stages) shipped between seg 9 and seg 10 ([release](https://github.com/gneeek/tdf26/releases/tag/v1.4.16)). First worked example of an interleaved chore-deploy under the release-ceremony foundation.
- **v1.4.15** — Inline chore tags for late-add policy ([release](https://github.com/gneeek/tdf26/releases/tag/v1.4.15)).
- **v1.4.14** — Publish better: segment 9 ([release](https://github.com/gneeek/tdf26/releases/tag/v1.4.14)) — Segment 9 published Sun 2026-05-03 (descent from the Beynat plateau into the Corrèze valley toward Tulle). First publication after publish.sh push fix lands.
- **v1.4.13** — Reader improvements and segment 9 prep ([release](https://github.com/gneeek/tdf26/releases/tag/v1.4.13)) — Sat 2026-05-02. In-page lightbox for entry images replaces external-tab behaviour.
- **v1.4.12** — Release ceremony foundation and publish-day pain fix ([release](https://github.com/gneeek/tdf26/releases/tag/v1.4.12) | [retro](https://github.com/gneeek/tdf26/wiki/Retro-v1.4.12-v1.4.16)) — Fri 2026-05-01 intervention release between segs 8 and 9. Fixed publish.sh step-9 push-back failure; added a new step 10 that creates the GitHub Release as part of publish ceremony.
- **v1.4.11** — Security and bug-class cleanup ([release](https://github.com/gneeek/tdf26/releases/tag/v1.4.11)) — Tagged 2026-04-30 alongside the segment 8 publish-day window. CodeQL alerts cleared; two parallel-source-of-truth bug classes closed.
- **v1.4.10** — Publish better: segment 8 with three-parallel-strands experiment ([release](https://github.com/gneeek/tdf26/releases/tag/v1.4.10) | [closure retro](https://github.com/gneeek/tdf26/wiki/Retro-v1.4.10-closure)) — Segment 8 (Côte de Miel) published 2026-04-30. First release organised as three parallel strands of Claude work.
- **v1.4.9** — Segment 7 publication: The road through Beynat ([release](https://github.com/gneeek/tdf26/releases/tag/v1.4.9) | [retro](https://github.com/gneeek/tdf26/wiki/Retro-v1.4.9)) — Sun 2026-04-26. First retro under formal `/retro` skill enforcement; pair-writing disclosure footer introduced.
- **v1.4.8** — Segment data correctness audit ([release](https://github.com/gneeek/tdf26/releases/tag/v1.4.8) | [retro](https://github.com/gneeek/tdf26/wiki/Retro-v1.4.8)) — End-to-end verification of every town, climb, and attraction in `data/segments.json` against the master GPX.
- **v1.4.7** — Protecting the incoming publisher ([release](https://github.com/gneeek/tdf26/releases/tag/v1.4.7) | [retro](https://github.com/gneeek/tdf26/wiki/Retro-v1.4.6-v1.4.7)) — Intervention release before second publisher's onboarding window opened.
- **v1.4.6** — Publish better: segment 6 ([release](https://github.com/gneeek/tdf26/releases/tag/v1.4.6) | [retro](https://github.com/gneeek/tdf26/wiki/Retro-v1.4.6-v1.4.7)) — Segment 6 published 2026-04-22. Second release under the publish-better-each-time principle.
- **v1.4.5** — Publish better: segment 5 with reader and dev improvements ([release](https://github.com/gneeek/tdf26/releases/tag/v1.4.5) | [retro](https://github.com/gneeek/tdf26/wiki/Retro-v1.4.5)) — Segment 5 published 2026-04-19. First full execution of "publish better each time" shape.
- **v1.4.2** — Correct Collonges ([release](https://github.com/gneeek/tdf26/releases/tag/v1.4.2) | [retro](https://github.com/gneeek/tdf26/wiki/Retro-v1.4.2)) — Collonges-la-Rouge positioning, display, and narrative corrections.
- **v1.4.1** — Capturing process momentum ([release](https://github.com/gneeek/tdf26/releases/tag/v1.4.1) | [retro](https://github.com/gneeek/tdf26/wiki/Retro-v1.4.1)).
- **v1.4.0** — Keeping the reader commitment - segment 3 ([release](https://github.com/gneeek/tdf26/releases/tag/v1.4.0) | [retro](https://github.com/gneeek/tdf26/wiki/Retro-v1.4.0)).
- **v1.3.5** — Unfold v1 ([release](https://github.com/gneeek/tdf26/releases/tag/v1.3.5) | [retro](https://github.com/gneeek/tdf26/wiki/Retro-v1.3.5) | [site](https://gneeek.github.io/unfold) | [source](https://github.com/gneeek/unfold)) — First version of the portable practices companion site.
- **v1.3.4** — Segment 2 content, gradient fix, dataCutoff bug fix, CI draft check fix ([release](https://github.com/gneeek/tdf26/releases/tag/v1.3.4) | [retro](https://github.com/gneeek/tdf26/wiki/Retro-v1.3.1-v1.3.4)).
- **v1.3.3** — Snapshot consistency ([release](https://github.com/gneeek/tdf26/releases/tag/v1.3.3)).
- **v1.3.2** — Content licensing ([release](https://github.com/gneeek/tdf26/releases/tag/v1.3.2)).
- **v1.3.1** — Maintenance ([release](https://github.com/gneeek/tdf26/releases/tag/v1.3.1)).
- **v1.3.0** — Publisher experience ([release](https://github.com/gneeek/tdf26/releases/tag/v1.3.0) | [retro](https://github.com/gneeek/tdf26/wiki/Retro-v1.3.0)).
- **v1.2.0** — Reader experience ([release](https://github.com/gneeek/tdf26/releases/tag/v1.2.0) | [retro](https://github.com/gneeek/tdf26/wiki/Retro-v1.2.0)).
- **v1.1.0-v1.1.1** — Post-launch polish ([release](https://github.com/gneeek/tdf26/releases/tag/v1.1.0) | [retro](https://github.com/gneeek/tdf26/wiki/Retro-v1.1.0-v1.1.1)).
- **v1.0.0** — First public release ([release](https://github.com/gneeek/tdf26/releases/tag/v1.0.0) | [retro](https://github.com/gneeek/tdf26/wiki/Retro-v1.0.0-rc)).
- **v0.9.0** and earlier — see [release history](https://github.com/gneeek/tdf26/releases).
