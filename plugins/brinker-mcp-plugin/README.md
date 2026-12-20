# Brinker MCP Plugin for Claude Code

Connects Claude Code to [Brinker](https://brinker.ai) through the Brinker MCP server (`https://mcp.brinker.ai/mcp`). Claude can then work with your team's data the way Hans does in the dashboard: query and analyze alerts, manage narratives and assets, build reports, and run the team's skills.

## Prerequisites

- [Claude Code](https://code.claude.com/docs) installed
- A Brinker account with access to a team

## Installation

In Claude Code, run `/plugin`, open the **Marketplaces** tab, choose **+ Add Marketplace** and enter `https://github.com/brinker-ai/brinker-mcp`, then install `brinker-mcp-plugin`.

Or from your terminal:

```bash
claude plugin marketplace add https://github.com/brinker-ai/brinker-mcp.git
claude plugin install brinker-mcp-plugin@brinker-mcp
```

## Sign in

The first time the plugin connects, Claude Code opens your browser to sign in to Brinker. Use the same account you use for the dashboard (Google or email and password). The token is cached locally, so you only sign in again when it expires.

If you aren't prompted, run `/mcp` and select the `brinker` server to start the sign-in.

You can work in any Brinker team you belong to. Every request names its team: Claude gets the list of your teams first and asks which one you mean if that isn't clear.

## What Claude can do

The plugin gives Claude the same tools Hans uses, except `show_chart`, which only renders in the dashboard chat, and the AI image and video generators. For example:

> "What are people saying about our CEO this week?"

> "Which narratives grew fastest in the last 7 days, and who amplified them?"

> "Add a monitored asset for our new product name."

> "Build a report on the election narratives and add a sentiment widget."

### Skills

Brinker's workflows come as skills: playbooks for things like querying alerts, amplification forensics, report authoring and narrative takedowns. Your team's own skills, the ones saved in the dashboard or with Hans, are included too.

The server sends the list of built-in skills when Claude connects, Claude asks for your team's own when it starts working in a team, and it loads a skill's full instructions when a request matches it. Skills live on the server, so a skill your team adds or edits shows up without updating the plugin.

The plugin adds one skill of its own, `brinker`, which tells Claude how to start: list your teams, pick one, and load the matching skill.

## Updating

```bash
claude plugin marketplace update brinker-mcp
```

## Troubleshooting

### Sign-in fails or the token is rejected

Run `/mcp`, select the `brinker` server, clear its authentication, then sign in again.

### "User has no configured team"

The account you signed in with isn't a member of a Brinker team. Sign in with the account you use for the dashboard, or ask your team admin to add you.

## Data

The plugin itself runs no code and stores nothing. It tells Claude Code where the Brinker MCP server is (`https://mcp.brinker.ai/mcp`) and adds one skill, `brinker`, with the steps for working with it.

When Claude calls a Brinker tool, the tool's name and arguments go to that server, signed with your Brinker account, and the result comes back into your conversation. Brinker logs each call (your account, the team, the tool and its arguments, and the app that made it) for security and usage tracking. Your conversation itself is not sent to Brinker.

Tools that write (creating assets, editing reports, sending email, publishing a post) change your team's real data.

- Privacy policy: https://www.brinker.ai/privacypolicy
- Terms: https://www.brinker.ai/terms

## Support

Email support@brinker.ai.
