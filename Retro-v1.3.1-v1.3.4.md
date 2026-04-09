# v1.3.1 - v1.3.4 - Maintenance through Segment 2

Released 2026-04-08. Four releases in one day: dependency maintenance (v1.3.1), content licensing (v1.3.2), snapshot consistency (v1.3.3), and segment 2 content with bug fixes (v1.3.4). 8 PRs total.

[v1.3.1](https://github.com/gneeek/tdf26/releases/tag/v1.3.1) | [v1.3.2](https://github.com/gneeek/tdf26/releases/tag/v1.3.2) | [v1.3.3](https://github.com/gneeek/tdf26/releases/tag/v1.3.3) | [v1.3.4](https://github.com/gneeek/tdf26/releases/tag/v1.3.4)

## What went well

- **Content licensing done right** - Dual license (Apache for code, CC BY-SA 4.0 for content), structured image attribution with linked author/license/source, visible copyright in footer. Compliance handled before publishing more entries with Wikimedia images.
- **Research-driven content** - Segment 2 content was built from targeted research (walnut history, descent speeds, geology, Turenne viscounty). The research-then-discuss-then-draft workflow produced rich, specific content.
- **dataCutoff as a design decision** - Separating "when was this published" from "what data should it show" was the right abstraction. A page can be republished to fix text without changing the rider data. The editor controls the cutoff, and it persists in frontmatter.
- **Rapid bug discovery and fix** - The dataCutoff injection bug, gradient display bug, and snapshot consistency issues were all found by using the product and fixed within the same session.
- **Small point releases are cheap** - Four releases in one day didn't feel burdensome because the workflow (branch, PR, merge, tag, deploy) is fast. Better to ship a fix immediately than bundle it.
- **Five goals framework guided decisions** - Reader experience, content quality, publisher experience, developer experience, and process improvement. Every issue was easy to evaluate against the goals.

## What was challenging

- **dataCutoff injection corrupted frontmatter** - The publish script used a Python regex backreference (`\1`) inside a bash-embedded string, producing a control character that ate the closing `---`. Only discovered when segment 2 failed to load after publishing. Root cause: mixing regex in shell-embedded Python is fragile.
- **Snapshot consistency was deeper than expected** - Started as "asOf date is wrong", evolved to "stats are calculated from full log not filtered log", which required importing `calculate_stats()` from `rider_stats.py` and adding `rider-config` as a parameter. Three rounds of iteration on the PR.
- **Commits landing on main instead of feature branch** - Happened again during v1.3.2. The habit of checking `git branch --show-current` before committing should be stronger.
- **CI hardcoded draft entries** - The build verification script hardcoded entries 02-27 as drafts. Publishing segment 2 broke CI. The fix (read actual frontmatter) should have been done when the check was first written.
- **PowerStats gradient misleading on downhill** - Using `np.mean(np.abs(gradients))` showed 3.3% for a -2.3% downhill segment. Only became visible when real content was published for a downhill segment.

## What we learned

- **Don't embed Python regex in bash strings** - The backreference `\1` became `\x01` inside bash's double-quoted Python invocation. Use string splitting or write to a separate Python script instead.
- **Test with real content, not just test data** - The gradient bug, draft check bug, and snapshot consistency issues all surfaced when real entries were published. Synthetic test data didn't exercise these paths.
- **Research before drafting produces better content** - Targeted research on walnut history, descent speeds, and geology gave specific, verifiable details that made the entry feel authoritative rather than generic.
- **Dependency updates are low-risk, high-value** - vitest patch and marked major version both landed without issues. Keeping current prevents vulnerability accumulation.

## What we lack

- **Pre-publish verification** - No automated check that the site renders correctly before deploying. The dataCutoff bug went to production because we deployed without previewing. Two changes needed: (1) add a build-and-preview step to the release checklist so publishers visually confirm the site before deploying, and (2) add CI tests that validate rendered pages load correctly (check frontmatter parsing succeeds, key components render, no blank pages).
- **PowerStats negative gradient display** - The component now shows -2.3% which is correct but looks odd in a card labeled "Avg Gradient". Might want to show both climbing and descending averages, or show "Net: -2.3%" for clarity.
- **Town position accuracy** - #321 filed. Town km values in StageDetails are derived from segment start positions, not actual coordinates along the route.
- **Mobile fullscreen stats** - #320 filed. Stats table too wide on mobile in fullscreen mode.
