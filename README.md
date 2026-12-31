<div align="center">

<img src="https://raw.githubusercontent.com/OrphexTech/orphex-agent-plugin/main/.claude-plugin/icon.png" alt="Orphex logo" width="96">

# Orphex MCP

**Ask your AI assistant about your ad accounts — spend, ROAS and campaigns across Google Ads,
Meta, TikTok and 40+ more platforms — and make changes only after you approve them.**

Remote MCP server and plugin for Claude, ChatGPT, Cursor, Gemini CLI and other AI assistants.

</div>

<div align="center">

[![Claude](https://img.shields.io/badge/Claude-111111?style=for-the-badge)](#claude-code)
[![ChatGPT / Codex](https://img.shields.io/badge/ChatGPT_%2F_Codex-111111?style=for-the-badge)](#codex-and-chatgpt)
[![Cursor](https://img.shields.io/badge/Cursor-111111?style=for-the-badge)](https://cursor.com/link/mcp/install?name=orphex&config=eyJ1cmwiOiJodHRwczovL2FwaS5vcnBoZXguY28vYXBpL2ludGVyYWN0aW9uLWdhdGV3YXkvdjEvbWNwIn0=)
[![Gemini CLI](https://img.shields.io/badge/Gemini_CLI-111111?style=for-the-badge)](#gemini-cli)
[![Other MCP](https://img.shields.io/badge/Other_MCP-111111?style=for-the-badge)](#manual-mcp-setup)

[![Latest release](https://img.shields.io/github/v/release/OrphexTech/orphex-agent-plugin?style=flat-square&label=release&color=F97316)](https://github.com/OrphexTech/orphex-agent-plugin/releases/latest)
[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-lightgrey?style=flat-square)](LICENSE)

[Quick start](#quick-start) · [What you can do](#what-you-can-do) · [Manual setup](#manual-mcp-setup) · [Security](#security)

</div>

## Quick start

You need an Orphex account with at least one workspace. Every client signs you in with that
account on the Orphex sign-in page, in your browser; there is no API key to paste.

| Client | Get started |
| --- | --- |
| **Claude Code** | Run `/plugin marketplace add OrphexTech/orphex-agent-plugin`, then `/plugin install orphex@orphex`. [Details](#claude-code) |
| **Claude apps** | Connect Orphex in claude.ai or Claude Desktop with the [Claude setup steps](https://mcp.orphex.co/support). [Details](#claude-apps) |
| **Cursor** | [Add Orphex to Cursor](https://cursor.com/link/mcp/install?name=orphex&config=eyJ1cmwiOiJodHRwczovL2FwaS5vcnBoZXguY28vYXBpL2ludGVyYWN0aW9uLWdhdGV3YXkvdjEvbWNwIn0=) in one click, then sign in. [Details](#cursor) |
| **Gemini CLI** | Run `gemini extensions install https://github.com/OrphexTech/orphex-agent-plugin`, then `/mcp auth orphex`. [Details](#gemini-cli) |
| **Codex and ChatGPT** | Install from OpenAI's plugin directory once Orphex is listed there. [Details](#codex-and-chatgpt) |
| **Other MCP clients** | Add the remote MCP URL and sign in. [Manual setup](#manual-mcp-setup) |

Try this first:

> Using Orphex, how did our spend and ROAS change last week compared with the week before,
> platform by platform, and what drove the biggest change?

## What you can do

Ask in your own words; the plugin's skills pick the prepared method, report template or live
read that fits the question.

| Capability | Try asking |
| --- | --- |
| Performance analysis | "Why did our CPA on Google Ads go up last week compared with the week before?" |
| Reports | "Build the monthly performance report for October, with an executive summary." |
| Live platform reads | "Which of our Meta campaigns are active right now, and what budget is each one on?" |
| Change history | "What changed in our Google Ads account this week, and who made each change?" |
| Approval-first changes | "Pause the 'Black Friday Prospecting' campaign on Meta, and show me the preview before you apply it." |
| Pacing and anomalies | "Are any campaigns pacing to overspend this month, or showing an unusual drop in conversions?" |

**Platforms:** ad platforms such as Google Ads, Meta, TikTok, LinkedIn, Pinterest,
Snapchat, X Ads, Reddit, Apple Ads, Microsoft Ads and Amazon Ads; analytics and app
measurement such as Google Analytics 4, Merchant Center, AppsFlyer, Adjust, Singular and
Firebase; stores and marketplaces such as Shopify, Amazon seller, Trendyol, Hepsiburada and
n11; and CRM and messaging tools such as Klaviyo, Braze, Netmera and Pipedrive — more than
forty in all. Which of them a workspace reaches depends on what it has connected in
Orphex.

## Manual MCP setup

Orphex is a remote MCP server. In an MCP client that takes a server URL, add this one as a
Streamable HTTP server and sign in with your Orphex account when the client asks:

```text
https://api.orphex.co/api/interaction-gateway/v1/mcp
```

Sign-in uses OAuth in your browser, never an API key. Orphex admits a known list of clients
and does not accept dynamic client registration, so if your client cannot complete sign-in,
write to [support@orphex.co](mailto:support@orphex.co).

### Claude Code

Add this repository as a plugin marketplace, then install the plugin from it:

```
/plugin marketplace add OrphexTech/orphex-agent-plugin
/plugin install orphex@orphex
```

The first Orphex call opens your browser on the Orphex sign-in page. Claude Code receives
the sign-in on port 33418 of your machine, so that port has to be free while you sign
in. To pick up a newer release later, run `/plugin marketplace update orphex`.

### Claude apps

In claude.ai or Claude Desktop, connect Orphex by following the Claude setup steps at
[https://mcp.orphex.co/support](https://mcp.orphex.co/support).
To upload the plugin to a Claude app, use the `orphex-vX.Y.Z.zip` attached to the
[latest release](https://github.com/OrphexTech/orphex-agent-plugin/releases/latest).

### Cursor

[Add Orphex to Cursor](https://cursor.com/link/mcp/install?name=orphex&config=eyJ1cmwiOiJodHRwczovL2FwaS5vcnBoZXguY28vYXBpL2ludGVyYWN0aW9uLWdhdGV3YXkvdjEvbWNwIn0=)
opens Cursor and offers to install the Orphex connection; the first call opens your browser
on the Orphex sign-in page. The same link as a Cursor deeplink is
`cursor://anysphere.cursor-deeplink/mcp/install?name=orphex&config=eyJ1cmwiOiJodHRwczovL2FwaS5vcnBoZXguY28vYXBpL2ludGVyYWN0aW9uLWdhdGV3YXkvdjEvbWNwIn0=`.
This repository is also laid out as a Cursor plugin, with its manifest in
`.cursor-plugin/plugin.json`, so Cursor reads the nine skills from it as well.

### Gemini CLI

Install this repository as a Gemini CLI extension, restart Gemini CLI, and sign in from
inside it:

```
gemini extensions install https://github.com/OrphexTech/orphex-agent-plugin
/mcp auth orphex
```

The extension names Orphex's public sign-in client itself, so your `settings.json` needs no
edit. The browser opens on the Orphex sign-in page, and Gemini CLI receives the sign-in on
port 7777 of your machine, so that port has to be free while you sign in. The extension loads
the nine skills too.

### Codex and ChatGPT

OpenAI's plugin directory is shared by ChatGPT and Codex. Once Orphex is listed there,
install it in Codex CLI by running `codex` and then `/plugins`, and in ChatGPT from the same
directory. The OpenAI build of this plugin is on this repository's `openai` branch.

## What the plugin contains

Orphex is an advertising-analytics platform. This plugin teaches Claude how to work
with an Orphex connection: how to find the right capability before calling it, how to
address a workspace, how to read the metric vocabulary before the numbers, and which
prepared method answers a question about spend, ROAS, conversions, pacing or anomalies
across the ad, analytics and commerce platforms a workspace has connected. It also
carries the approval-first flow for making a change you ask for, such as a budget, a
bid or a campaign's status: Claude shows you a preview, waits for your approval, and
only then makes the change.

- Nine skills, written as plain Markdown instructions:
  - `orphex-actions` — makes a change you ask for, such as pausing or enabling a
    campaign, changing a budget or a bid, creating a campaign, ad set or ad, adding
    negative keywords, uploading media, changing Tag Manager, GA4, Merchant Center,
    Singular or Insider catalog settings, changing a price, stock or promotion in a store
    or marketplace, sending a push, email or in-app message to your customers, updating a
    CRM or ERP record, or undoing an earlier change, through the approval-first flow
    described below.
  - `orphex-action-procedures` — routes a change that has a step-by-step procedure of
    its own, such as adding a user to a Merchant Center account or installing a tag
    through Tag Manager, to that procedure, which `orphex-actions` then follows through
    the same approval-first flow.
  - `orphex-ad-platform-reads` — routes a question that names one ad platform, such as
    Google Ads, Meta or TikTok, to the guide for that platform's own live reads.
  - `orphex-agents-routines` — routes setting up or running Orphex's agents and routines,
    such as choosing which checks to schedule or running the ones due now, to the guide
    for it. A subscription or an agent is changed by `orphex-actions`, through the same
    approval-first flow.
  - `orphex-analyst` — answers questions about what the numbers are, why they moved
    and what to do about it, and routes each one to the prepared method that fits.
  - `orphex-messaging-procedures` — routes a change on an email, push, SMS or
    customer-engagement platform, such as scheduling a Braze send or building a Brevo
    automation, to that platform's step-by-step procedure, which `orphex-actions` then
    follows through the same approval-first flow.
  - `orphex-platform-actions` — routes a change you ask for on one named platform, such
    as a Trendyol price or an Amazon inbound plan, to the guide for that platform's own
    changes, which `orphex-actions` then makes through the same approval-first flow.
  - `orphex-platform-reads` — routes a question that names one other platform, whether an
    analytics, store, marketplace, CRM, messaging or payment platform, to the guide for
    that platform's own live reads.
  - `orphex-reporting` — builds a report, such as a weekly or monthly performance
    report, an executive summary or an account review, by filling one of the report
    templates the workspace can use.
- One remote MCP server entry, `orphex`.

It contains no hooks, commands, agents, scripts or executables, installs no packages,
and runs no code on your machine.

These skills work through the Orphex connection. For portable marketing-analysis skills
that work from exports you supply and use an Orphex connection when one is present, see
[Orphex Agent Skills](https://github.com/OrphexTech/agent-skills).

## Example prompts

Replace the names below with your own campaigns and workspaces. Each one names the skill
that handles it.

- "Why did our ROAS on Meta drop last week compared with the week before?" — an
  analysis, answered with the `orphex-analyst` method from read-only calls.
- "Build the monthly performance report for September." — a report, built by
  `orphex-reporting`, which starts from a prepared report template when the workspace
  has one.
- "Which of our TikTok campaigns are active right now, and what budget is each one
  on?" — a live read from the platform itself, routed by `orphex-ad-platform-reads` to
  the TikTok guide.
- "Which orders came into our Trendyol store today?" — a live read from the store
  itself, routed by `orphex-platform-reads` to the Trendyol guide.
- "Who paused my Google Ads campaigns this week?" — a read of what changed, combining
  the platform's own change log with changes made through Orphex, routed by
  `orphex-analyst`.
- "Which routines should we set up for this workspace?" — a suggestion made from the
  connected platforms and recent account changes, routed by `orphex-agents-routines` to
  the setup guide; nothing is set up until you approve its preview.
- "Set the price of SKU 'TS-042' in our Trendyol store to 249.90, and show me the change
  first." — a change on one named platform, routed by `orphex-platform-actions` to the
  Trendyol change guide and made by `orphex-actions` after you approve the preview.
- "Add ayse@example.com to our Merchant Center account as a standard user." — a change
  with a step-by-step procedure of its own, routed by `orphex-action-procedures` to the
  Merchant Center account procedure and made by `orphex-actions` after you approve the
  preview.
- "Schedule the 'Winter Sale' Braze campaign for Friday at 10:00." — a change on a
  messaging platform, routed by `orphex-messaging-procedures` to the Braze scheduling
  procedure and made by `orphex-actions` after you approve the preview.
- "Raise the daily budget of the 'Summer Sale' Meta campaign from 100 to 120, and show
  me the change before you apply it." — a change, made by `orphex-actions`: Claude shows
  the before-and-after preview and applies it only after you approve.

## Security

### How changes are made

Answering questions and building reports use read-only calls. A change happens only when
you ask for one, and the `orphex-actions` skill tells Claude to take the same steps every
time:

1. **Propose.** Claude finds the change on the Orphex server, reads its procedure there
   and proposes it. For most changes the proposal changes nothing: the server answers
   with a preview of the item, its current value and the proposed one, and the result of
   its safety checks.
2. **Your decision.** Claude shows you the preview and waits for your answer. The skill
   tells Claude to go ahead only on your approval and never to approve on your behalf.
3. **Change.** Only after you approve does Claude confirm the change, with a one-time
   token bound to the preview you saw, so what runs is what you approved. The token
   expires about 15 minutes after the proposal.
4. **Outcome.** Claude reads the result back from the change request's own status and
   tells you what happened, including any part that did not go through.

A few changes run in a single call with no separate preview; for those the skill tells
Claude to describe what the call will do and to make it only after you say yes. Undoing a
change is a new proposal that goes through the same preview and approval.

Some changes reach past your ad accounts and cannot be called back once they run: a push,
email or in-app message sent through Braze, Netmera, Firebase or Dengage reaches your
customers, and deleting a user, a segment or a catalog item, or opening a data-erasure
request, removes that data in the platform. A price, stock level or promotion in a store
or marketplace, and a record in a CRM or ERP, change what your customers or your team see
as soon as the change runs. Each of them still runs only after your approval, so read the
preview, or Claude's description of the call, before you say yes.

Changes go only through the Orphex endpoint below, and only where Orphex allows them:
your Orphex plan has to include changes, the workspace has to have them switched on
(they stay off until a workspace admin enables them), and your Orphex account needs an
editor role in that workspace. Orphex's safety checks can refuse a change, for example a
budget step larger than one change may take, and some workspaces require a recorded
approval, sometimes from a second person, before a change can run. Where changes are not
available, Claude tells you what the server says and changes nothing.

### What it connects to

The plugin connects to exactly one endpoint, over HTTPS:
`https://api.orphex.co/api/interaction-gateway/v1/mcp`.

Sign-in uses OAuth through Orphex's Auth0 tenant at `https://auth.orphex.co/`: your
browser opens the Orphex sign-in page and you log in with your own Orphex account. The
plugin carries no password, API key or client secret.

### What data is sent

The requests Claude makes on your behalf — which capability to run, the workspace, and
arguments such as dates and metrics — go only to the Orphex endpoint above, and the
results come back from it. Access is limited to the workspaces your Orphex account can
already see. The plugin itself collects nothing, stores nothing and sends no telemetry.

### Privacy

Orphex's privacy policy is at
[https://orphex.co/en/privacy-policy](https://orphex.co/en/privacy-policy).

## Requirements

An Orphex account with at least one workspace. Accounts and platform connections are
managed at [mcp.orphex.co](https://mcp.orphex.co/).

## Support

Questions and problems: [support@orphex.co](mailto:support@orphex.co).

## About this repository

This repository is published from Orphex's own source by a release workflow, so changes
are not made here and pull requests are not merged. Send problems and suggestions to the
support address above.

## License

Copyright 2026 Orphex. Licensed under the Apache License, Version 2.0; see `LICENSE`.

Meta, Facebook, Instagram and WhatsApp are trademarks of Meta Platforms, Inc. Other names
belong to their owners. Orphex is an independent product and is not affiliated with or
endorsed by them.
