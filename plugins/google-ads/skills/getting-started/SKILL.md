---
name: getting-started
description: >-
  Get started with Orphex for Google Ads: sign in to Orphex, see what the connection
  reaches, choose the workspace, connect a Google Ads account when none is connected, and
  learn how a change is previewed and approved before anything runs. Use it on the first
  request of a session, when the person asks what this plugin can do or how to set it up,
  when the Orphex server is not signed in, when no workspace or no Google Ads account is
  found, or when a change is refused because the plan or the workspace does not allow
  changes. For reading, auditing or changing a Google Ads account, use google-ads.
---

# Getting started with Orphex for Google Ads

## What this plugin is

Orphex for Google Ads connects this assistant to the person's Orphex account through one
MCP server, `orphex`. Orphex holds the connection to Google Ads: the person's Google
sign-in stays in Orphex, and the assistant reaches Google Ads only through the capabilities
Orphex publishes for their workspace. The plugin itself runs nothing on the person's
machine.

## 1. Sign in

The first call to the `orphex` server asks for sign-in. The person signs in with their own
Orphex account in the browser window that opens; in Claude Code, the server's entry in the
`/mcp` menu starts sign-in again when it is needed. Never ask the person for a password, an
API key or a token, and never accept one pasted into the conversation: the sign-in is the
only credential the connection uses.

Someone without an Orphex account creates one at mcp.orphex.co, then signs in.

## 2. See what the connection reaches

> capability_search, first with no arguments for an overview.

The overview counts what this connection reaches by family and by platform. Check that
`google` is among the platforms: it is there once the workspace connects a Google Ads
account. What is open differs per workspace, so run the overview again after switching to
another one.

> Use only ids it returns; an id you cannot use is refused like one that does not exist.

> skill_catalog lists methods, procedures and doctrine; skill_read one before building an analysis or change by hand

## 3. Choose the workspace

Describe `workspaces.list` and run it with `run_read` to see the workspaces this connection
is bound to. With more than one, ask the person which to work in, and name it on every
call after that.

> Run: contract_ref and workspace at the top level, the target's own arguments inside inputs.

## 4. Connect a Google Ads account

When the overview shows no `google`, or `platform_management.accounts_read` with the
provider `google` lists no account, the workspace has not connected one yet.

> Connect: workspace_connect_link gives the pages to connect a platform or add a workspace.

Call `workspace_connect_link` and give the person the workspace's Google sign-in link. They
open it and sign in with Google in their own browser; the assistant never signs in to
Google for them. After that, `workspaces.connectable_ad_accounts_read` lists the accounts
that sign-in reaches, with the manager accounts holding them, and marks the ones the
workspace already connects. Connecting the accounts the person picks is a change,
`ad_account.bind`, proposed and approved like any other change below.

## 5. How a change runs

Reading and reporting never change anything. A change happens only when the person asks
for one, and always in the same steps:

> Write: action_propose per write_protocol.

> two_step returns a preview and confirm_token, and only action_confirm executes it.

1. **Propose.** Find the change's capability, describe it and propose it. The propose
   changes nothing in the account: it returns a preview of the item, its current value,
   the proposed one and the result of Orphex's safety checks.
2. **The person decides.** Show the preview in one or two plain lines and wait for their
   answer.

   > Decide with the user, never for them: show the preview or approval request; action_decide records their approve, reject or cancel.

3. **Confirm.** Only after they approve, call `action_confirm` with the `request_id` and
   `confirm_token` the propose returned. The token is bound to that one preview and expires
   about 15 minutes after the propose; a different value is a new proposal and a new yes.
4. **Outcome.** Read the result with `platform_actions.status_read` and tell the person what
   Google Ads took, including any part that did not go through.
5. **Undo.** `platform_actions.revert` previews undoing a change that went through; it is
   approved and confirmed like any other change.

> pending_actions lists the requests awaiting a decision.

Changes can spend real money: a higher budget or bid, or a paused campaign turned back on,
lets Google Ads charge more. Say so in the preview line whenever a change does that.

## When a change is refused

Changes run only where Orphex allows them: the Orphex plan has to include changes, the
workspace has to have them switched on, and the person's Orphex account needs an editor
role in that workspace. Orphex's safety checks can also refuse a change, such as a budget
step larger than one change may take.

> For plan or missing-write questions, run plan.read first.

> follow error.details.next_call exactly; relay actions_disabled and guardrail rejections instead of retrying them.

Pass the server's sentence on as it reads, and change nothing. A smaller change is a new
proposal the person approves, never a way around a check.

## What to try first

- "Which Google Ads accounts can you see, and which campaigns are serving in each?"
- "How did our Google Ads campaigns do last week compared with the week before?"
- "Which search terms spent money last month without a conversion?"
- "Pause the 'Brand - TR' campaign, and show me the change first."
