# How We Work

Principles and practices for this project. These have been developed through retrospectives and refined over multiple release cycles.

## Goals

Five goals guide prioritization, in order:

1. **Reader experience** - A positive reader experience is the point of the whole project. Seamless, intuitive navigation, good experience in mobile, tablet and desktop forms, fast browsing, relevant content and quality over quantity.

2. **Content quality** - Every page should make sense, bring new high quality information without overwhelm, well integrated into the wider publicly licensed web, and be dependable while also delighting. Content should be high quality - fact checked, tested, and should have deep interconnected context.

3. **Publisher experience** - The goals of reader experience and content quality should be improved by the publishing process.

4. **Developer experience** - Small batches and fast cycle time lead to incremental and continuous improvement. A portion of every release cycle should focus on improving developer experience, tighten the cycle, reduce time to feedback, keep technical debt in check. Maintain and improve the ability to respond to change, so that new circumstances can be responded to quickly.

5. **Process and skills improvement** - This project should work as a process of specification by example. The ultimate success of this project, after delivering a good reader experience, should be measured on the ability to use what is learned by doing in other unrelated projects.

## Work Loops

Three modes of work, applied in recurring loops:

1. **Choosing problems to solve** - The planning process. What matters most right now? Which goals are served? What do we say no to?
2. **Choosing how to solve problems** - Solution exploration and prioritization. What approaches exist? What are the trade-offs? What fits the constraints?
3. **Choosing how to deliver** - Specific technology, tools, and developer workflow. How do we build it, test it, ship it?

These are distinct decisions that shouldn't be conflated. Jumping to delivery before understanding the problem or exploring solutions leads to wasted effort. Each mode loops - new information from delivery feeds back into problem selection.

## Release Planning

- Each release has 1-3 goals defined upfront. Goals are sentences, not issue titles.
- Only add issues that directly serve a goal. New discoveries become issues for a future release.
- Every release cycle must include some continuous improvement - either developer experience or process improvement.
- Issue titles state the problem, not the solution (e.g. "Site is hard to use on mobile" not "Add responsive CSS").
- Write goals on the [Roadmap](Roadmap) under the "Now" section. Describe outcomes, not issue numbers.
- Order DX issues first in each release so tooling improvements are available for the rest of the work.

## PR Workflow

- Feature branches merge directly to `main` via PR. There is no dev branch.
- One issue at a time. Create a separate PR for each issue.
- Wait for approval and testing before merging and proceeding to the next issue.
- Never push directly to `main`.

### Picking up an issue

1. Assign the issue.
2. Add acceptance criteria as a checkbox list in the issue body.
3. Comment with the planned approach.
4. If `test-first` label: write failing tests first.
5. Create a feature branch, implement, open PR.

### After merge

- Tag every PR merge with an incremented version (e.g. v1.1.1, v1.1.2).
- Delete the feature branch (local and remote).
- Close the issue with a comment.
- Update the [Roadmap](Roadmap) after releasing.

## Retrospectives

- Review after each milestone release.
- Four sections: what went well, what was challenging, what we learned, what we lack.
- Draft the retro, review together, then publish to the wiki.
- Act on findings - retro items become issues, workflow rules, or memory entries.
- See [Retrospectives](Retrospectives) for the full index.

## Content Writing

For blog entry content, follow this workflow:

1. **Research** - Explore 4-6 topic areas specific to the segment (history, geology, cycling, culture, food)
2. **Discuss** - Present findings as bullet points, decide what to emphasize or drop
3. **Draft** - Write the entry based on agreed topics
4. **Review** - Check on the dev server before publishing

Research-driven content with specific, verifiable details (dates, statistics, named places) produces entries that feel authoritative rather than generic.

## Publishing

- The publish script (`scripts/publish.sh`) handles stats, points, snapshots, weather, image validation, build, and deploy
- Each entry has a `dataCutoff` frontmatter field that freezes rider data at a specific date. Set once by the editor at first publish. Republishing to fix text or images does not change rider data.
- Image validation prompts interactively if an entry has no images. Confirming sets `imagesOptional: true` in frontmatter.
- Preview the built site before deploying, especially after data or frontmatter changes.

### Late-add and hotpatch policy

Two distinct shapes of "more work after `publish.sh` starts" need handling: **pre-tag** (between publish.sh start and the release tag) and **post-tag** (after the deploy is live). Both have produced tested precedents; the rules below codify what's in scope for each.

#### Pre-tag (publish.sh in flight)

Once `publish.sh` starts running, the publish-day window is open. The following rules govern what may land in that window:

**Allowed:**
- Site-wide template, pipeline, or component changes that are **≤10 lines** and **orthogonal to the shipping entry**, with publisher sign-off. The seg 8 publish landed PR #450 (3 lines wiring `rehype-external-links` into the content pipeline) under this shape.

**Not allowed:**
- Entry-body or entry-frontmatter changes for the shipping entry, other than the automated mutations `publish.sh` itself makes (`dataCutoff`, `weather`, sometimes `images`).
- Reader-facing changes greater than 10 lines, or any change that touches the shipping entry's rendering path. Defer to the next non-publish release.

This rule makes the override decision mechanical. The boundary was tested at the seg 8 publish under the no-policy era — the change was safe only because it was small; this declaration codifies the size that is safe.

#### Post-tag (already deployed)

Once the publication tag is cut and the build is live, any further change ships as its own tag. There is no "amend the deployed tag" path. The chore-release pattern (build + deploy via `scripts/create-release.sh`) is the supported mechanism — see v1.4.15 (seg 9 publication patch: rider stats + weather persistence) and v1.4.16 (HistoricalContext + Tulle TdF stages) as worked examples, both shipped as own tags within hours of v1.4.14.

**The test** — "would the change look incoherent in the deployed Release notes if not tagged separately?" → yes means new tag. Adding seg-9-related content to v1.4.14's notes after the fact would have hidden the iteration; v1.4.15 and v1.4.16 each carry their own scope on the Releases page.

The content-change rule (`feedback_content_change_rule.md` in agent memory) has a soft window for the period between `publish.sh` finishing and the audience reading the entry. Invoking that window means pre-publish scrutiny missed something; flag the invocation as an acceptable anti-pattern at retro time so upstream causes can be surfaced.

### Publication slip-rate tally

Internal tracking of publication scheduled-vs-actual deploy days. The slip is invisible to readers (`publishDate` frontmatter is the reader-visible date by design — the day after cutoff). This tally exists for retros to answer "is the rider-driven slip rate climbing?"

Single slips are expected in a contributor-driven cadence; the typical cause is rider stats arriving late. Rising slip frequency would signal rider disengagement, which is the real risk to the project.

| Segment | Scheduled deploy | Actual deploy | Slip (days) | Cause if slipped |
|---------|------------------|---------------|-------------|------------------|
| 1–7     | various          | on schedule   | 0           | (all shipped on schedule) |
| 8       | 2026-04-29 (Wed) | 2026-04-30 (Thu) | 1        | Rider stats arrived late |

## Conventions

- Avoid emdash characters everywhere - issue titles, PR titles, release notes, commit messages, blog entry content. Use regular hyphens or plain text.
- Prefer "main" over "master" for branch names, file names, and variables.
- Check Node/Python versions match project targets before starting work.
- Verify PR merges via the GitHub API before proceeding with post-merge steps.
- Preview production-only components (`nuxt build` + preview) before merging visual PRs.
- Don't embed Python regex backreferences in bash-embedded Python strings - use string splitting instead.

## z-index Layering

Components use these z-index tiers. When adding a new positioned element, use the appropriate tier.

| z-index | Usage |
|---------|-------|
| ~400-1000 | Leaflet map tiles and controls (set by Leaflet internally) |
| 1100 | Sticky header (`layouts/default.vue`) |
| 1200 | Fullscreen overlays - map, elevation profile, rider standings |
