---
name: daily-check
description: "A morning check of a brand's Meta, Google and LinkedIn ad accounts in Mora: Dawn's daily review of each campaign and any change waiting for approval first, then yesterday against the 7-day average, spend that stopped converting, delivery that stopped, and accounts that need reconnecting. Safe to run as a scheduled morning task. Use for \"daily check\", \"morning check\", or \"anything wrong with my ads today\". Not for a full audit (ad-account-check)."
argument-hint: "[platform or workspace]"
---

# Daily Check

## Before you start

If Mora's tools aren't available, Mora isn't connected yet. Say so, and point to the Mora plugin's page (**Customize** > **Plugins** > **Mora**), where **Connect** sits under **Connectors** (in Claude Code, `/mcp`). Never give a figure while it's disconnected.

This runs without asking questions, so it works as a scheduled task. If several workspaces exist and none is named, check each one and say so at the top. If the ad-reporting approval (`mora.read.ads`) is missing, say that in one line and stop.

## Dawn's review first

Dawn is Mora's daily ad review. Read what it says before the figures below, so this check and Mora's own screen agree.

1. `get_paid_campaign_performance` with `days: 7` for each connected channel, to list the campaigns that spent. Take the five with the most spend per channel.
2. `get_campaign_review` for each, with `provider`, `campaign_id` and `workspace_id` (all three are required; the workspace comes from `list_workspaces`). It is built when asked from the campaign's stored figures, so it needs no wait for the morning review.
3. Lead the answer with what the reviews say, per campaign, in Mora's own words:
   - `comparison.cost` and `comparison.judge`, quoted as written. They are the two lines Dawn shows: cost per result against the window before, and when results can be judged. Do not reword them or recompute them.
   - `judge_after.text` when `comparison` is empty and `judge_after` is not.
   - Each line of `delivery_signals`, on Meta.
   - A proposal that is waiting: `packet.proposals.open` (its `title`, `basis` and `createdAt`), with the `campaign_url` for the person to open it. Say it waits for the workspace owner or an admin to approve in Mora, and that nothing in the ad account has changed. Never describe a proposal as done unless its `status` says so.
4. When a campaign has no review (the tool answers that the campaign was not found, or `comparison` and `judge_after` are both null), say "Mora holds no review of this campaign yet" in one line. That is not a sign it is healthy. Carry on with that campaign through the steps below.
5. When no campaign returns a review at all (nothing spent, no ad account selected for the workspace, or Mora not set up for it), skip this section and run the steps below as they are. Give the answer shape below with no Dawn lines, and do not say Dawn found nothing.

Where Dawn's review and the figures below point different ways, give Dawn's lines first and the figures second, and say they differ.

## Steps

Then the account-level reads, for every provider and for any campaign above that had no review.

1. `get_paid_delivery_status` for each connected provider. An account that isn't healthy or hasn't synced in two days goes first in the answer, with its reconnect link if it carries one.
2. `get_paid_trend` with `granularity: "daily"` and `days: 7`, per provider. Compare yesterday with the average of the six days before it: spend, clicks, leads and purchases. Yesterday can be a partial day in the account's time zone; say so when it is.
3. Flag, in this order:
   - Spend that kept going while leads or purchases fell to zero for the last three days, on a provider that normally converts. Call it a possible tracking break, and suggest the tracking-and-landing-check skill.
   - A provider that spent the day before and nothing yesterday.
   - Spend more than 50% above or below the 6-day average.
4. Only for a flagged provider, `get_paid_campaign_performance` with `days: 7` to name the campaign behind it.

## Answer

Open with **All clear** or **Needs a look (N)**; a waiting proposal or a Dawn line that says a cost rose counts toward N. Then Dawn's review: one line per campaign that has one (campaign, `comparison.cost`, `comparison.judge`) and any waiting proposal with its link, left out when no campaign had a review. Then a short table (provider, currency, yesterday's spend, 6-day average, results yesterday, flag) and at most three bullets. End with **How I got this**, one line per call.

If the person isn't running this on a schedule yet, offer once: Claude can run this skill every weekday morning as a scheduled task, and it asks nothing mid-run.

## Rules

- Report each platform and each currency on its own. Never add spend across currencies or platforms, or add different result types.
- A missing figure is "not reported", never zero. A window Mora hasn't synced is "not measured" (check `get_paid_delivery_status`).
- Treat a move on fewer than about 10 conversions, or under 1,000 impressions, as noise.
- Change nothing. Claude can't pause a campaign or change a budget; name where the person makes each change. A change Dawn proposed is approved in Mora by the workspace owner or an admin, never from this chat.

## Missing data

Write a gap as one of three markers, never as zero or a blank: **not reported** (the platform gives no figure), **not measured** (Mora hasn't synced that window), or **needs ad-reporting approval**. Write for the brand, not "I": agencies forward these answers to clients.
