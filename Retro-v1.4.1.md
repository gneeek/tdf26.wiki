# v1.4.1 - Capturing process momentum from v1.3.5 and v1.4.0

Released 2026-04-12. Goal 5 release: capture process patterns from the v1.3.5 and v1.4.0 retrospectives while they were still fresh, and publish them as portable practice on unfold.

[v1.4.1](https://github.com/gneeek/tdf26/releases/tag/v1.4.1) | [milestone](https://github.com/gneeek/tdf26/milestone/34) | [unfold site](https://gneeek.github.io/unfold)

## What went well

- **Scope narrowed to Shape B (unfold notes entries) at the start of planning and held.** Shape A (release-ceremony skill, #339) was explicitly deferred because the compressed window favored fully-shippable prose over a potentially half-finished skill. The decision was made once and not revisited.
- **Calendar reality check as the first planning agenda item** worked exactly as the v1.3.5 retro recommended. Surfacing "Saturday evening + Sunday afternoon is the real window" before any other discussion shaped every subsequent decision. This is now an operational norm rather than a backlog item.
- **Planning-mode vs execution-mode declaration** opened the session cleanly. No drift between the two modes during v1.4.1. The planning phase (label audit, milestone setup, issue filing) finished before the execution phase (prose drafting) began.
- **The OODA unpark validated the planning-notes-as-memory pattern.** The parked note's own trigger 3 ("when writing an unfold entry that would benefit from having a clean framing to reference") fired naturally during scope selection. The planning notes were not just a storage mechanism — they were a decision-support mechanism.
- **Label hygiene audit cleaned nine issues in one pass.** The `process` label had silently drifted to cover bugs in `processing/` scripts. The audit was cheap (one planning-phase pass) and the result is durable (labels now mean what they say).
- **Stacked PRs on unfold worked cleanly.** #349 branched off #350, PR targeted #350's branch as base, GitHub auto-updated after #350 merged. One-issue-one-PR discipline held without awkward merge sequencing.
- **Draft-review-ship loop in conversation** produced tight iteration. Both entries were drafted, reviewed with publisher feedback, revised, and shipped within a single session. The publisher's corrections ("coordination is unnecessary" overclaim, "too cute" worktree recommendation) landed before the PR, not after.

## What was challenging

- **The compressed window was real but not binding.** v1.4.1 finished comfortably within the window, which suggests the scope was correctly sized. But if either notes entry had needed a second review round, the window would have been tight against the Sunday morning deploy.
- **Cross-repo tracking is structurally awkward.** v1.4.1's deliverables shipped on gneeek/unfold but the milestone and tracking issues live on gneeek/tdf26. The tag sits on the same commit as v1.4.0 because no tdf26 code changed. This is honest but looks odd in the release history. The v1.3.5 pattern (unfold work tracked from tdf26) established this, so it is at least consistent.

## What we learned

- **Shape B (prose) ships faster than Shape A (tooling) in a compressed window.** A notes entry is self-contained: draft, review, commit, done. A skill or hook has integration surfaces, edge cases, and testing requirements that make it harder to call "done" in a short session. When the window is tight, pick the deliverable shape that has the fewest open questions at commit time.
- **Label drift is a class of problem, not a one-time fix.** The `process` label drifted because the word "process" appeared in two contexts (Goal 5 workflow vs `processing/` directory) and nobody noticed. The new norm — audit labels during planning sessions — is the structural fix, not the one-time relabeling.
- **Stacked PRs are the right answer for sequential notes entries.** The OODA entry provided vocabulary for the parallel-sessions entry. Branching #349 off #350 made the dependency explicit and the diffs clean. Worth using again when entries have a dependency order.

## What we lack

- **#339 release-ceremony skill** was deferred, not cancelled. The ceremony for v1.4.1 was the third consecutive manual ceremony. The friction is low per ceremony but adds up.
- **The wiki How We Work page** references "fast OODA loops" in a way that the nested-OODA entry now supersedes. A cross-link or revision is needed. Flagged in #350's acceptance criteria but not executed this release.
- **Segment 3 deploy under Option X** is the other piece of work for this morning. The retro and release ceremony are done; the reader commitment is not yet met until the production deploy succeeds.
- **Unfold may need its own roadmap.** Cross-repo tracking awkwardness (tdf26 milestones for unfold deliverables, tags on unchanged commits) suggests unfold should have its own now/next/later roadmap rather than being tracked as a dependency of tdf26 releases. Raised by the publisher for the next planning session.
