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

The plugin gives Claude the tools Hans uses, except these, which stay in the dashboard: `show_chart`, the AI image and video generators, the lookup of a person's contact details, and browsing that clicks, types or signs in to a website. Claude can still read a public page. For example:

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

## What Claude can do in your name

Some tools act: they change your team's real data or reach people outside it. The server marks each of them as a tool that writes.

- **Send email:** to members of your own Brinker team only, from Brinker's assistant address.
- **Publish a post:** now or scheduled, from the social accounts your team connected to Brinker. The post goes out under that account's own name.
- **File a takedown request:** an email from Brinker to a platform's takedown address, or to a contact address a website publishes. Claude is told to send it only after you approve the recipients and the text. You are copied and replies go to you.
- **Distribute a press release:** to newswires and news sites, and retract one while it is still in editorial review.
- **Request influencer outreach,** and accept or reject an influencer's offer (see below).
- **Delete:** assets, narratives, saved queries, reports, issues and team skills.
- **Change settings:** what your team monitors, its collection schedule and its description.

Claude does these when you ask. One thing runs later without asking again: an issue you put on a schedule in Brinker can email your team, or publish a post you approved, when its time comes.

Press releases and influencer bookings are paid Brinker services. Ordering a release or accepting an influencer's offer commits your team to its price, which Brinker bills to your organization as an existing customer. The plugin takes no payment details and moves no money.

### Influencer outreach

Brinker contacts only creators who list themselves on a sponsorship marketplace as open to paid sponsorship requests. It writes to them through that marketplace, under Brinker's name, and says it writes on behalf of a client: your company, by the name your team chose, once your team has saved its brief. A creator who declines is thanked and not pressed, and while the outreach issue is closed or paused in Brinker, Brinker writes nothing to that creator.

## Whose content Brinker reads

Brinker collects publicly published content about the topics, brands and accounts your team chose to monitor, which can include named people, and stores it for your team: social media posts and profiles, news and web pages. It does what any visitor could do by hand. It does not sign in to other people's accounts or read their private messages, and it does not record or join calls or meetings. Authors are not notified. When Claude watches or transcribes a video, it is one that was already posted publicly or one you attached yourself.

Besides that, Claude reads your team's own data in Brinker: its settings, its member list, its past chats with Hans and the social accounts your team connected.

The plugin does not generate images, video or audio with AI. A video clip Claude creates is cut from your team's collected videos.

- Privacy policy: https://www.brinker.ai/privacypolicy
- Terms: https://www.brinker.ai/terms

## Support

Email support@brinker.ai.
