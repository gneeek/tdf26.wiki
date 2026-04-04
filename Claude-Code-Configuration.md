# Claude Code Configuration

This page documents how Claude Code is configured for this project. These files guide Claude's behaviour when working on the codebase.

## Gitflow and Workflow Rules

The following rules are stored in Claude's memory and applied across all conversations.

### Release planning
- Each release has 1-3 goals defined upfront. Goals are sentences, not issue titles (e.g. "Make the site work well on mobile").
- Only add issues that directly serve a goal. New discoveries become issues for a future release.
- Create a GitHub label per release goal (e.g. `goal: mobile-ready`). Tag issues with the goal label so progress is visible from the label filter without updating the wiki.
- If an issue needs the `test-first` label, it's too heavy for a purely visual/UX release - move it to the next release.
- Write goals on the wiki roadmap page under the "Now" section.

### Issue conventions
- Issue titles should state the problem, not prescribe the solution (e.g. "Site is hard to use on mobile" not "Add responsive CSS").
- Rename issues to problem statements when picking them up if they currently prescribe solutions.
- Make sure milestones are set correctly on issues being worked on.

### Picking up an issue
1. Assign the issue and set status to in-progress in GitHub.
2. Edit the issue body to add acceptance criteria as a checkbox list.
3. Add a comment with the planned approach.
4. If `test-first` label: write failing tests first, merge to a WIP branch before implementing.
5. Create a feature branch, implement, PR, review.

### Branch and PR workflow
- Work in a `dev` branch and merge to `main` only after Justin approves.
- Create a feature branch per issue (e.g., `feature/issue-7-split-gpx`).
- Open a PR from the feature branch to `dev` for Justin's review.
- Only merge to `dev` after Justin approves, then move to the next issue.
- Merge `dev` to `main` as a separate approval step.
- NEVER push directly to `main` after initial setup, even to resolve merge conflicts.
- If a dev-to-main PR has conflicts, close the PR, resolve conflicts locally on a branch, and open a NEW PR for Justin to review.
- When a PR is merged to `dev`, close the corresponding GitHub issue with a comment noting it's merged to dev. Don't wait for the main merge.
- When pushing additional commits to a PR, always add a PR comment explaining what changed and why.
- Prefix all GitHub PR/issue comments with `**[Claude]:**` so it's clear which comments are from Claude vs Justin.

### Release process
- After completing a release merge to main, update the Roadmap wiki page.
- Add a retrospective to the wiki Retrospectives page.
- Review: did coverage go up or down this release?

### Naming conventions
- Avoid emdash characters everywhere - issue titles, PR titles, release notes, commit messages, comments.
- Prefer "main" instead of "master" when naming files, branches, variables.

### Environment
- Verify local Node/Python versions match project targets before starting work.

## CLAUDE.md (Project Specification)

The full project specification is maintained in [CLAUDE.md](https://github.com/gneeek/tdf26/blob/main/CLAUDE.md) in the repository root. It contains:

- Project overview and four pillars (route data, static site, rider stats, publish pipeline)
- Tech stack details
- Directory structure
- Phase-by-phase specification (data pipeline, site scaffold, rider stats, publishing)
- Publication schedule
- Content topics per entry
- Known waypoints and climbs
- References for cycling history, image sources, and cultural content

This file is read by Claude Code at the start of every conversation and serves as the primary specification.
