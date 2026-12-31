---
name: google-ads
description: >-
  Work with Google Ads over the Orphex MCP connection: choose the account under its
  manager account, read live performance and build a report, audit campaigns, search
  terms, Performance Max asset groups and conversion goals, and make a change the person
  asks for, such as pausing or enabling a campaign, ad group, ad or keyword, changing a
  budget, a bidding strategy or a bid, adding or removing negative keywords or attaching a
  negative keyword list, or changing a Performance Max asset group, its assets or its
  signals. Use it whenever a question or a change names Google Ads, Search, Shopping or
  Performance Max campaigns. Every change is proposed first, shown to the person as a
  preview, and made only after they approve it; a finding from an audit is a
  recommendation, never a change made on their behalf. For signing in, choosing a
  workspace or connecting a Google Ads account, use getting-started.
---

# Orphex for Google Ads

## When this applies

The person asks about their Google Ads advertising — Search, Shopping, Performance Max,
Display, Demand Gen or video campaigns — or asks for a change to it. The Orphex connection
reads the Google Ads accounts their workspace has connected, live from Google, and makes
the changes they approve. Nothing in this file is a fact about an account: every figure, id
and setting in an answer comes from a call made in this conversation.

## How the connection is used

> capability_search, first with no arguments for an overview.

The connection publishes a small set of tools and a large set of capability ids behind
them. Find an id with `capability_search`: the `platform` filter `google` keeps Google
Ads', `risk_class` `read` or `write` keeps reads or changes, and `q` matches words. Then
`capability_describe` the id for the workspace before calling it.

> Use only ids it returns; an id you cannot use is refused like one that does not exist.

> Run: contract_ref and workspace at the top level, the target's own arguments inside inputs.

Google's metric, segment and field names are its own. Ask only for the names the describe
answer and the guides below publish for Google Ads, never for a name borrowed from another
platform.

> skill_catalog lists methods, procedures and doctrine; skill_read one before building an analysis or change by hand, or stating how a number is computed, attributed or denominated.

## 1. Choose the account

`platform_management.accounts_read` with the provider `google` lists the Google Ads
accounts the workspace connects, and `platform_management.account_hierarchy_read` names the
manager account above each one.

> Workspace, account and every value a change sets are theirs: ask for a missing required one, omit optional ones they did not mention, name any you inferred.

When there is more than one account and the person has not named one, ask which. When no
Google Ads account is connected, the getting-started skill covers connecting one.

## 2. Read and report

- **Structure and settings.** `skill_read` `platform_reads_google_v1` before reading the
  account hierarchy and a campaign's delivery, budget, bidding and policy settings.
- **Performance.** `skill_read` `platform_reads_google_activity_v1` for Google's own
  metrics and reports, and `platform_reads_google_segments_v1` for what they can be broken
  down by. `platform_management.performance_read` answers a bounded report in one call; a
  larger one starts with `platform_management.report_start` and is collected with
  `platform_management.report_status`.
- **Locations, demographics and pages.** `skill_read` `platform_reads_google_criteria_v1`.
- **Conversion goals.** `skill_read` `platform_reads_google_conversions_v1` for the goals
  and conversion actions a campaign counts.
- **What changed.** `skill_read` `platform_reads_google_changes_v1` for the account's
  change history and Google's own recommendations.

The window ends at yesterday at the latest: today is not a complete day, and the server
moves a later end date back and says so in `request_adjustments`. Read that field on every
result and state the period the data covers. A live Google Ads read is in the account's own
currency, so never add amounts across accounts that report in different currencies.

Ratios — CPA, ROAS, CTR, CPC, conversion rate — are computed over the period as the sum of
the numerator divided by the sum of the denominator. Never average daily or per-campaign
ratios, and prefer the figure the report returns for the period over one rebuilt from rows.

> Answer with a one-line headline, then drivers each backed by a fetched number, then recommended actions.

## 3. Search terms and negative keywords

Search and Shopping search terms come from `platform_management.performance_read` on its
search-term route, which the performance guide describes. A Performance Max campaign's
search terms come from `platform_management.pmax_search_terms_read` instead, which also says
whether each term is already excluded. `platform_management.search_term_insight_read` groups
the account's search demand into categories.

A wasted-spend review reads the terms over the period, sorts them by cost, and puts the ones
that spend without converting to the person, with the cost and conversions of each. The
person chooses what to exclude and at which level. Then `skill_read`
`negative_keyword_apply_v1` and follow it: it checks what is already excluded before
proposing anything. `platform_actions.shared_sets_read` lists the account's shared negative
keyword lists, and attaching one to a campaign is a change of its own.

## 4. Performance Max

`skill_read` `platform_reads_google_assets_v1` for how asset groups and the assets inside
them performed. Asset groups, their assets and their audience signals are changed through
their own capabilities in the table below. Performance Max reports by asset group and asset
rather than by keyword, so answer a question about it at those levels.

## 5. Audit an account

An audit reads, compares and recommends; it changes nothing. Agree the period with the
person — the last 7 or 30 complete days, against the period before — then work through:

1. **Structure.** Which campaigns are serving, their types, budgets and bidding
   strategies, and their delivery and policy settings.
2. **Efficiency.** Cost, conversions, CPA and, where conversion value is tracked, ROAS by
   campaign, against the previous period.
3. **Search terms.** Terms that spend without converting, and terms already excluded.
4. **Performance Max.** Asset group results and the assets inside them.
5. **Tracking.** Which conversion goals each campaign counts.
6. **Recent changes and recommendations.** What changed before a move in the numbers, and
   what Google recommends.

Report each finding with the number behind it, and each recommendation as something the
person can ask for. Nothing in an audit is changed on their behalf.

## 6. Make a change the person asks for

Each Google Ads change has its own capability id. The ones asked for most:

| Change | Capability |
| --- | --- |
| Pause or enable | `platform_actions.propose_google_campaign_status_update`, `platform_actions.propose_google_adgroup_status_update`, `platform_actions.propose_google_ad_status_update`, `platform_actions.propose_google_keyword_status_update` |
| Budget | `platform_actions.propose_google_campaign_budget_update` |
| Bidding | `platform_actions.propose_google_campaign_bidding_strategy`, `platform_actions.propose_google_adgroup_bid_update`, `platform_actions.propose_google_keyword_bid_update` |
| Negative keywords | `platform_actions.propose_google_keyword_negative_add`, `platform_actions.propose_google_keyword_negative_remove`, `platform_actions.propose_google_shared_set_attach` |
| Performance Max | `platform_actions.propose_google_asset_group_status_update`, `platform_actions.propose_google_asset_group_asset_add`, `platform_actions.propose_google_asset_group_asset_remove`, `platform_actions.propose_google_asset_group_signal_add` |

Read the procedure first: `budget_change_v1` for a budget, `negative_keyword_apply_v1` for
negative keywords, `entity_create_v1` for a new campaign, ad group or ad, and
`media_upload_v1` for an image or video it will use. The id of the thing to change comes
from a read made on this connection or from the person, never from a guess.

> Write: action_propose per write_protocol.

> two_step returns a preview and confirm_token, and only action_confirm executes it.

Every Google Ads change above is `two_step`: the propose changes nothing in the account and
returns a preview. Describe the id first and read its `write_protocol`; if it says anything
other than `two_step`, tell the person what the call will do and make it only once they
say yes.

> Decide with the user, never for them: show the preview or approval request; action_decide records their approve, reject or cancel.

> Say it in product words: no ids, tool or field names or status codes unless asked; quote the person's own names as given.

Show the item, its current value and the proposed one, and the safety check the preview
reports. When the change lets Google spend more — a higher budget or bid, a looser bidding
target, or a paused campaign, ad group, ad or keyword turned back on — say so in that line.

After the person approves, call `action_confirm` with the `request_id` and `confirm_token`
the propose returned, then read the outcome with `platform_actions.status_read` and tell
them what Google took. To undo a change, propose `platform_actions.revert` with its
`request_id`; that is a new preview and a new approval.

> follow error.details.next_call exactly; relay actions_disabled and guardrail rejections instead of retrying them.

> For plan or missing-write questions, run plan.read first.

## What this file does not carry

- **No schemas.** `capability_describe` is the only source for a capability's arguments.
- **No procedures.** Each change's steps and limits are in the guide `skill_read` returns.
- **No eligibility.** What a workspace may read and change is decided per connection.
- **No approval on anyone's behalf.** Every yes in a change is the person's.
