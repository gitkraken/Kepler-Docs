---
title: "Task Budgets in Kepler"
description: "Give a Kepler task a budget so its agent stops to report before it spends too much, and get an alert when a task spends unusually fast."
post_date: "2026-12-08 12:00:00"
post_excerpt: "Give a Kepler task a budget so its agent stops to report before it spends too much, and get an alert when a task spends unusually fast."
product: Kepler
feature: Task Budgets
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
tags: [budgets, cost, usage-limits, spending, tasks, agents]
taxonomy:
  category: kepler
custom_fields:
    nav_category: "kepler-working-in-kepler"
    nav_label: "Task Budgets"
    nav_order: 45
    nav_parent: "kepler-working-in-kepler"
    page_type: "content"
    card_icon: "pig-money"
    card_color: "blue"
    card_description: "Limit what a task can spend, and get an alert when a task spends fast"
    rank_math_description: "Give a Kepler task a budget so its agent stops to report before it spends too much, and get an alert when a task spends unusually fast."
---
<kbd>Last updated: December 2026</kbd>

A budget in Kepler by GitKraken limits how much a task can spend. When the budget is nearly spent, Kepler asks the agent to wrap up; once it is spent, the task stops and the agent reports what it did, what is left, and what it would do next. You then choose whether to continue.

A budget is measured in what the task's agent account pays with:

- **On a plan**, as a share of the account's usage limit.
- **On pay-as-you-go**, in dollars at API prices.
- **For an agent that does not report usage**, in turns. A turn is one reply from the agent to a prompt.

***

## Set a budget

To give a new task a budget, click **Set a budget** (the piggy bank) in the **New task** composer. In the **Budget** menu that opens, pick a size:

- **Small**: a quick fix or a question
- **Medium**: a feature or a bug hunt
- **Large**: a long build or a deep investigation
- **Custom…**: an amount of your own

Each size shows what it is worth on the selected account. **Add a priority for the agent…** tells the agent what to do first within the budget, such as *get the tests green first*. Once set, the row reads **Priority**. This priority is only a note to the agent. It is separate from the task's own **Priority**, which decides whether [Usage Saver](/kepler/kepler-agent-accounts#usage-saver) keeps the task going or puts it on standby first when a usage limit runs low.

<figure style="text-align:center">
  <img src="/wp-content/uploads/ade-budget-menu-dec-2026-v2@2x.png" class="help-center-img img-bordered" alt="The Budget menu from the New task composer, headed Limit how much this task can spend: Small (~$5, A quick fix or a question), Medium (~$25, A feature or a bug hunt), Large (~$100, A long build or a deep investigation), Custom…, and Add a priority for the agent….">
</figure>

To set, change, or remove the budget of a task that is already running, open the task's **⋮ Task actions** menu and go to **Usage**. The same submenu holds the task's **Priority** for when a usage limit runs low (see [Agent Accounts](/kepler/kepler-agent-accounts#when-you-hit-a-usage-limit)).

An agent can also set a budget on a task it creates. To change the budget of an existing task, an agent asks for your approval every time.

***

## Watch what a task spends

A task with a budget shows a gauge in its header and on its row in the Dashboard. Hover it to see how much of the budget is spent. Click the gauge in the header for **Change budget**, **Stop**, or **View report**.

When a budget is nearly spent, Kepler asks the agent to finish its step and report, and notifies you with **Budget nearly spent**.

***

## When a budget is spent

Once the budget is spent, the task stops before the agent's next turn, and the task page shows a **Stopped to report** card with the agent's report. Messages you send in the meantime wait until you choose:

- **Add another *size*** gives the task the same budget again and lets the agent carry on. The menu beside it offers other sizes and **Continue without a budget**.
- **Finish here** ends the budget and saves the report as a task note.

<figure style="text-align:center">
  <img src="/wp-content/uploads/ade-budget-report-card-dec-2026-v2@2x.png" class="help-center-img img-bordered" alt="A task page whose header shows Spent beside the budget gauge, above the Stopped to report card: Spent its Small budget, the agent's report (what is done, what is left, what it would do next), Report from OpenCode with open in session, and the buttons Add another Small, with its menu, and Finish here.">
</figure>

***

## When a task spends fast

Kepler compares how fast each task spends with your alert line: the rate set under **Alert when a task or chat spends faster than** in **Settings → Tasks → Budgets and spending**. When a task spends faster than that, a **Spending fast** alert appears on the task, and Kepler notifies you. Choose **Keep going**, **Wrap up** to have the agent finish and report, or **Stop**. **Wrap up** appears while one of the task's sessions is running a turn on the account that is spending fast. It asks only the sessions on that account to finish, and the task's other sessions keep working. **Change** in the alert takes you to the alert line in Settings.

The same alert line covers chats that belong to no task, such as Ask Kepler and repository chats, in Chat mode while they are not archived. A **Spending fast** notice appears in the chat with **Wrap up** (while a turn that can wrap up is running), **Stop**, and **Keep going**. Once the chat's turn has ended, the notice says so. Kepler keeps watching the chat's next turn.

**Alert when a task or chat spends faster than** is a checkbox, selected by default. When you clear it, no task or chat raises a **Spending fast** alert or is stopped for spending fast.

To have Kepler stop such a turn on its own instead of alerting you, turn on **Stop tasks and chats that spend unusually fast** in **Settings → Tasks → Budgets and spending**. It is off by default. You can turn it on only while the alert checkbox is selected. After Kepler stops a chat's turn, send a message to keep going.

***

## Budget sizes

The budget sizes and the alert line are in **Settings → Tasks → Budgets and spending**. By default, on pay-as-you-go, **Small** is $5, **Medium** $25, and **Large** $100. The alert line is $75 an hour. On a plan, the sizes are shares of the weekly usage limit, and the alert line is 3% of the weekly limit an hour. Kepler adjusts the sizes as it learns how fast an account uses its limit. See [Budgets and spending](/kepler/settings-tasks#budgets-and-spending).
