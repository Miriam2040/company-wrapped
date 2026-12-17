# Company Wrapped

A Claude skill that makes a Spotify-Wrapped-style year in review for your company or team, from the tools you already use.

Ask Claude for "a Wrapped for our company's 2026". It asks who it's for, which tools you use and what your brand looks like. Then it pulls real numbers read-only, finds the surprising stories and designs a tap-through story of phone-sized cards in your brand: one HTML file you can share as a private link.

It's all Markdown: one SKILL.md and five reference files. There's no code to install and no fixed template, so every team's Wrapped looks like that team.

## What's inside

- **Real numbers, done right.** Recipes for Slack, GitHub, git, Linear or Jira, AI spend and analytics, including the traps that make numbers wrong: search caps, capped totals, stacked PRs, time zones and data that starts mid-year.
- **The story.** A catalog of cards that work (the busiest day, the AI teammate, working anytime, emoji of the year, awards, where we started) and of the ones that didn't.
- **Kind by design.** No bug stats, no shaming, no customer names, no DMs. You approve every name and every line.
- **Your brand.** Your colors and fonts with the contrast checked, or one of three presets.
- **A page that feels like Wrapped.** Phone-shaped cards that still look right on a laptop, with swipe, tap and arrow keys, and numbers that count up.

## Install

**Claude Code**

```
/plugin marketplace add YOUR-GITHUB-USER/company-wrapped
/plugin install company-wrapped@company-wrapped
```

**Any agent that reads skills:** copy `skills/company-wrapped` into its skills folder (for Claude Code, `~/.claude/skills/`).

**Claude.ai:** zip the `skills/company-wrapped` folder and upload it where you manage skills (Settings, Capabilities).

## Use

> Make a Wrapped for our company's 2026.

It asks about scope, tools, brand and sharing, then shows you a first draft to react to. What it can read depends on what you connect: a Slack connector or a Slack export, `gh` for GitHub, local clones for git, connectors for Linear, Jira or PostHog, and cost exports for AI spend. Everything is read-only.

## License

MIT
