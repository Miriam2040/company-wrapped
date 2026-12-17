---
name: company-wrapped
description: Build a funny, warm "Wrapped" year in review for a company or team, like Spotify Wrapped, as a tap-through story of phone-sized cards in the team's own brand. Interviews the requester about scope, tools and design, pulls real numbers read-only from Slack, GitHub, git, issue trackers, AI spend and analytics, finds the surprising stories, and builds one self-contained HTML page with kindness and privacy rules built in. Use whenever someone wants a year-end recap, a year in review, a company or team Wrapped, annual highlights, "our year in numbers" or an end-of-year celebration page for their team, even if they never say "wrapped".
license: MIT
---

# Company Wrapped

A Wrapped is a gift to the team: 12 to 16 phone-sized cards, one fact each, big numbers, a short funny line, a few awards and a warm ending. People should want to screenshot it, and nobody should wince. You design it for this team, in its own brand, as one self-contained HTML page. There is no fixed template: every team's Wrapped should look like that team.

Work in this order. Each step points to a reference file; read it when you get there.

## 1. Interview first

Ask before pulling any data, because the answers decide what to read and how it looks. Ask at most two rounds of up to four questions, with your question tool if you have one (AskUserQuestion in Claude Code). The full question set, with options: `references/interview.md`.

What you need to know:

1. **Scope.** The whole company or one team, which period, and who will see it.
2. **Sources.** Which tools the team uses. Then check which of them you can actually reach, and tell the requester in one short list how to connect the rest (`references/data-sources.md`, "Connecting"). Go ahead with what you have; never block on an optional source.
3. **Design.** A brand or design-system skill, a brand guide, the website, a logo, colors and fonts. If there's nothing, offer a preset.
4. **Sharing and limits.** Internal or public, and what is off-limits: people who left, a hard quarter, customers who must not be named.

## 2. Pull the numbers, read-only

Recipes and traps for each source: `references/data-sources.md`. The rules that apply everywhere, and why:

- **Read-only, public channels only.** Never DMs or private channels; never post or react. A recap earns trust by showing only what people already shared in the open.
- **Every number covers the whole period.** If a source started mid-year (a cost bot, a usage log), show a rate ("a day") or say when counting began. A number that quietly covers three months reads as the whole year.
- **Use the team's time zone** for days and hours, or the busiest day lands on the wrong date.
- **Mind the caps.** Search APIs stop early and some totals are capped. Split by date until each window is under the cap. Never present a capped count as a total.
- **Count PRs merged into the default branch.** Counting every merged PR double-counts stacked PRs and release or demo branches.
- **Keep raw data outside any repository.** It holds names, messages and customer names.

Use whatever reaches the data here: a connector, the `gh` or `git` command line, or an export the requester shares. Write small scripts when a count needs them, and keep the scripts and their output outside any repository too.

## 3. Find the story

Pick 12 to 16 cards from `references/card-catalog.md`. A good deck mixes:

- 2 or 3 big numbers in product and customer language: "product updates shipped", not "PRs";
- 1 or 2 about the team's AI teammates;
- 2 or 3 culture cards from chat: late hours, emoji, reply speed, the most-loved message;
- a "Did you know?" card with three surprises;
- 2 to 4 awards, one person per card;
- "Where we started", and an ending that looks forward.

Surprises are what people remember, and the best ones connect two sources: the busiest day of the year turning out to be the day before a launch, or PR #1000 belonging to someone unexpected. Check each one against the raw data before it goes on a card; a wrong surprise is the card people quote.

For a company-wide audience, talk about customers, product and people. Code areas, lines of code and file names mean little outside engineering.

## 4. Be kind, be safe

One wrong card spoils the gift for the person on it, and screenshots travel. Write every card as if it will be posted. Full rules: `references/kindness-and-privacy.md`. In short:

- Celebrate, never shame. No bug counts, incidents, failed builds, review delays, unreviewed work or "least active". These read as quality questions, however light the joke.
- No jokes about bodies, food, age, looks or private life, even when the person joked about it first.
- Name people only for good things, spread the credit, and let the requester approve every name, their own included.
- Screenshot-safe: no customer names, no candidate details, no money unless approved (turn it into coffees), nothing from a private place.
- Quotes are short, harmless out of context, and come with the name, the channel and what they were about.

## 5. Design and build the page

Design it for this team: its brand, its stories, its order. What every Wrapped needs, the presets and how to bring in a brand: `references/design.md`. In short:

- Phone-shaped cards, one idea each: a small caps label, a big number or a title of five words or fewer, one line of about twelve words, at most three short snippets.
- Tap, swipe or arrow keys move through the cards, with progress bars on top. Numbers count up when their card opens.
- On a laptop it stays a phone-shaped card, scaled to fit; on a phone it fills the screen.
- The brand's colors and fonts, with every text and background pair at WCAG AA contrast.
- One self-contained HTML file: inline styles and scripts, no network calls except fonts.

Let the visuals carry each card, drawn from the real data: emoji sized by count, a clock, a calendar, a podium. If a card needs a paragraph to explain itself, it's the wrong card. No source lines or footnotes; caveats go to the requester, not onto cards.

## 6. Review in small loops

- Screenshot every card at phone size before showing anything (`references/design.md`, "Check before showing"), and check each for overflow, crowding and contrast.
- Publish privately first (an unshared artifact or a private internal page) and send the link. Republish after every change: the requester checks the live page, not your files.
- Expect rounds of "less text", "remove that card", "find something more surprising". Keep a list of what was removed and why, so it doesn't creep back.
- Have one or two people see it before the whole company does.

## 7. Share

Inside the company: an artifact shared with the organization, an internal page host or the intranet. Public only if the requester asks and has approved every name and number on it. For an all-hands, screen-record the page on a phone. For a post, put three or four card screenshots side by side.
