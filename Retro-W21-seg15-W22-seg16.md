# Retro W21-seg15 + W22-seg16 — Suc au May to the Long Exhale

Run 2026-05-28, covering the window since [Retro v1.4.19](https://github.com/gneeek/tdf26/wiki/Retro-v1.4.19) on 2026-05-22. Scope: two publication cycles — [W21-seg15](https://github.com/gneeek/tdf26/releases/tag/W21-seg15) on 2026-05-24 and [W22-seg16](https://github.com/gneeek/tdf26/releases/tag/W22-seg16) on 2026-05-28 — plus the 2026-05-24 strand blitz that ran eight strands across one day and closed the [v1.4.19 milestone](https://github.com/gneeek/tdf26/milestone/52) (23/23 issues).

[Seg 15 entry](https://tour26.iamsosmrt.com/entries/15-suc-au-may-the-fierce-one/) | [Seg 16 entry](https://tour26.iamsosmrt.com/entries/16-descent-from-the-monedieres/)

## What went well

- **Seg 15 landed as the seg 14 essay's payoff, with three sibling PRs merged in one session.** PR [#608](https://github.com/gneeek/tdf26/pull/608) (draft) shipped alongside PR [#606](https://github.com/gneeek/tdf26/pull/606) (HistoricalContext rendering, closes [#599](https://github.com/gneeek/tdf26/issues/599)) and PR [#607](https://github.com/gneeek/tdf26/pull/607) (card-link refinements + em-dash sweep). TLS-essay continuity composed with seg 14's texture rather than breaking register; the summit beat read as arc payoff. The interpolated-PR pattern from `feedback_interpolated_pr_pattern.md` scaled to three concurrent siblings off main, sequenced by dependency, mirrored into the seg-15 worktree for one-URL preview — durable under publisher pressure to "merge all the work in this session."

- **The climb-summit-km assertion landed and surfaced a sixth, previously-unnamed instance.** PR [#594](https://github.com/gneeek/tdf26/pull/594) closes [#518](https://github.com/gneeek/tdf26/issues/518) with the per-source-of-truth check `feedback_parallel_source_of_truth_detector.md` has carried five retros running. Fires red on Puy de Lachaud ([#590](https://github.com/gneeek/tdf26/issues/590)), Côte de la Croix de Pey ([#591](https://github.com/gneeek/tdf26/issues/591)), and Côte de Lagleygeolle ([#589](https://github.com/gneeek/tdf26/issues/589) — never flagged in any prior retro). Assertion catches what human survey missed, the first time it ran across all spanning climbs uniformly.

- **The 2026-05-24 strand blitz closed eight strands and the v1.4.19 milestone in one day.** Implementation (#513, #518, #535), data correction (#564, #586), content research (#527, segs-17-19 dossier), plus an eight-PR dependabot sweep. The volume itself is the finding: an eight-strand day was tractable because each strand was pre-scoped and orchestrator-paced, no spawned sub-agents — the harness-instability findings from v1.4.19 had already shaped the spawn discipline.

- **27-segment re-split landed mid-seg-15-drafting and was caught by rebase-before-commit.** Collonges-la-Rouge moved from seg 4 (km_end 28) to seg 3 (km_end 22), invalidating seg 15's prose callback to "eleven segments back at kilometre twenty-eight." The miss surfaced at `git fetch origin main` and was fixed inline before commit. `feedback_shared_tree_branch_verification.md` extended from branch-state to commit-state.

- **Run-in schedule reshuffle recorded as a load-bearing decision per `feedback_session_close_decision_persistence.md`.** Seg 26 stays 2026-07-01 (Canada Day); a Tour-history special targets 2026-07-02; seg 27 moves 2026-07-09 → 2026-07-03 (PR [#616](https://github.com/gneeek/tdf26/pull/616)). The walkers' arithmetic (185 km at 2 km/day cap from 2026-04-01 finishes 2026-07-02) is the anchor. Decision crossed session boundaries; the persistence ritual fired correctly via the planning notes' schedule decisions section.

## What was challenging

- **Seg 16 publish became a two-pass publish because the draft-flip step has no owner.** `publish.sh --segment 16` ran clean, but `nuxt generate` filtered the still-`draft: true` entry; production returned 404 until PR [#614](https://github.com/gneeek/tdf26/pull/614) (reconciliation) + PR [#615](https://github.com/gneeek/tdf26/pull/615) (finalize) + manual rebuild + tar-pipe redeploy landed. Two downstream gotchas compounded: `weather.py --entry current` resolved to seg 15 (silently rewriting seg 15's weather on disk; discarded before commit), and `gh pr merge --squash` aborted on already-merged PR — the same exit as seg 15's publish, second consecutive instance. Five extra steps over canonical flow; the seg-16-publish handoff document had the wrong information about whose responsibility the draft-flip is.

- **Seg 16 drafting strand was held and reset because the brief carried two corridor-wide misattributions.** Brief named Lestards as seg 16's central anchor (Lestards is seg 19, corrected in PR [#552](https://github.com/gneeek/tdf26/pull/552)) and Treignac as seg 17's town (Treignac is seg 18). The strand surfaced both at strand-start verification and closed out cleanly to issue [#596](https://github.com/gneeek/tdf26/issues/596). The dossier had explicitly hedged on Lestards; the brief converted the hedge into stated fact.

- **Brief-content-as-carryforward fired three times across the blitz.** Seg 16 brief's Lestards/Treignac (above); #513 brief's polka-dot scale was wrong (project uses a custom 4-position rider scale, not the official polka-dot), and #513's own issue body misquoted Tourisme Corrèze's category; #518 brief's window framing was structurally wrong for the terrain. One memory operating as designed, but brief authors are not running source audits at brief-write time.

- **StageDetails.vue carries a hand-coded `CLIMB_DETAILS` lookup that disagrees with `data/competition/points-config.json` on every climb's gradient.** Fifth instance of "data fix invisible to readers because parallel rendering source exists" — surfaced when seg 15's page still displayed "7.7%" for Suc au May after PR [#592](https://github.com/gneeek/tdf26/pull/592) closed the data layer. Filed as [#588](https://github.com/gneeek/tdf26/issues/588). Undermines the value of data-correctness strands generally.

- **Strand-spawn-too-eager fired: seg 16 strand spawned while seg 15 worktree had zero commits.** The brief named "after seg 15 has merged" as a prerequisite; the spawning step checked "seg 15 strand exists" rather than "seg 15 PR is merged." Recovery was clean (close-out, no work lost), but the gating belongs at the planning layer, not strand-execution where the only outcomes are wait or close.

## What we learned

- **Reader-facing-prose-as-verification-pass is a verification mode separate from dossier-writing.** Three precision-tightenings landed during the tour-history corridor expansion's writing pass (PR [#601](https://github.com/gneeek/tdf26/pull/601) — Thévenet 1972 vs the 1973 stage, Festina expulsion timing, Arvis Piziks identity). None were dossier errors; they were specificity demands the dossier's "scan the candidate set" mode does not produce. Research catches general candidates; reader-facing prose catches specific claims. **Unfold-worthy note candidate (light tier): both passes are required for any sequential-publication context, not just tdf26.**

- **By-hand diagnostic before writing an assertion catches design blind spots that brief-writing alone misses.** The #518 strand's brief pseudocode used a narrow asymmetric window; the agent's first AskUserQuestion presented symmetric ±length_km as the recommended option. A ~5-minute throwaway script against current data showed both as structurally wrong (climbs sit 5-20 km apart with length_km up to 7 km; symmetric windows cross adjacent terrain). Final design was asymmetric upper-pad of 1.5 km, surfaced only because the diagnostic forced concrete numbers. `feedback_assertion_bug_class.md` was the operative memory.

- **Duplication-audit pass at session close found ~250 words of slack on seg 15 without touching body prose.** Jouvenel + Colette + Maison de la Sirène triple-cited across prose, footnote, and Sources; Ségurel 600k copies repeated; Chaumeil commune fundamentals stated twice. One dedicated audit pass between revisions and Sources/disclosure caught the lot. Worth codifying as a strand-brief template §5 checkpoint.

- **AskUserQuestion option-rejection is a signal about checkpoint design, not publisher arbitrariness.** The entry-thumbnails visual-review checkpoint was rejected with "user wants to clarify"; the publisher's clarification (carnyx override for seg 11, drop archive density) was a combined override+layout call that fit no prepared option. When an option set fails to admit the publisher's actual answer, the options were too binary — re-fire with a different shape rather than asking what to clarify.

- **Block-research dossier shape is stable at three instances and ready for template promotion.** Segs 11-13 (#501), segs 14-16 (#565), segs 17-19 (#600) — same shape each time: cross-segment threads at top, per-segment sections, sources, carryforwards, open questions. The dossier-as-issue-source pipeline is two instances clean (#564 → PR #585; #586 → PR #605); segs 17-19 has four more dossier-flagged candidates pending issue filing.

## What we lack

- **A pre-flight check in publish.sh that aborts when the target entry is still `draft: true`.** Seg 16's root cause. Cheapest-with-most-leverage: one-line frontmatter read at the top of publish.sh. Right end-state: publish.sh learns to flip the draft itself (with `--segment N` it already knows which entry). The planning notes' "Schedule decisions parked" section names this.

- **`gh pr merge --squash` idempotency in publish.sh, after two consecutive failure instances.** Check PR state via `gh pr view --json state` before invoking merge; skip the merge + branch-delete calls if already MERGED. Five-line guard. Carrying through a third publish costs one more manual recovery. v1.4.20 must-have.

- **`weather.py` needs `--entry $SEGMENT` from publish.sh, not `--entry current`.** Targeting "most recently published" silently rewrites prior weather on a two-pass publish. One-line argv change.

- **A resolution for `StageDetails.vue` vs `points-config.json` parallel rendering sources** ([#588](https://github.com/gneeek/tdf26/issues/588)). Two paths: (a) replace the hand-coded lookup with a points-config import, or (b) generate `CLIMB_DETAILS` at build time. Cost of not deciding is every data-fix strand carrying an asterisk.

- **Issue filings for the segs 17-19 dossier candidates.** Pont de la Tourmente naming; Treignac PBVF status historical (lost 2008, currently Petite Cité de Caractère); Sprint - Bugeat 16 km mismatch; historical-tdf.json's 2017 TdL Stage 3 cross-keying. The dossier-as-issue-source pipeline needs these to fire to close the loop.

- **The Tour-history reader surface ([#502](https://github.com/gneeek/tdf26/issues/502)), now load-bearing rather than backlog.** PR #601 expanded `data/historical-tdf.json` from 14 to 33 entries; the consumer page is still the work. Seg 16's closing line ("an essay of its own, nearer the start of the race") and the 2026-07-02 special-publication slot make this v1.4.20-must-have, not v1.4.20-candidate.

- **Seven items carry forward from Retro v1.4.19 without movement** (next planning hasn't fired): cross-entry pattern grep ritual, promises-inherited brief-template section, pre-publish environment check, data-file schema-convention headers, attractions.json dead-URL audit (Musée Chirac FR Wikipedia 404 is one instance — could be wider), audit-script clustering check, review-strand template variant. None re-fired this cycle. The slip-rate signal is that the carry stack is growing because planning cadence hasn't kept pace with retro cadence — three retros in seven days against one planning session 2026-05-12.

---
