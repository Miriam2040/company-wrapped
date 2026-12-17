# Data sources

Recipes for the numbers that make good cards, and the traps that make them wrong. Everything here is read-only.

Contents: Connecting, Git, GitHub, Slack, Other chat, Issue trackers, AI spend, Product analytics, Verify.

## Connecting

Check what you can reach before promising a card:

| Source | Check | How the requester connects it |
|---|---|---|
| Slack | Slack tools are available (search, read channel, read thread) | Claude Code: `/mcp`, then sign in to the Slack connector. Claude.ai: Settings, Connectors. Or an owner or admin exports the public channels and shares the ZIP. |
| Microsoft Teams, Discord | A connector, or an export | An admin export; otherwise skip the chat cards |
| GitHub | `gh auth status`, or GitHub tools | `gh auth login`, or the GitHub connector |
| GitLab | `glab auth status` | `glab auth login` |
| Git | `git -C <clone> log -1` | Clone the main repositories |
| Linear, Jira, Asana | Their tools | The connector |
| PostHog, Amplitude, Mixpanel | Their tools | The connector, or an exported report |
| AI spend | A cost export, cloud cost tools, or the app's own usage log | A CSV from whoever owns the bill |

## Git

From a clone of each main repository, read `git log` on the default branch (for example `origin/main`) for the period, with dates in the team's time zone:

- Commits per month, and how many people committed each month. The first and last months make a good "Where we started" row.
- The share of commits co-written with an AI assistant: commits whose message has a `Co-authored-by:` trailer naming Claude, Copilot, Codex, Cursor, Gemini or similar. Count it per month, and note which models signed.
- The first commit of the period.

Traps:
- One person often commits under several names or emails. Merge them before ranking anyone.
- Commit times are unreliable for time-of-day facts: machines set to UTC, agents committing at night. Use chat for those.
- With several repositories, add them up, and tell the requester which ones count.

## GitHub

With the `gh` command line or a GitHub connector:

- PRs merged into the default branch, per month and per day: the big number, the monthly bars and the calendar. Search with `repo:<owner>/<name> is:pr is:merged base:<default branch> merged:<start>..<end>`.
- The busiest day and the busiest weekday.
- PRs by Conventional Commit type: titles starting `feat` become "new features and upgrades".
- The first PR of the period, and PRs #500, #1000, #1500 and so on, with author and date (`gh pr view <number>`).
- The words used most in PR titles.
- How many PRs each person reviewed, not counting bots or authors reviewing their own PRs.
- Builds: runs of the main CI workflow, from the Actions runs API filtered with `created=<start>..<end>`.

Traps:
- Search returns at most 1,000 results per query. Split the period into smaller date windows until each holds fewer than 1,000, then add them up. GraphQL search's `issueCount` says how many a window holds without fetching them.
- The Actions runs API caps its totals the same way. Split by date, and never trust a round number like 1,000.
- Merge times are in UTC. Fetch a day either side of the period, then count each PR on its day in the team's time zone.
- Count PRs merged into the default branch. PRs into release, demo or stacked branches inflate the total.
- Issue and PR numbers share one sequence, so #1000 may be an issue. Readers take "PR 1,000" to mean #1000, not the thousandth PR of the year, so say which one you mean.
- Leave bot PRs (Dependabot, Renovate) out of "product updates".
- `fix` counts are a quality signal. Don't show them.

GitLab: the same numbers come from `glab api` (merge requests merged into the default branch, pipelines), with the same rules.

## Slack

With the Slack tools, or a workspace export of public channels:

- **After midnight.** Messages from 00:00 to 04:59 in the team's time zone. The card shows the count, the latest time, the top three night owls (ask first) and three short, harmless snippets with name and time.
- **Emoji.** Reactions on public messages in the period; the top six, sized by count. Swap custom emoji for the closest standard one, or name them in words.
- **Most-loved message.** The most reactions in a public channel. Read the thread around it so the card can say what it was about, and ask before quoting it.
- **Reply speed.** Sample at least 80 threads across months and channel groups (customers, company, engineering). For each, note when it started and the first reply by someone else, skipping bots and the author's own replies. Report the median, overall and per group; the difference between groups is usually the story ("customers get answers twice as fast").
- **Headcount.** Human members of the all-company channel: no bots, guests or deactivated accounts. Confirm with the requester.
- **Bots.** Bots the team built that post for them. Ask which ones count.
- **CVs and referrals.** Files shared in the hiring channel, and who shared them. Never open the files or name a candidate.
- **Customers.** Shared or customer channels give a count of customer teams and when each one started. Only counts and months go on a card.
- **Milestones.** Announcements in the main channels date the timeline: first customer, the office, launches, offsites.

Traps:
- Search returns a few hundred results per query and no totals. Split by date (`on:`, `after:`, `before:`) or by channel (`in:#channel`) and add up.
- Thread replies are often missing from search. Tell the requester; don't put it on a card.
- A workspace created mid-year starts with test posts and integrations. Skip them.
- Meals and parties counted from chat come out small and wrong, because chat sees few of them. Skip that card.

## Other chat

Microsoft Teams and Discord: the same ideas, from an export or a connector. If nothing is reachable, drop the chat cards and say so.

## Issue trackers

Linear, Jira, Asana:
- Issues completed, projects shipped, the busiest week.
- Ticket keys in PR titles give "tickets touched this year".
- Leave out bug counts and anything overdue.

## AI spend

- Best source first: the provider's cost export for the period (Anthropic Console, OpenAI usage, cloud billing for Bedrock or Vertex), then the app's own usage log, then a cost bot in chat.
- Turn money into something human, as a daily rate: coffees, pizzas, flights. A daily cost divided by the price of a coffee gives coffees a day.
- If the data starts mid-year, show only the daily rate, which doesn't depend on when counting began.
- Ask before showing dollar amounts.

## Product analytics

- The features customers used most, active organizations, the busiest day of use.
- Aggregates only: never a customer or a user by name.

## Verify

- Check every headline number two ways: git against GitHub, channel members against the requester's headcount.
- Read five raw records behind every surprising fact.
- Keep a short list of caveats (what was sampled, what started late, what's missing) and give it to the requester with the draft.
