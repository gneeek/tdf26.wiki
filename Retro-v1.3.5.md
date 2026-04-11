# v1.3.5 - Unfold v1

Released 2026-04-11. Single-goal release: ship the first version of **unfold**, a separate repository and GitHub Pages site for portable practices refined through this project. Published at https://gneeek.github.io/unfold.

[v1.3.5](https://github.com/gneeek/tdf26/releases/tag/v1.3.5) | [milestone](https://github.com/gneeek/tdf26/milestone/35) | [unfold site](https://gneeek.github.io/unfold) | [unfold source](https://github.com/gneeek/unfold)

## What went well

- **The two-agent ownership model (Piers and Tully)** emerged organically during the planning conversation and was adopted same-day. Named voices with tie-breaking authority for their respective repos proved useful even as informal personas; formal agent definitions are deferred to the next planning session per #335, to be earned through use first.
- **Scope narrowing of #332** from "four fleshed-out pages" to "one home plus three stubs" was the right move and let v1.3.5 ship in roughly 24 hours instead of multiple days. The structural work (site reachable, navigation shape visible) turned out to be the real v1.3.5 deliverable; content matures in later small releases.
- **Pre-execution planning artifact updates** (editing the wiki roadmap and issue bodies before starting execution) kept the plan visible and auditable. Separating "plan recording" from "execution" was disciplined and worked.
- **Small PR for the Agent Ownership CLAUDE.md change (#337)** was the only tdf26-side change needed. Clean PR, explicit `git add CLAUDE.md` so nothing unrelated leaked in. Verified the merge via GitHub API before cleaning up the feature branch.
- **Parallel Claude Code sessions worked without interference** because the work surfaces were disjoint. v1.3.5 touched unfold and tdf26's CLAUDE.md while segment 3 planning stayed in Research → Discuss mode elsewhere.
- **Dialogue-style planning** (Piers, Tully, and the publisher in the room) produced clearer outputs than single-voice planning would have, and generated two notes entries worth publishing as side effects.

## What was challenging

- **License correction mid-stream.** The initial `gh repo create` used Apache 2.0 by default (a code license). The publisher flagged that unfold is a text-centric repo and should use CC BY-SA 4.0 to match tdf26 content licensing. Easy to miss at repo-creation time; worth a default-check next time.
- **Two Claude Code instances on the same folder** raised a real concurrency question that needed explicit thinking about shared state (memory files, git index, working tree). Turned out to be low-risk for this specific split, but the vocabulary around "persona" vs "subagent" vs "agent" is slippery enough that it warranted a dedicated notes entry.
- **Accumulating uncommitted CLAUDE.md changes** during a long planning conversation required a dedicated catch-up PR. The change itself (adding the Agent Ownership section) predated v1.3.5 planning but had not been committed.
- **The first pass of the harness-engineering dialogue missed the existing wiki** as a system-of-record. The wiki was already doing the job of the OpenAI `docs/exec-plans/` pattern and the first pass hallucinated a gap. Corrected in a second pass only after the publisher pushed back on the framing.
- **Balancing Piers and Tully's natural tensions** (distill vs protect, abstract vs specific) required conscious navigation. The rule "harness the loops, leave the judgement" emerged from this and is worth keeping.

## What we learned

- **Harness engineering concepts from HumanLayer, OpenAI, and Fowler map usefully onto a small-batch content project** even though the source posts come from high-throughput software contexts. The applicable patterns are CLAUDE.md slimming, sub-agents for context control, back-pressure hooks, custom lints with remediation messages, and doc-gardening. Non-applicable ones are agent-driven merges, minimal blocking gates, and other throughput-dependent optimizations.
- **Christopher Alexander's vocabulary** (unfolding, structure-preserving transformations, piecemeal growth, roughness as virtue) captures something real about how agent-first practices develop. Naming the new site after his process verb (`unfold`) rather than an outcome claim (`legible`) made the architecture cleaner. Alexander is flagged as a future research area.
- **The Research → Discuss → Draft → Review content workflow** works equally well for explanatory content (unfold home page) as for narrative content (segment entries). The Discuss step is the load-bearing human-judgement step and should not be harnessed away.
- **Personas and subagents are different mechanics** and worth being explicit about. Personas are cheap (a memory file) and share context; real subagents need agent definition files and provide isolation. An explainer got written as a notes entry because the vocabulary matters for future human publishers learning the tools.
- **"Earns its place"** as a quality standard (reserved for `legible`) and **"as the patterns unfold"** as a process framing (used on the stubs) turned out to complement each other well. Structural echoes in phrasing reinforced the site's architecture.

## What we lack

- **Formal Piers and Tully as invocable subagents** (deferred to next planning session per #335). The informal persona model may be sufficient indefinitely; will reassess at v1.4.1 planning.
- **The four other unfold content pages** fleshed out: five goals, three work loops, PR workflow, and whatever else. Queued for v1.3.6 and later as material earns its place.
- **Segment 3 content for v1.4.0.** Research needs to start from zero; a parallel planning session is already underway.
- **Doc-gardening / drift-detection.** No scheduled check yet to catch stale docs, dead links, or drift between tdf26 and unfold. Flagged as a future harness investment.
- **Content lints** for emdashes, uncited claims, voice drift. Proposed in the harness engineering dialogue but not yet built.
