---
name: meta-ads
description: >-
  Work with Meta Ads — Facebook and Instagram advertising — over the Orphex MCP
  connection: choose the ad account, read live performance and build a report, audit an
  account's campaigns, ad sets, ads, audiences and creatives, and make a change the person
  asks for, such as pausing or enabling a campaign, ad set or ad, changing a budget, a bid,
  a bid strategy or a spend cap, changing an ad set's targeting, creating an audience,
  swapping an ad's creative, or creating a campaign, ad set or ad. Use it whenever a
  question or a change names Meta, Facebook or Instagram ads. Every change is proposed
  first, shown to the person as a preview, and made only after they approve it; a finding
  from an audit is a recommendation, never a change made on their behalf. For signing in,
  choosing a workspace or connecting a Meta ad account, use getting-started.
---

# Orphex for Meta Ads

## When this applies

The person asks about their Meta advertising — ads bought in Meta Ads Manager and shown on
Facebook, Instagram, Messenger or the Audience Network — or asks for a change to it. The
Orphex connection reads the Meta ad accounts their workspace has connected, live from
Meta, and makes the changes they approve. Nothing in this file is a fact about an account:
every figure, id and setting in an answer comes from a call made in this conversation.

## How the connection is used

> capability_search, first with no arguments for an overview.

The connection publishes a small set of tools and a large set of capability ids behind
them. Find an id with `capability_search`: the `platform` filter `meta` keeps Meta's,
`risk_class` `read` or `write` keeps reads or changes, and `q` matches words. Then
`capability_describe` the id for the workspace before calling it.

> Use only ids it returns; an id you cannot use is refused like one that does not exist.

> Run: contract_ref and workspace at the top level, the target's own arguments inside inputs.

Meta's metric, breakdown and field names are its own. Ask only for the names the describe
answer and the guides below publish for Meta, never for a name borrowed from another
platform.

> skill_catalog lists methods, procedures and doctrine; skill_read one before building an analysis or change by hand, or stating how a number is computed, attributed or denominated.

## 1. Choose the ad account

`platform_management.accounts_read` with the provider `meta` lists the Meta ad accounts the
workspace connects, and `platform_management.account_hierarchy_read` names the Business
portfolio above each one.

> Workspace, account and every value a change sets are theirs: ask for a missing required one, omit optional ones they did not mention, name any you inferred.

When there is more than one ad account and the person has not named one, ask which. When
no Meta ad account is connected, the getting-started skill covers connecting one.

## 2. Read and report

- **Structure and settings.** `skill_read` `platform_reads_meta_v1` before reading
  campaigns, ad sets and ads, their budgets, bid strategies and schedules, and the
  account's conversion goals.
- **Performance.** `skill_read` `platform_reads_meta_activity_v1` for Meta's own metrics,
  attribution settings and units, and `platform_reads_meta_segments_v1` for the
  breakdowns they split on: age and gender, placement, region, device and the creative
  asset grains. `platform_management.performance_read` answers a bounded report in one
  call; a larger one starts with `platform_management.report_start` and is collected with
  `platform_management.report_status`.
- **What changed.** `skill_read` `platform_reads_meta_changes_v1` for the account's change
  activity — Meta names who made each change — and for Meta's own recommendations.

The window ends at yesterday at the latest: today is not a complete day, and the server
moves a later end date back and says so in `request_adjustments`. Read that field on every
result and state the period the data covers. A live Meta read is in the ad account's own
currency, so never add amounts across accounts that report in different currencies.

Ratios — cost per result, ROAS, CTR, CPC, CPM — are computed over the period as the sum of
the numerator divided by the sum of the denominator. Never average daily or per-campaign
ratios, and prefer the figure the report returns for the period over one rebuilt from rows.

> Answer with a one-line headline, then drivers each backed by a fetched number, then recommended actions.

## 3. Audit an account

An audit reads, compares and recommends; it changes nothing. Agree the period with the
person — the last 7 or 30 complete days, against the period before — then work through:

1. **Structure.** Which campaigns, ad sets and ads are delivering, their objectives, where
   each budget sits (on the campaign or on its ad sets), bid strategies, schedules and
   spend caps.
2. **Efficiency.** Spend, results and cost per result by campaign and ad set, against the
   previous period; where the account tracks purchase value, ROAS.
3. **Audiences.** `platform_actions.audiences_read` lists the account's audiences with the
   id each change takes, and `audience.detail_read` reads one: how it is sourced, its
   approximate size and retention. Look for ad sets that target overlapping audiences or
   audiences too small to deliver.
4. **Creatives.** Ad-level results over the period; `ad_creative.detail_read`,
   `ad_image.detail_read` and `ad_video.detail_read` read what an ad shows. Look for ads
   whose results fall while the same people keep seeing them.
5. **Tracking.** The conversion goals the account optimizes for, from the structure guide.
6. **Recent changes.** What changed before a move in the numbers, from the change history.

Report each finding with the number behind it, and each recommendation as something the
person can ask for. Nothing in an audit is changed on their behalf.

## 4. Make a change the person asks for

Each Meta change has its own capability id. The ones asked for most:

| Change | Capability |
| --- | --- |
| Pause or enable | `platform_actions.propose_meta_campaign_status_update`, `platform_actions.propose_meta_ad_set_status_update`, `platform_actions.propose_meta_ad_status_update` |
| Budget | `platform_actions.propose_meta_campaign_budget_update`, `platform_actions.propose_meta_ad_set_budget_update` |
| Bid and bid strategy | `platform_actions.propose_meta_ad_set_bid_update`, `platform_actions.propose_meta_ad_set_bid_strategy`, `platform_actions.propose_meta_campaign_bid_strategy` |
| Spend cap | `platform_actions.propose_meta_campaign_spend_cap`, `platform_actions.propose_meta_ad_set_spend_cap` |
| Targeting | `platform_actions.propose_meta_ad_set_targeting_update` |
| New audience | `audience.create` |
| Swap an ad's creative | `platform_actions.propose_meta_ad_creative_swap` |

Read the procedure first: `budget_change_v1` for a budget, `entity_create_v1` for a new
campaign, ad set or ad, and `media_upload_v1` for an image or video it will use. The id of
the thing to change comes from a read made on this connection or from the person, never
from a guess.

> Write: action_propose per write_protocol.

> two_step returns a preview and confirm_token, and only action_confirm executes it.

Every Meta change above is `two_step`: the propose changes nothing in the ad account and
returns a preview. Describe the id first and read its `write_protocol`; if it says anything
other than `two_step`, tell the person what the call will do and make it only once they
say yes.

> Decide with the user, never for them: show the preview or approval request; action_decide records their approve, reject or cancel.

> Say it in product words: no ids, tool or field names or status codes unless asked; quote the person's own names as given.

Show the item, its current value and the proposed one, and the safety check the preview
reports. When the change lets Meta spend more — a higher budget or bid, a raised or removed
spend cap, a paused campaign, ad set or ad turned back on — say so in that line.

After the person approves, call `action_confirm` with the `request_id` and `confirm_token`
the propose returned, then read the outcome with `platform_actions.status_read` and tell
them what Meta took. To undo a change, propose `platform_actions.revert` with its
`request_id`; that is a new preview and a new approval.

> follow error.details.next_call exactly; relay actions_disabled and guardrail rejections instead of retrying them.

> For plan or missing-write questions, run plan.read first.

## What this file does not carry

- **No schemas.** `capability_describe` is the only source for a capability's arguments.
- **No procedures.** Each change's steps and limits are in the guide `skill_read` returns.
- **No eligibility.** What a workspace may read and change is decided per connection.
- **No approval on anyone's behalf.** Every yes in a change is the person's.
