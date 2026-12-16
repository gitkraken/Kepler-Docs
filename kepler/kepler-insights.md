---
title: "Insights in Kepler"
description: "See what your agent work in Kepler cost, how long agents worked and waited on you, and how your pull requests merged, in the Insights view."
post_date: "2026-12-08 12:00:00"
post_excerpt: "See what your agent work in Kepler cost, how long agents worked and waited on you, and how your pull requests merged, in the Insights view."
product: Kepler
feature: Insights
content_type: how-to
audience: developer
plan_required: all
os_support: [Windows, macOS, Linux]
git_hosts: [n/a]
integrations: []
hosted_variant: both
status: preview
last_verified: 2026-12
llms_include: true
tags: [insights, cost, usage, agent-hours, pull-requests, ask-kepler]
taxonomy:
  category: kepler
custom_fields:
    nav_category: "kepler-working-in-kepler"
    nav_label: "Insights"
    nav_order: 76
    nav_parent: "kepler-working-in-kepler"
    page_type: "content"
    card_icon: "chart-bar"
    card_color: "blue"
    card_description: "See what your agent work cost, how long agents worked and where they waited on you"
    rank_math_description: "See what your agent work in Kepler cost, how long agents worked and waited on you, and how your pull requests merged, in the Insights view."
---
<kbd>Last updated: December 2026</kbd>

Insights in Kepler by GitKraken is a Dashboard view of cards about your agent work over a period you choose: what it cost, how long agents worked and waited on you, and how your pull requests merged. Kepler keeps the data on your computer. The Insights view belongs to Kepler and is separate from the GitKraken Insights product.

> **Note:** Insights is marked **Experimental**. To tell us what works for you, click **Give feedback** at the right end of the view's toolbar.

***

## Open Insights

To open the Insights view, click the **Insights** tab, the last one in the Dashboard's tab row. The view opens with a greeting for the period, then a row of key numbers, then the cards. Beside the greeting are the agents that worked most in the period: up to 3, then a count of the rest. The key numbers are:

- **Cost**: what agents cost in the period.
- **Merged PRs**: pull requests from Kepler tasks merged in the period.
- **Agent hours**: the time agents worked, not counting time they waited on you.
- **Redirected**: the times you stopped an agent or denied a request, then told it what to do instead. Click the number to see those sessions.
- **Added mid-run**: the messages you sent while an agent was working.

<figure style="text-align:center">
  <img src="/wp-content/uploads/ade-insights-page-dec-2026-v3@2x.png" class="help-center-img img-bordered" alt="The Insights view on the Dashboard, with Last 7 days, Filter and Refresh on the left of its toolbar and Stored locally, Experimental and Give feedback on the right. It opens with Hi Alex, here's your last 7 days, a Discuss it with Kepler link and the period's agents (Claude Code, Codex and OpenCode), then a row of key numbers (Cost, Merged PRs, Agent hours split by agent, Redirected and Added mid-run) and the Tasks card, listing five acme-web tasks with their cost this period and all time, agent hours and merged pull requests.">
</figure>

***

## Choose a period and filter the cards

Pick the period from the menu at the start of the toolbar: **Last 7 days**, **Last 14 days**, **Last 30 days**, **Last 90 days**, or **Last year**. The key numbers compare the period with the one before it.

To narrow every card, open **Filter** and choose by **Repository**, **Task**, **Agent**, **Model**, **Launched by** (you, an agent, or an automation), or **Where** (**Chat** or **Terminal**). With more than one [agent account](/kepler/kepler-agent-accounts), you can also filter by **Account**. The refresh button beside **Filter** updates the cards.

***

## What the cards show

Hover a card's (i) for what it counts.

| Card | Shows |
|---|---|
| **Tasks** | The tasks that cost the most in the period, with their agent hours and pull requests |
| **Cost by day** | What agents cost each day (each week on longer periods), by agent and model |
| **Plan limits** | Whether your agent accounts ran into their plan limits, and how long agents were blocked |
| **Agents and models** | Time, turns, tokens, and cost for each agent and model |
| **Pull requests** | Pull requests from Kepler tasks: time to merge, the stages the time went to, and the open ones waiting longest with their stage |
| **Tasks in progress** | Open tasks, when agents first and last worked on them, their pull requests, and their cost so far |
| **Closed tasks** | For tasks closed in the period, the typical agent time and cost per task until 5 have closed. From then on, the tasks grouped by how they ended, with each group's typical open time, agent hours, tokens, and cost, and its total cost |
| **Waiting on you** | How long agents waited for your answer, and on what |
| **Approvals** | How often agents asked before running a command, and what you answered |
| **Tool calls** | Which tools and commands failed or ran slowly |
| **Skills** | Which skills and slash commands ran, typed by you or chosen by an agent |
| **Who started the work** | Agent time and cost by who started it: you, other agents, or automations |
| **Actions** | How many tasks started with an Action, and which ones |
| **Rhythm** | When agents, you, and automations were active, by weekday and hour, and how much of the work you started agents did without you |
| **Context** | How often sessions were compacted and why, and how big a new Codex session or Claude Code Terminal session is before your first message |

### How cost is estimated

Cost is approximate. Not every agent reports what a turn cost, so for those agents Kepler estimates the cost from the tokens used. **Closed tasks** counts only the cost agents reported.

***

## Show all and filter by a task

A card that lists more rows than it shows ends with ***+n* more · Show all**. Click it to see the full list, which you can search. Click **Back** to return to the cards.

To see every card for one task, click the task in the **Tasks** card. A banner says which task the cards show; click **Show all tasks** to clear it.

***

## Discuss a card with Kepler

To talk a card through with an agent, open the card's (i) popover or right-click the card, then click **Discuss with Kepler**. A **Show all** list has the same button beside its search box. Kepler attaches the card as a chip that names the period and filters. If the [Ask Kepler](/kepler/ask-kepler) panel is open on a chat, the chip joins that chat's message box. Otherwise, a new chat opens with the chip.

To discuss the whole view, click **Discuss it with Kepler** in the greeting. That always opens a new chat with the view attached. Click a card's chip to open Insights at that card, or the view's chip to open Insights. You can also remove a chip from the message before you send it.

***

## Your data stays on this computer

Kepler keeps the data behind Insights on this computer and does not send it to GitKraken. The view shows **Stored locally** at the top as a reminder. The data reaches an agent only when you discuss it in Ask Kepler. To change how long Kepler keeps it, or to clear it, open **Settings → Insights**. See [Insights settings](/kepler/kepler-settings-insights).
