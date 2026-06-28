# Slip-rate tally

A minimal per-retro count of carryforward churn. Lets a future retro answer "is the slip rate climbing?" without reconstruction. Maintained at retro time by appending a row; updated at planning time when carried items resolve.

Pattern surfaced in retros v1.4.10-closure, v1.4.12-v1.4.16, v1.4.17, v1.4.18 — each flagging the absence of the tally itself. Per the retrospective skill's "promote on actual artifact + repeated use" rule, the artifact lives here; repeated use accrues as rows land.

## Conventions

- **New items carried**: count of decision-actionable items the retro hands off to planning. Light-tier pattern observations not counted unless they materialise as carryforwards.
- **Items carried >1 retro**: items appearing in this retro's carryforward set that also appeared in a prior retro's. The repeat count goes in parentheses.
- **Items cleared at next planning**: count of items decided (scheduled, deferred with reason, closed). Updated retroactively when the following planning session closes.
- **Slip-rate signal**: if "carried >1 retro" count climbs across consecutive retros without the cleared count keeping pace, planning cadence is too slow.

## Tally

| Retro | Date | New items carried | Items carried >1 retro | Items cleared at next planning |
|---|---|---|---|---|
| [W23-seg18 → W26-seg24](https://github.com/gneeek/tdf26/wiki/Retro-W23-seg18-W26-seg24) | 2026-06-28 | 3 (land-the-ending disposition, portability harvest before close, publish-footgun fix-or-accept + drafting-runway signal) | reader-experience pass carried since v1.4.18 (#483 tracks the instrumentation half); content-craft toolkit **retired** (resolved by habit — rituals held without tooling) and infra-retirement disposition **resolved** (infra retired by default, zero dev work this cycle), so both drop off the carry set | _to update at next planning_ |
| [W22-seg17 / v1.4.20 + v1.4.21](https://github.com/gneeek/tdf26/wiki/Retro-W22-seg17-v1.4.20-v1.4.21) | 2026-06-02 | 3 (content-craft toolkit, reader-experience pass, infra-retirement disposition) | content-craft toolkit carried since v1.4.19 (cross-entry grep ritual, promises-inherited brief section, word-length default, voice-checkpoint prep); the prior cycle's infra carries (publish gates, data-to-display) **drained** this cycle, and remaining infra carries are now flagged for deliberate retirement rather than continued carry | _to update at next planning_ |
| [W21-seg15 + W22-seg16](https://github.com/gneeek/tdf26/wiki/Retro-W21-seg15-W22-seg16) | 2026-05-28 | 6 | 7 carried from v1.4.19 without movement (cross-entry grep ritual, promises-inherited brief section, pre-publish env check, data-file schema headers, attractions.json dead-URL audit, audit-script clustering check, review-strand template variant); tour-history surface #502 (4) | _to update at next planning_ |
| [v1.4.19](https://github.com/gneeek/tdf26/wiki/Retro-v1.4.19) | 2026-05-22 | 8 | climb-coord assertion (5 instances, parallel-source-of-truth named v1.4.17, climb-coord-specific v1.4.18, this); tour-history surface #502 (3) | climb-coord assertion landed PR #594 within window; remaining 7 carry to W21-seg15+W22-seg16 retro |
| [v1.4.18](https://github.com/gneeek/tdf26/wiki/Retro-v1.4.18) | 2026-05-11 | 6 | slip-rate tally (4); brief-shape unfold (3); chore-deploy wrapper (3) | 6 (planning 2026-05-12: 1a unfold filed; 1b/d wiki edit decision; 1c validator decision; 1e memory rule; 1f folded into #541; #541 milestoned) |
| [v1.4.17](https://github.com/gneeek/tdf26/wiki/Retro-v1.4.17) | 2026-05-07 | 8 | slip-rate tally (3); chore-deploy wrapper (2); strands-as-first-class unfold (2) | 8 across two planning sessions (2026-05-07 morning + afternoon resume) |
| [v1.4.12-v1.4.16](https://github.com/gneeek/tdf26/wiki/Retro-v1.4.12-v1.4.16) | 2026-05-03 | 5 | slip-rate tally (2) | 4 at 2026-05-06 planning |
| [v1.4.10-closure](https://github.com/gneeek/tdf26/wiki/Retro-v1.4.10-closure) | 2026-05-01 | (tally concept surfaced; pre-tally row) | — | — |

## How to update

- **At retro time**: append a row with new-items count and items-carried-from-prior count.
- **At planning time**: update the "cleared" column of the most-recent row before it scrolls.
- **At retro time again**: if the cleared count of the prior row is dramatically lower than its carried count, name the gap in the retro's "what was challenging" section.
