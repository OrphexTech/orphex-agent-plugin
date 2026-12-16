<div align="center">

<img src="https://raw.githubusercontent.com/OrphexTech/orphex-agent-plugin/main/plugins/google-ads/.claude-plugin/icon.png" alt="Orphex logo" width="96">

# Google Ads by Orphex

**Ask Claude about your Google Ads accounts — Search, Shopping and Performance Max — and
make changes only after you approve them.**

</div>

## What it does

Google Ads by Orphex connects Claude to your Orphex account and the Google Ads accounts
your Orphex workspace has connected. With it, Claude can:

- **Choose the account** you mean, across the accounts and manager accounts your
  workspace connects.
- **Read live performance and build reports** from Google's own numbers: cost,
  conversions, CPA, ROAS, and breakdowns by device, location, demographics and more.
- **Audit an account**: campaign structure, budgets and bidding, search terms,
  Performance Max asset groups, conversion goals, recent changes and Google's own
  recommendations, with each finding backed by a number.
- **Review search terms and add negative keywords**: find the terms that spend without
  converting, in Search, Shopping and Performance Max campaigns, and exclude the ones you
  choose.
- **Make a change you ask for**: pause or enable a campaign, ad group, ad or keyword,
  change a budget, a bidding strategy or a bid, attach a negative keyword list, or change
  a Performance Max asset group, its assets or its signals. Claude shows you a preview
  first and makes the change only after you approve it.

## Install

In Claude Code, install the plugin from the Orphex marketplace:

```
/plugin install orphex-google-ads --marketplace OrphexTech/orphex-agent-plugin
```

On Claude Code releases before 2.1.275, add the marketplace first, then install from it:

```
/plugin marketplace add OrphexTech/orphex-agent-plugin
/plugin install orphex-google-ads@orphex
```

The first Orphex call opens your browser on the Orphex sign-in page. Claude Code receives
the sign-in on port 33418 of your machine, so that port has to be free while you sign in.

## Example prompts

Replace the names below with your own campaigns and accounts. Each one names the skill
that handles it.

- "Set up Google Ads by Orphex and show me which accounts you can see." — sign-in,
  workspace and account selection, handled by `getting-started`.
- "How did our Google Ads campaigns do last week compared with the week before?" — a
  report from Google's live numbers, built with `google-ads`.
- "Which search terms spent money last month without a conversion? Suggest negative
  keywords." — a search-term review by `google-ads`; it recommends, and adds a negative
  only when you approve it.
- "How are the asset groups in our Performance Max campaign performing?" — an asset group
  report by `google-ads`.
- "Raise the daily budget of the 'Search - Brand' campaign from 50 to 60, and show me the
  change first." — a change made by `google-ads` only after you approve its preview.

## What the plugin contains

- Two skills, written as plain Markdown instructions:
  - `getting-started` — signing in to Orphex, finding what the connection reaches,
    choosing the workspace, connecting a Google Ads account, and how a change is previewed
    and approved.
  - `google-ads` — choosing the account, reading and reporting on performance, auditing
    an account, reviewing search terms, adding negative keywords, working with
    Performance Max, and making the changes you ask for.
- One remote MCP server entry, `orphex`.

It contains no hooks, commands, agents, scripts or executables, installs no packages, and
runs no code on your machine.

## Changes spend real money

This plugin can change your live Google Ads campaigns. A higher budget or bid, a looser
bidding target, or a paused campaign, ad group, ad or keyword turned back on lets Google
spend and charge more. Nothing changes in your Google Ads account until you approve the
preview: Claude proposes the change, the Orphex server answers with the item, its current
value, the proposed one and the result of its safety checks, and only after your approval
does Claude confirm it, with a one-time token bound to that preview. Undoing a change is a
new proposal that you approve the same way.

Changes run only where Orphex allows them: your Orphex plan has to include changes, the
workspace has to have them switched on, and your Orphex account needs an editor role in
that workspace. Orphex's safety checks can refuse a change, for example a budget step
larger than one change may take. Where changes are not available, Claude tells you what
the server says and changes nothing.

## What it connects to

The plugin connects to exactly one endpoint, over HTTPS:
`https://api.orphex.co/api/interaction-gateway/v1/mcp`.

Sign-in uses OAuth through Orphex's Auth0 tenant at `https://auth.orphex.co/`: your browser
opens the Orphex sign-in page and you log in with your own Orphex account. Your Google
sign-in stays in Orphex; the plugin carries no password, API key or client secret.

The requests Claude makes on your behalf — which capability to run, the workspace, and
arguments such as dates and metrics — go only to the Orphex endpoint above, and the results
come back from it. Access is limited to the workspaces your Orphex account can already see.
The plugin itself collects nothing, stores nothing and sends no telemetry.

## Privacy

Orphex's privacy policy is at
[https://orphex.co/en/privacy-policy](https://orphex.co/en/privacy-policy).

## Requirements

An Orphex account with at least one workspace, and a Google Ads account connected to it.
Accounts and platform connections are managed at [mcp.orphex.co](https://mcp.orphex.co/).

## Support

Questions and problems: [support@orphex.co](mailto:support@orphex.co).

## License

Copyright 2026 Orphex. Licensed under the Apache License, Version 2.0; see `LICENSE`.
Google Ads and Performance Max are trademarks of Google LLC. This plugin is made by Orphex
and is not affiliated with or endorsed by Google.
