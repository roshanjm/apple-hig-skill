# Contributing

Thanks for helping keep this skill accurate.

## Reporting a problem

- **Wrong or outdated rule:** open an issue with the HIG page URL, what the skill said, and what Apple's page says now.
- **Skill didn't trigger, or read the wrong file:** open an issue with the prompt you used and which client (Claude Code, claude.ai, API).
- **Apple shipped a HIG update:** open a "HIG update" issue with the What's New entry. Updates usually land at WWDC (June), the September event, and the December and March point releases.

## Making a change

1. Fork the repo and create a branch.
2. For a refresh, run `scripts/refresh.sh`, copy the new pages into `references/hig/`, rebuild `references/INDEX.md`, then update the affected digests under `references/*.md` and the numbers in `SKILL.md`.
3. Keep Apple's imperative phrasing and cite the page and its "last changed" date.
4. Add a row to the **Versions** table in the README.
5. Open a pull request describing which pages changed.

## Ground rules

- Text under `references/hig/` is Apple's; don't rewrite it, only re-render it from the crawl.
- No API keys, personal data or unrelated content in pull requests.
