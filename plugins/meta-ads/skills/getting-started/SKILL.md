---
name: getting-started
description: >-
  Get started with Orphex for Meta Ads: sign in to Orphex, see what the connection reaches,
  choose the workspace, connect a Meta ad account when none is connected, and learn how a
  change is previewed and approved before anything runs. Use it on the first request of a
  session, when the person asks what this plugin can do or how to set it up, when the
  Orphex server is not signed in, when no workspace or no Meta ad account is found, or when
  a change is refused because the plan or the workspace does not allow changes. For
  reading, auditing or changing a Meta ad account, use meta-ads.
---

# Getting started with Orphex for Meta Ads

## What this plugin is

Orphex for Meta Ads connects this assistant to the person's Orphex account through one MCP
server, `orphex`. Orphex holds the connection to Meta: the person's Meta sign-in stays in
Orphex, and the assistant reaches Meta only through the capabilities Orphex publishes for
their workspace. The plugin itself runs nothing on the person's machine.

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
`meta` is among the platforms: it is there once the workspace connects a Meta ad account.
What is open differs per workspace, so run the overview again after switching to another
one.

> Use only ids it returns; an id you cannot use is refused like one that does not exist.

> skill_catalog lists methods, procedures and doctrine; skill_read one before building an analysis or change by hand

## 3. Choose the workspace

Describe `workspaces.list` and run it with `run_read` to see the workspaces this connection
is bound to. With more than one, ask the person which to work in, and name it on every
call after that.

> Run: contract_ref and workspace at the top level, the target's own arguments inside inputs.

## 4. Connect a Meta ad account

When the overview shows no `meta`, or `platform_management.accounts_read` with the provider
`meta` lists no ad account, the workspace has not connected one yet.

> Connect: workspace_connect_link gives the pages to connect a platform or add a workspace.

Call `workspace_connect_link` and give the person the workspace's Meta sign-in link. They
open it and sign in with Meta in their own browser; the assistant never signs in to Meta
for them. After that, `workspaces.connectable_ad_accounts_read` lists the ad accounts that
sign-in reaches and marks the ones the workspace already connects. Connecting the accounts
the person picks is a change, `ad_account.bind`, proposed and approved like any other
change below.

## 5. How a change runs

Reading and reporting never change anything. A change happens only when the person asks
for one, and always in the same steps:

> Write: action_propose per write_protocol.

> two_step returns a preview and confirm_token, and only action_confirm executes it.

1. **Propose.** Find the change's capability, describe it and propose it. The propose
   changes nothing in the ad account: it returns a preview of the item, its current value,
   the proposed one and the result of Orphex's safety checks.
2. **The person decides.** Show the preview in one or two plain lines and wait for their
   answer.

   > Decide with the user, never for them: show the preview or approval request; action_decide records their approve, reject or cancel.

3. **Confirm.** Only after they approve, call `action_confirm` with the `request_id` and
   `confirm_token` the propose returned. The token is bound to that one preview and expires
   about 15 minutes after the propose; a different value is a new proposal and a new yes.
4. **Outcome.** Read the result with `platform_actions.status_read` and tell the person what
   Meta took, including any part that did not go through.
5. **Undo.** `platform_actions.revert` previews undoing a change that went through; it is
   approved and confirmed like any other change.

> pending_actions lists the requests awaiting a decision.

Changes can spend real money: a higher budget or bid, or a paused campaign turned back on,
lets Meta charge more. Say so in the preview line whenever a change does that.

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

- "Which Meta ad accounts can you see, and which campaigns are delivering in each?"
- "How did our Meta campaigns do last week compared with the week before?"
- "Audit our Meta ad account for the last 30 days."
- "Raise the daily budget of the 'Spring Launch' campaign from 100 to 120, and show me the
  change first."
