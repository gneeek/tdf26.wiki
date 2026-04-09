# Claude Code Configuration

This page documents how Claude Code is configured for this project. Workflow rules and practices are documented in [How We Work](How-We-Work) - this page covers Claude-specific configuration.

## CLAUDE.md (Project Specification)

The full project specification is maintained in [CLAUDE.md](https://github.com/gneeek/tdf26/blob/main/CLAUDE.md) in the repository root. It is read by Claude Code at the start of every conversation.

Note: CLAUDE.md is currently 542 lines and planned for refactoring (#309) into a table of contents pointing to focused files in a portable `.agent/` directory.

## Memory System

Claude Code maintains persistent memories in the project memory directory. These carry context across conversations:

**Feedback memories** (guide behaviour):
- Git workflow - branch strategy, PR process, release planning rules
- Production preview - build and preview before merging visual PRs
- Content workflow - research-then-discuss-then-draft for entry content
- Environment check - verify Node/Python versions before work
- PR merge verification - check via GitHub API, don't trust reports
- Roadmap style - describe goals and outcomes, not issue numbers
- Work loops - three modes: problem selection, solution exploration, delivery
- No regex in bash Python - backreferences produce control characters

**Project memories:**
- Five project goals and their priority order
- Publication schedule (Sun/Wed mornings)
- Deployment target (OVH VM via SSH)
- Second publisher onboarding (after April 14)

**Reference memories:**
- Pro peloton descent speeds at various gradients

## Labels

| Label | Color | Purpose |
|-------|-------|---------|
| `content` | Light blue | Blog entry text, images, and narrative |
| `process` | Light purple | Development process, tooling, and workflow |
| `test-first` | - | Issues requiring red-green-refactor |
| `priority: low` | - | Deferred, revisit later |
| `goal: *` | - | Per-release goal tracking |

## Claude-Specific Conventions

- Prefix all GitHub PR/issue comments with `**[Claude]:**`
- When Justin says "check for comments", scan all open PRs and issues for new comments
- After creating a PR, proactively check CI status if waiting 2-3 minutes without a response
- Stop the dev server before running `npm rebuild` on native modules
- Check `git branch --show-current` before committing to avoid landing on main
