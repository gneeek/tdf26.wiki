# Retro v1.4.12 - v1.4.16 - Publish-pipeline foundation, seg 9 ship, and a same-day chore release

Run 2026-05-03 evening, covering the elapsed window since the [v1.4.10 closure retro](https://github.com/gneeek/tdf26/wiki/Retro-v1.4.10-closure) on 2026-05-01. Five tags shipped: v1.4.12 (publish-pipeline foundation), v1.4.14 (segment 9 ship - the planned v1.4.13 work folded in here), v1.4.15 (seg 9 hotpatch), v1.4.16 (HistoricalContext chore). v1.4.13 was a planning-stage number that did not survive to a tag - v1.4.11 had pinned to the Apr 30 cleanup burst, forcing a renumber. The seg 10 first-draft session (PR #439, merged 19:53 UTC tonight) is out of scope - it ships at v1.4.17 next Wednesday and gets its own retro per the same-session-experiment rule. Carry-overs from the v1.4.11 strand-work bucket that the v1.4.10-closure retro did not fully sweep are absorbed here.

[v1.4.12 tag](https://github.com/gneeek/tdf26/releases/tag/v1.4.12) | [v1.4.14 tag](https://github.com/gneeek/tdf26/releases/tag/v1.4.14) | [v1.4.15 tag](https://github.com/gneeek/tdf26/releases/tag/v1.4.15) | [v1.4.16 tag](https://github.com/gneeek/tdf26/releases/tag/v1.4.16) | [Seg 9 entry](https://tour26.iamsosmrt.com/entries/09-descent-to-the-correze-valley/)

## What went well

- **publish.sh foundation arrived before its first load.** [#459](https://github.com/gneeek/tdf26/pull/459) (tag-and-create-release) and [#460](https://github.com/gneeek/tdf26/pull/460) (frontmatter-reconcile-via-PR, replacing the broken direct-push) both shipped 2026-05-01 evening, 36 hours before the seg 9 publish-day window opened. Exact opposite timing shape from v1.4.5 step 9, where the defence aged out before its first execution.

- **Seg 9 deployed clean and on schedule.** First publication where the corrected publish-pipeline ran end-to-end. Weather injected, rider-stats paragraph populated, attribution intact, footer present.

- **Reviewer-in-the-loop was the quality gate.** PR [#472](https://github.com/gneeek/tdf26/pull/472) went through three revisions in 30 minutes: v1 keyed Tulle TdF stages to `[9, 10]`; v2 caught the seg 9 anachronism (km 56-64 hadn't reached Tulle); v3 caught that L'Agglomérée wasn't Tour de France history at all. Two scope errors caught pre-merge by review, not by template.

- **Three same-day tags executed cleanly within ~75 minutes.** Publication (v1.4.14), publication patch (v1.4.15), chore touching data the next entry will use (v1.4.16). New pattern - the project had not previously fired three production tags on a single day. Each had its own deploy and own purpose; nothing collapsed into the next. Manual chore-deploy mechanism (build + tar+ssh + create-release.sh) bypassed publish.sh's content-only steps cleanly.

- **Audit-trail-as-PR-body, plus reader-UX small loop, plus first-use of cross-strand collision avoidance.** Seg 9 + 10 verification ([#470](https://github.com/gneeek/tdf26/pull/470)) committed each verified claim with source and outcome as the merge PR body, surviving planning-notes churn. Lightbox in-page replacement ([#464](https://github.com/gneeek/tdf26/pull/464)) and prev/next navigation ([#469](https://github.com/gneeek/tdf26/pull/469)) shipped a day apart, follow-up catching up to initial change inside one publication cycle. Carry-over from v1.4.11: file-region constraints in strand C's brief held across all three v1.4.11 strands - zero collisions.

## What was challenging

- **Multi-strand single-session burned the publisher on seg 9 prep.** Three strands ran sequentially in one Claude session in auto mode for the v1.4.13 reader-experience block. Code strands (lightbox, Commanderie coords) tolerated this fine; the content strand did not - publisher had no input on image picks, Street View removal, the "Allée du Barry-Bas" → "rue du Barry Bas" correction, or the Fromagerie aging-tunnel framing. Captured in `feedback_multi_strand_session_checkpoints.md`. The rule's failure mode is now named.

- **Pre-publish scrutiny missed the L'Agglomérée mention in seg 9 prose.** The prose mentioned L'Agglomérée as a forward hook to seg 10. PR #472's review then surfaced that L'Agglomérée wasn't Tour history at all. By the time that scope error landed, seg 9 had already published with the prose still in place. Removal happened in the ~1-hour window between publish.sh completing and the audience reading. The recovery was clean, but the catch should have been earlier.

- **Image-frontmatter format inconsistency surfaced as an emergency mid-publish.** Seg 9 v2 used YAML list format; segs 1-8 used inline JSON. `processing/validate_entries.py` only recognises inline JSON - it sees the YAML form as empty, prompts interactively, crashes any non-interactive `publish.sh` run. Required emergency conversion of three images on publish-day morning. The two valid forms diverged silently between drafts.

- **v1.4.13 milestone number did not survive to a tag.** Mid-planning discovery that v1.4.11 had already pinned to the Apr 30 cleanup burst forced renumbering: today's release-ceremony work became v1.4.12, the seg 9 prep block became v1.4.14, v1.4.13 was orphaned. Real publisher-side renumbering work caused by milestone-vs-tag drift.

- **Hotpatch v1.4.15 fired 12 minutes after v1.4.14.** Seg 9 publish ([#438](https://github.com/gneeek/tdf26/pull/438)) shipped without two things publish.sh should arguably have done: rider-stats paragraph and persistent weather injection. PR [#471](https://github.com/gneeek/tdf26/pull/471) added them and re-tagged. Small and clean, but the gap between "what publish.sh does" and "what a publication entry needs" is now visible as a trailing tag.

- **Dev-server content-index gap between branches.** After branch-switching the main worktree, the running `nuxt dev` did not re-index seg 9 markdown - Nuxt Content's SQLite missed the row despite the file being on disk. Recovery (kill dev, `rm .data/content/contents.sqlite*`, restart) is fast but only if you know it. Captured in `project_dev_server_content_index.md`.

## What we learned

- **Defences age toward their environment - and the fix is portable in time.** v1.4.5 step 9 was added under direct-push-to-main rules; v1.4.12 #460 corrects it for branch-protection rules. The fix landed *before* the next publish, not after. The corollary to the v1.4.10-closure observation: when the environment changes, the new defence can land before its first load. Light-tier unfold note candidate; do not file from inside this retro.

- **Same-day multi-tag ships are coherent if each tag earns its own purpose.** v1.4.16's pattern signal: when a chore touches data/components upcoming entries will use, ship it as its own deploy with its own tag rather than letting the next publication absorb it. Light-tier; promote on a second instance.

- **PR templates and test plans don't catch domain-correctness errors; reviewers do.** Three-revisions-in-30-minutes on a small data PR is the cheap evidence. Anachronism, mis-categorised events, retroactivity windows - all caught by the human in the loop, none by mechanical gates.

- **The content-change rule's soft window is an acceptable anti-pattern, not a feature.** The window exists, was correctly used, readers saw a clean entry. But invoking it means pre-publish scrutiny missed something - and that miss has plausible upstream causes worth watching: too much being attempted on publication day, or the publish process accumulating too many steps for any single pass to verify completely. Flag the pattern when it fires; the soft window is permission, not endorsement.

## What we lack

Three groups: convention-writing gaps, tooling gaps, and active carry-debt.

### Convention-writing gaps

- **Late-add and hotpatch policy (carried from v1.4.10-closure, now widened).** v1.4.10-closure flagged an absent ceiling for what may land between publish.sh start and tag. v1.4.15 produced a new shape - the late add was a *post-tag* hotpatch, not a pre-tag squeeze. Policy candidate must cover both. Same root question: which shape of "more work after publish.sh starts" is in-scope, and on what authority? Still unwritten.

- **Retro-scope convention (carried from v1.4.10-closure).** v1.4.10-closure adopted production-bounded scope ad-hoc; this retro adopted elapsed-period-since-last-retro scope ad-hoc. Three definitions still unresolved (tag-bounded / milestone-bounded / production-bounded). Two retros now using ad-hoc framing without writing it down.

### Tooling gaps

- **Image-frontmatter convention enforcement.** Pick one: inline JSON as project convention (cheapest), or patch `validate_entries.py` to handle YAML lists. Until decided, all seg 10+ entries should use inline JSON to avoid repeating the seg 9 publish-day surprise.

- **Worktree posture under-specified (carry-over from v1.4.11 strand-work bucket).** Three observed gaps fold together: (a) gitignored data file seeding for `npm run build`; (b) `npx nuxt prepare` for missing `.nuxt/tsconfig.json`; (c) per-worktree nuxt cache to prevent `.cache/nuxt/` cross-contamination. Plus dotfile inheritance: `.claude/settings.local.json` doesn't apply in sibling worktrees. Concrete proposal: `scripts/seed-worktree.sh`. Cost of repeated workarounds is now visible across three strands.

- **Slip-rate tally artifact (carried from v1.4.10-closure).** v1.4.10 was data point one; v1.4.12-v1.4.16 produced no slips. Two data points, still no artifact. A single wiki line would let a future retro answer "is the slip rate climbing?" without reconstruction.

- **Chore-deploy script wrapper.** v1.4.16's three-step manual recipe worked but is hand-typed. A thin `scripts/chore-release.sh` parallel to publish.sh for the chore-only case. Decide whether to script or accept the manual recipe.

### Active carry-debt

- **Data-layer stability, not another audit (supersedes earlier render-verification carry-debt framing).** Across v1.4.8, v1.4.9, v1.4.10-mid, v1.4.10-closure, and this retro, data verification work has recurred every release: the v1.4.8 audit closed seven priors; v1.4.10/.11 caught the CATEGORIZED_CLIMBS drift ([#422](https://github.com/gneeek/tdf26/issues/422)); this window included PR [#470](https://github.com/gneeek/tdf26/pull/470) seg 9+10 verification, PR [#463](https://github.com/gneeek/tdf26/pull/463) Commanderie coords correction, and the L'Agglomérée mis-keying caught in #472's three revisions. Time spent fixing data has been displacing improvement work for five retros. The gap isn't another audit pass — it is a regime that locks the data down so audits aren't routine. Schema-level integrity contracts, per-source-of-truth assertions where canonical relationships exist (the [#422](https://github.com/gneeek/tdf26/issues/422)/[#448](https://github.com/gneeek/tdf26/pull/448) pattern, lit up once and then not generalised), or pinning a segment as "verified, do not modify without re-audit." Decision-actionable for planning: how to break the per-segment audit loop *before* segs 11-16 verification — already on the next-planning surface — absorbs the next two release windows.
