<div align="center">

<img src="https://raw.githubusercontent.com/OrphexTech/orphex-agent-plugin/main/plugins/meta-ads/.claude-plugin/icon.png" alt="Orphex logo" width="96">

# Meta Ads by Orphex

**Ask Claude about your Meta ad accounts — Facebook and Instagram ads — and make changes
only after you approve them.**

</div>

## What it does

Meta Ads by Orphex connects Claude to your Orphex account and the Meta ad accounts your
Orphex workspace has connected. With it, Claude can:

- **Choose the ad account** you mean, across the accounts and Business portfolios your
  workspace connects.
- **Read live performance and build reports** from Meta's own numbers: spend, results,
  cost per result, ROAS, and breakdowns by age, gender, placement, region and device.
- **Audit an account**: campaign structure, budgets and bid strategies, audiences,
  creatives, conversion goals and recent changes, with each finding backed by a number.
- **Make a change you ask for**: pause or enable a campaign, ad set or ad, change a
  budget, a bid, a bid strategy or a spend cap, change an ad set's targeting, create an
  audience, swap an ad's creative, or create a campaign, ad set or ad. Claude shows you a
  preview first and makes the change only after you approve it.

## Install

In Claude Code, install the plugin from the Orphex marketplace:

```
/plugin install orphex-meta-ads --marketplace OrphexTech/orphex-agent-plugin
```

On Claude Code releases before 2.1.275, add the marketplace first, then install from it:

```
/plugin marketplace add OrphexTech/orphex-agent-plugin
/plugin install orphex-meta-ads@orphex
```

The first Orphex call opens your browser on the Orphex sign-in page. Claude Code receives
the sign-in on port 33418 of your machine, so that port has to be free while you sign in.

## Example prompts

Replace the names below with your own campaigns and accounts. Each one names the skill
that handles it.

- "Set up Meta Ads by Orphex and show me which ad accounts you can see." — sign-in,
  workspace and ad account selection, handled by `getting-started`.
- "How did our Meta campaigns do last week compared with the week before?" — a report
  from Meta's live numbers, built with `meta-ads`.
- "Audit our Meta ad account for the last 30 days: structure, audiences and creatives." —
  an audit by `meta-ads`; it recommends and changes nothing.
- "Raise the daily budget of the 'Spring Launch' campaign from 100 to 120, and show me the
  change first." — a change made by `meta-ads` only after you approve its preview.

## What the plugin contains

- Two skills, written as plain Markdown instructions:
  - `getting-started` — signing in to Orphex, finding what the connection reaches,
    choosing the workspace, connecting a Meta ad account, and how a change is previewed
    and approved.
  - `meta-ads` — choosing the ad account, reading and reporting on performance, auditing
    an account, its audiences and creatives, and making the changes you ask for.
- One remote MCP server entry, `orphex`.

It contains no hooks, commands, agents, scripts or executables, installs no packages, and
runs no code on your machine.

## Changes spend real money

This plugin can change your live Meta campaigns. A higher budget or bid, a raised or
removed spend cap, or a paused campaign, ad set or ad turned back on lets Meta spend and
charge more. Nothing changes in your Meta ad account until you approve the preview: Claude
proposes the change, the Orphex server answers with the item, its current value, the
proposed one and the result of its safety checks, and only after your approval does Claude
confirm it, with a one-time token bound to that preview. Undoing a change is a new
proposal that you approve the same way.

Changes run only where Orphex allows them: your Orphex plan has to include changes, the
workspace has to have them switched on, and your Orphex account needs an editor role in
that workspace. Orphex's safety checks can refuse a change, for example a budget step
larger than one change may take. Where changes are not available, Claude tells you what
the server says and changes nothing.

## What it connects to

The plugin connects to exactly one endpoint, over HTTPS:
`https://api.orphex.co/api/interaction-gateway/v1/mcp`.

Sign-in uses OAuth through Orphex's Auth0 tenant at `https://auth.orphex.co/`: your browser
opens the Orphex sign-in page and you log in with your own Orphex account. Your Meta
sign-in stays in Orphex; the plugin carries no password, API key or client secret.

The requests Claude makes on your behalf — which capability to run, the workspace, and
arguments such as dates and metrics — go only to the Orphex endpoint above, and the results
come back from it. Access is limited to the workspaces your Orphex account can already see.
The plugin itself collects nothing, stores nothing and sends no telemetry.

## Privacy

Orphex's privacy policy is at
[https://orphex.co/en/privacy-policy](https://orphex.co/en/privacy-policy).

## Requirements

An Orphex account with at least one workspace, and a Meta ad account connected to it.
Accounts and platform connections are managed at [mcp.orphex.co](https://mcp.orphex.co/).

## Support

Questions and problems: [support@orphex.co](mailto:support@orphex.co).

## License

Copyright 2026 Orphex. Licensed under the Apache License, Version 2.0; see `LICENSE`.
Meta, Facebook and Instagram are trademarks of Meta Platforms, Inc. This plugin is made by
Orphex and is not affiliated with or endorsed by Meta.
