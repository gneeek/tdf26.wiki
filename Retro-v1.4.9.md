# v1.4.9 - Segment 7 publication

Retrospective run 2026-04-27, covering 2026-04-25 (v1.4.8 retro completion) through 2026-04-27 (v1.4.8 and v1.4.9 release housekeeping completed). v1.4.9 was framed retroactively around the segment 7 ship after the publisher noticed v1.4.8 had been retro'd but never tagged. Second qualifying use of the `/retro` skill; portability counter advances from 1 to 2 and meets the two-use threshold.

[v1.4.9 milestone](https://github.com/gneeek/tdf26/milestone/44) | [v1.4.9 tag](https://github.com/gneeek/tdf26/releases/tag/v1.4.9) | [v1.4.8 tag](https://github.com/gneeek/tdf26/releases/tag/v1.4.8) | [Issue #423](https://github.com/gneeek/tdf26/issues/423) | [PR #424](https://github.com/gneeek/tdf26/pull/424)

## What went well

- **Segment 7 shipped on cadence.** The road through Beynat published Sun 2026-04-26 in the saintsbury-modern register, the third consecutive segment to ship on its scheduled day. The new pair-writing disclosure footer landed alongside the prose, no scramble.

- **Music-threads ledger captured during seg 7 research.** Brassens / Maugein / bourrée findings landed in `project_next_planning_notes.md` with explicit "best segment home" pointers (seg 10 for Maugein, seg 14 or 15 for the bourrée). Lookup cost amortises over future segments instead of being re-paid per segment.

- **v1.4.8 scope discrepancy caught before a bad tag landed.** Publisher recall had v1.4.8 ending at #413; the published retro and planning-notes both named #421 as the last in-scope PR. Cross-checking the canonical written record corrected the tag to ea125da before the wrong tag stayed.

- **Voice pass on this retro is the loop working.** v1.4.8's *What we lack* identified the no-Piers/Tully gap; v1.4.9 closed it on the next instance, on publisher request. Evidence the retro-to-next-retro pipe carries when pulled.

- **Three queued unfold candidates filed at retro time.** The `/retro` skill's portability counter hit the two-use threshold (v1.4.8 first use, v1.4.9 second), and three heavy-tier note candidates landed on `gneeek/unfold`: the four-section + lack-enforcement pattern ([unfold#32](https://github.com/gneeek/unfold/issues/32)), retro-is-reflection-not-closure ([unfold#33](https://github.com/gneeek/unfold/issues/33)), and pair-writing disclosure terminology ([unfold#34](https://github.com/gneeek/unfold/issues/34)). The terminology issue had been queued since 2026-04-26 awaiting publisher confirmation; landed today.

## What was challenging

- **Release housekeeping lagged the work by two days.** v1.4.8 retro completed 2026-04-25; tag and milestone close did not happen until 2026-04-27. Segment 7 shipped against an open milestone with no preceding tag, leaving the v1.4.8/v1.4.9 boundary undefined until the publisher noticed today. The implicit "retro = release closure" assumption did not hold.

- **Wrong commit chosen on the first v1.4.8 tag attempt.** Claude tagged at HEAD (the segment 7 merge), which would have placed segment-7 work inside v1.4.8. Caught and corrected, but required deleting and re-pushing a tag already on the remote. Confirming against the published retro before the first push would have prevented the round-trip.

- **Roadmap drift across five releases is a publisher-onboarding defect.** `Roadmap.md` has not been updated through v1.4.5–v1.4.9. With a second publisher joining after April 14, the roadmap is one of the documents they consult first; it has been silently misleading. Severity is onboarding-relevant, not bookkeeping.

- **Carryforward items from v1.4.8 retro remain unaddressed.** Coverage manifest, voice-invocation in `/retro`, parallel-source-of-truth detector, end-to-end render verification, backlog culling. None landed because v1.4.9 was not a scoped planning release. The retro-exit-to-planning pipe assumed a planning session that has not happened.

## What we learned

- **A retro is reflection, not closure; closure is a separate ritual that needs its own trigger.** The v1.4.8 → v1.4.9 gap exposed the unstated assumption that a retro happening implies the release is formally closed. Same shape as the v1.4.7 declare-vs-enforce finding, applied to ritual sequence: "after retro" gets read as "after release" because nothing enforces the separation. Filed as heavy-tier unfold note candidate ([unfold#33](https://github.com/gneeek/unfold/issues/33)).

- **Publication ships are release units, and retroactive milestone framing is fine.** Pre-scoping each segment ship would be overhead; segment publication is itself the release. The flaw is not retroactive scoping, it is that the closure ritual does not fire when retroactive scoping is the mode. **Light-tier unfold observation**: not every release has to be a code-feature unit. Promote when a non-tdf26 instance lands.

- **Before acting on a recalled fact about project state, verify against the canonical written record.** Three artifacts held v1.4.8's canonical scope: the published retro, the planning-notes line, the closed milestone's issue list. Cross-checking caught the publisher's misrecollection. The portable mechanism — agent surfacing a discrepancy between recall and the project's own records — sits alongside v1.4.8's verify-then-mutate-with-scope-first as a sibling rule.

- **Pair-writing disclosure is now an artifact under review, not a settled decision.** Seg 7 shipped with the footer; provisional terminology ("pair-written," "voice register") is in the wild. From here, the content-change rule makes it forward-only. The terminology survives or is revised through unfold review (see [unfold#34](https://github.com/gneeek/unfold/issues/34)), not in tdf26.

- **Cultural-thread research compounds across segments.** The seg 7 music research surfaced findings whose best home is later segments. The light-tier ledger in planning notes is the right first move; format question (planning-notes prose vs. `data/cultural-threads.json` vs. wiki page) parks until a third instance or until lookup cost bites. **Light-tier unfold watch-item**: in-project ledger as the answer to "we keep re-discovering the same kind of thing per-segment."

## What we lack

- **A full-lifecycle release checklist with conditional branching.** Single artifact, branches by release type: publication-only, code-only, combined. Not a separate close checklist — humans and the incoming publisher read a release as one cycle. v1.4.5–v1.4.9 give five worked examples; first pass should be cheap and iterated over the next couple of releases. Link from `How-We-Work`.

- **An up-to-date roadmap, swept urgently.** Five releases of silent drift, second publisher arriving. First agenda item of the next planning session.

- **A merge-through pass on the Dependabot queue, and a recurring routine for it.** 7 open PRs (100% of the open PR queue), all opened 2026-04-24 in a single wave, none merged in three days. 10 closed in the prior 30 days. The wave-and-queue pattern means dependency updates land batched and stall batched. Merge-through at planning, plus a decision on whether to schedule the routine on a recurring cadence.

- **Voice invocation in the `/retro` skill.** This draft was produced without engaging Piers and Tully until the publisher requested it. Same gap as v1.4.8; remained because v1.4.8's carryforward did not land. Add a step to `SKILL.md` between draft and publisher review that requires Piers/Tully engagement, or an explicit "skipped because X" record.

- **Carryforward from v1.4.8 still unlanded.** Coverage manifest, parallel-source-of-truth detector, end-to-end render verification, backlog culling at planning, #422 `CATEGORIZED_CLIMBS` dedup. Remain in `project_next_planning_notes.md` as first-call agenda items.
