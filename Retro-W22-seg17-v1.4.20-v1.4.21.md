# Retro W22-seg17 / v1.4.20 + v1.4.21 — The infra chapter closes; content takes the lead

Run 2026-06-02, covering the window since [Retro W21-seg15 + W22-seg16](https://github.com/gneeek/tdf26/wiki/Retro-W21-seg15-W22-seg16) on 2026-05-28. Scope: the [W22-seg17](https://github.com/gneeek/tdf26/releases/tag/W22-seg17) publication (2026-06-01), segs 18/19 drafted behind it, and the multi-strand blitz that drained [v1.4.20](https://github.com/gneeek/tdf26/milestone/53) and [v1.4.21](https://github.com/gneeek/tdf26/milestone/54). This retro marks the project's second-half pivot: infrastructure reaches good-enough, and reader experience becomes the paramount, near-sole, concern.

[Seg 17 entry](https://tour26.iamsosmrt.com/entries/17-the-closing-of-the-land/) | [v1.4.20 milestone](https://github.com/gneeek/tdf26/milestone/53) | [v1.4.21 milestone](https://github.com/gneeek/tdf26/milestone/54)

## What went well

- **The content runway for the whole back half is now built.** Research dossiers are complete for every remaining entry (segs 20-22, 23-27); seg 17 published on cadence; segs 18/19 drafted and merged ahead — two entries clear of minimum schedule. The back half can be spent on quality, not catch-up.

- **The infrastructure chapter reached good-enough and closed.** Two milestones drained in two days — the publish-pipeline gates ([#617](https://github.com/gneeek/tdf26/issues/617)/[#618](https://github.com/gneeek/tdf26/issues/618)/[#619](https://github.com/gneeek/tdf26/issues/619)), shell-test harness ([#508](https://github.com/gneeek/tdf26/issues/508)), render-check ([#322](https://github.com/gneeek/tdf26/issues/322)), release automation ([#480](https://github.com/gneeek/tdf26/issues/480)/[#521](https://github.com/gneeek/tdf26/issues/521)) — clearing the carry stack the prior retro warned was growing. The retro→planning→blitz loop closed at scale.

- **The last big reader-facing infra debt was paid.** Climb-data corrections that sat invisible in the data layer for five retros finally reached the homepage cards ([#517](https://github.com/gneeek/tdf26/issues/517)/[#588](https://github.com/gneeek/tdf26/issues/588)/[#486](https://github.com/gneeek/tdf26/issues/486), PR [#654](https://github.com/gneeek/tdf26/pull/654)), with drift assertions to keep them there. The source-of-truth detector is now load-bearing across four instances.

## What was challenging

- **Brief-content-as-carryforward fired in nearly every strand — now a standing expectation.** Segs 20-22, 23-27, the gate strand, the spine, geometry-drift, and release-ceremony each carried a brief error corrected against source. This matters going into the content half: the same briefs now feed drafting, so source-auditing at brief-write time stops being optional.

- **Written norms drifted from strand reality.** Strands-ship-as-one-PR became de facto against "one PR per issue"; seg 18's draft merged before publisher review; two design forks were auto-decided on a milestone spine. Each was reasonable in the moment; none is reconciled with the written process.

- **The publisher-named process frictions are real but consciously lower priority now.** Strand sizing is illegible from the brief ([#326](https://github.com/gneeek/tdf26/issues/326) was ~2.5× its scope) and approval toil doesn't track risk — both worth a light planning fix, neither worth deep infra investment as the emphasis shifts to content.

## What we learned

- **The project has crossed from building the machine to running it.** Infrastructure is good-enough, if not perfect; further infra ideas can be retired rather than carried. From here, what compounds is content quality and the reader experience it produces — every other lens is now in service of that one.

- **There will be no second publisher, and that resolves a long-running urgency.** Second-publisher onboarding did not prove practical; the publishing experience now serves exactly one person and, through them, the reader. The publisher-experience work done earlier was not wasted — it lands as single-operator ergonomics, not onboarding.

- **Verify the brief against source at every layer — and it matters more now.** Briefs were wrong about facts, file-ownership, fix-shape, interface, and their own premise this cycle. As briefs shift from infra work to feeding entry drafts, an unverified brief becomes a reader-facing error, not just a rework cost.

- **Unfold candidates — flagged for planning, not actioned here.** Three observations this cycle look portable beyond tdf26: the build→deliver pivot and the retro→planning→drain loop that preceded it; brief-as-scaffolding (verify at every layer, above); and append-and-flag for prose-bearing generated docs. Per the ownership split, whether any of these is pushed to unfold is Piers's call at planning — the retro only surfaces them; all sit at light tier pending a second, non-tdf26 instance.

## What we lack

- **A content-craft toolkit, which is now the live gap.** The cross-entry pattern-grep ritual, a promises-inherited brief-template section, a house word-length default (entries run 1,500-1,800 against a stale 800-1,200 brief floor), and voice-checkpoint prep are the things that make entries better — and they have carried unaddressed since v1.4.19 while infra got the attention. This is the stack planning should pick up next.

- **An explicit reader-experience pass.** With content paramount, the project still has no dedicated reader-facing review lens — closest is per-entry pre-publish scrutiny. The back half wants a standing "how does this read" check, distinct from validators and data audits.

- **A planning disposition that formally retires infra and closes the open threads.** The infra lacks (strand-brief overload, a data-correctness milestone, successor-tracker hygiene) are good-enough to close, not carry — a one-time planning sweep. Two real blockers remain to actually close v1.4.20: [#326](https://github.com/gneeek/tdf26/issues/326) needs a milestone-or-ship decision, and [#339](https://github.com/gneeek/tdf26/issues/339) (the `/release` skill) needs a proving run.

---

## Slip-rate tally row

| Retro | Date | New items carried | Items carried >1 retro | Items cleared at next planning |
|---|---|---|---|---|
| W22-seg17 / v1.4.20 + v1.4.21 | 2026-06-02 | 3 (content-craft toolkit, reader-experience pass, infra-retirement disposition) | content-craft toolkit (cross-entry grep / promises-inherited / word-length / voice-prep — carried since v1.4.19) | _to update at next planning_ |
