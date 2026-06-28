# Retro W23-seg18 → W26-seg24 — Run-mode, and the runway it quietly spent

Run 2026-06-28, covering the window since [Retro W22-seg17 / v1.4.20 + v1.4.21](https://github.com/gneeek/tdf26/wiki/Retro-W22-seg17-v1.4.20-v1.4.21) on 2026-06-02. Scope: the publishing run **segs 18–24** ([W23-seg18](https://github.com/gneeek/tdf26/releases/tag/W23-seg18) → [W26-seg24](https://github.com/gneeek/tdf26/releases/tag/W26-seg24), 2026-06-03 → 2026-06-27). No development milestone this window — the infra chapter closed last cycle; the only code change was a routine Dependabot maintenance sweep. No planning session ran in the window. This is the first full cycle lived entirely in run-mode, and the publisher asked it to do double duty: reflect on the last few publication cycles, and surface what is portable to other agent-based development projects.

[Production site](https://tour26.iamsosmrt.com/) | [W26-seg24](https://github.com/gneeek/tdf26/releases/tag/W26-seg24)

## What went well

- **The machine ran on momentum — no planning session, no infra work, six segments out.** Segs 18–24 published across four weeks with no planning session since the last retro and no development beyond a Dependabot bump. The build→run pivot the last retro called is real: run-mode is genuinely self-sustaining for the operator, which is exactly what a mostly-finished project wants. *(Unfold harvest candidate.)*

- **The content rituals held without ever being turned into tooling.** The cross-entry fact-dup audit, discuss-before-draft checkpoints, voice selection, and publisher-led media curation ran reliably on every segment — the "content-craft toolkit" the last retro flagged as missing never got built, yet the discipline carried by habit. The seg-20-21 memorial entry is the proof: discuss-before-draft plus publisher media curation kept a morally sensitive entry on the publisher's terms without stalling.

- **A genuine UX win fell out of a tooling failure.** The fullscreen-TUI mouse-capture blocked the publisher from copying coordinates out of the terminal; pivoting to clickable Google Maps viewpoint links was strongly preferred and is now standing practice. "Hand the human clickable links, not copy-me text" generalizes well past Street View. *(Unfold harvest candidate.)*

## What was challenging

- **The drafting runway the last retro celebrated was consumed and never rebuilt — though "runway" may be the wrong lens.** On 2026-06-02 we were "two entries clear… the back half can be spent on quality, not catch-up." The run went the other way: a catch-up double (segs 20–21), late publishes (seg 23 deployed in W26 against its W25 slot; seg 24 on a Saturday), and segs 25/26/27 now undrafted stubs with seg 25 due today. This is not a discipline slip; it is the arithmetic of one publisher drafting to house length (1,500–1,875 words) with research, media, and voice on every entry, at twice-weekly cadence — the buffer was always going to be spent. And with weather and rider stats injected at publish time, just-in-time drafting may even be the right default, so the honest test is not "was there a buffer" but "did anything ship late or thin": some did. The sharper worry is *where* the buffer ran out — the entries with the least runway left (seg 25 Meymac, with the 1944 memory and the saintsbury voice; seg 27, the finish-line arc) are the highest-craft entries of the whole project.

- **Every publish hit the same operator footguns and hand-worked around each one.** `dataCutoff` defaulting to today under no-TTY (cost a seg-18 correction), manual `snapshot-NN` tracking (a follow-up PR every single publish), `--segment` auto-detect returning N−1, and catch-up snapshot truncation. Each was survivable; none was fixed; each recurred across the run.

- **The publish action was repeatedly under-described to the publisher.** The plan was framed as "weather + rider stats + snapshot" while `publish.sh` Step 10 also cuts a public git tag and GitHub Release — the outward-facing step went unmentioned when seeking approval. A publish is more consequential than the framing implied. A publish was also briefly mis-verified as *failed* by reading a still-flushing log plus a wrapper that swallowed the exit code, when authoritative state (release exists, prod 200) said otherwise.

## What we learned

- **Run-mode is self-sustaining for the operator but draws the runway down invisibly.** The pipeline never broke; the *lead time* did. Each just-in-time draft quietly spent the buffer until there was none, and nothing in the loop surfaced that erosion. The distilled, portable form: the failure mode of a working automation is buffer depletion, not breakage — and buffer depletion is silent by default. *(Unfold harvest candidate.)*

- **Recurring operator toil is a budget signal — and near a project's end the signal flips meaning.** Four publishes hitting the same footguns is precisely the carry-debt-reading signal to fix the tool. But with three segments left, the fix may now cost more than the remaining toil. The honest move is to *decide* fix-or-accept, not keep reflexively working around.

- **In a mostly-automated project, all the remaining friction lives at the human/agent seam.** The clickable-links win, the session-recovery gap, the under-described publish action, the log-based mis-verification — none are pipeline internals; all are the seam between operator and agent. Once the machine works, that seam is where the work is. *(Unfold harvest candidate.)*

## What we lack

- **A plan to land the ending well — not just wind it down.** Segs 25/26/27, the July-2 tour-history special ([#502](https://github.com/gneeek/tdf26/issues/502), parked in v1.5.0), and the actual stage on July 12 are still ahead, and the three remaining entries are the project's hardest: Meymac's sensitive history, and the finish-line arc that closes threads planted as far back as seg 6. "Almost over" is currently implicit. What's missing is an explicit endgame that treats the close as a craft target (land the arc, give the finish its due) *and* settles the admin (final retro, archive/handoff, what outlives the finish line). This is the central high-level gap given the project's stage.

- **One harvest of the portable learnings before the project closes — the live answer to the value-2 question.** The agent-development findings tagged *Unfold harvest candidate* above are: the build→run pivot; buffer-depletion as the silent failure mode of working automation; the human/agent seam as the residual work once the machine runs; clickable-links-not-copy-text; brief-as-scaffolding (already promoted); and the **retro-seed-to-next-retro mechanism itself** — one-shot memory seeds that guarantee a session's learnings reach the next reflection, which is the most reusable practice here. All stay **light tier, pending a second non-tdf26 instance** — and with tdf26 ending, that instance won't come from here, so the "wait" rule has become a deadline risk. Smallest action, Piers's call per the ownership split: a single "Note candidate" issue on unfold collecting these, filed before the project closes. The retro only surfaces it.

- **A deliberate fix-or-accept ruling on the publish footguns, and a drafting-runway signal.** The footguns have been carried, not decided; the right artifact now is a one-line ruling each (fix / accept-and-document), not another carry. And nothing in the loop warned that lead time had hit zero — even a trivial "next undrafted entry vs next publishDate" check would have flagged the seg-25-stub-due-today situation cycles earlier.

- **The reader-experience pass, still unbuilt** (carried from the last two retros; [#483](https://github.com/gneeek/tdf26/issues/483) tracks the instrumentation half). With the finish line near this is now likely a won't-build — but that deserves a stated decision, not a silent lapse.

---

## Slip-rate tally row

| Retro | Date | New items carried | Items carried >1 retro | Items cleared at next planning |
|---|---|---|---|---|
| W23-seg18 → W26-seg24 | 2026-06-28 | 3 (land-the-ending disposition, portability harvest before close, publish-footgun fix-or-accept + drafting-runway signal) | reader-experience pass (carried since v1.4.18). Note: content-craft toolkit **retired** — resolved by habit, the rituals held without tooling; infra-retirement disposition **resolved** — infra retired by default (zero dev work this cycle) | _to update at next planning_ |
