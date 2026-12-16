---
title: Task Settings in Kepler
description: "Task settings in Kepler decide how new tasks start and open, when a task counts as Done, how you group tasks, and your task budgets and spending alerts."
post_date: "2026-10-30 22:32:33"
post_excerpt: "Task settings in Kepler decide how new tasks start and open, when a task counts as Done, how you group tasks, and your task budgets and spending alerts."
product: Kepler
feature: Settings
content_type: reference
audience: developer
plan_required: all
os_support: [Windows, macOS, Linux]
git_hosts: [generic]
integrations: [claude-code, codex, copilot, cursor, antigravity, opencode, pi, auggie, grok]
hosted_variant: both
status: preview
last_verified: 2026-12
llms_include: true
tags: [settings, tasks, default-agent, worktrees, tasks-folder, task-page, side-pane, task-status, groups, budgets, spending]
taxonomy:
  category: kepler
custom_fields:
    nav_category: "kepler-configuration"
    nav_label: "Task Settings"
    nav_order: 20
    nav_parent: "kepler-behavior-and-integration-settings"
    page_type: "content"
    card_icon: "checklist"
    card_color: "amber"
    card_description: "How new tasks start: default agent, branch prefix, folders and task names"
    rank_math_description: "Task settings in Kepler decide how new tasks start and open, when a task counts as Done, how you group tasks, and your task budgets and spending alerts."
---
<kbd>Last updated: December 2026</kbd>

Use **Settings → Tasks** in Kepler by GitKraken to choose how new tasks start, where tasks open, how a task's page and Dashboard panels look, and when a task counts as Done, to manage your task groups, and to set budget sizes and spending alerts. A task is one piece of work: its prompt, the agent sessions working on it, and the worktree or folder they work in.

## New tasks

**New tasks** sets what Kepler preselects for every new task: where the task makes changes, where its files go, and whether Kepler names and groups the task for you. These values belong to the environment you are working on, so in a remote window they are the remote machine's.

### Default agent

**New tasks** shows the agent new sessions start with. To change it, click **Change in Agents**, which opens [Defaults](/kepler/settings-agents#defaults) in **Settings → Agents**. There you also choose the agent Ask Kepler chats start with, and whether new sessions start in **Chat** or **Terminal**. An [Action](/kepler/actions) uses the default agent unless it names an agent of its own.

### Where new tasks make changes

**Where new tasks make changes** sets what a repository starts on when you attach it to a new task in the **New task** composer. Pick one of these options from its dropdown:

| Option | What it does |
|---|---|
| **Isolated worktree** | The default. Creates a new branch in its own worktree, so agents can work in parallel |
| **New branch** | Creates a new branch in the repository's main checkout, with no worktree |
| **Current branch** | Works on whichever branch the repository's main checkout has |

This setting is only the default. For a single task, the repository chip's own **Base branch** and **Isolated worktree** controls override it. Under **Isolated worktree**, the composer names the default as **New tasks:** and the option, and **Change** opens this setting. See [Create a task](/kepler/create-task#configuring-a-repository).

**With New branch and Current branch, commits land on whichever branch is checked out at the time**, because both work in the repository's main checkout. If another task is already working in that checkout, Kepler says so and offers to switch that repository to an isolated worktree instead.

New branches start with the branch prefix, and new worktrees go in the worktrees folder, whichever option you choose. **New tasks** shows both, and **Change in Repositories** opens them in [Settings → Repositories → Default locations](/kepler/settings-repositories#default-locations).

### Folder locations

The following setting decides where each task keeps its files:

| Setting | What it controls | Default |
|---|---|---|
| **Tasks folder** | *Each task gets a folder here for its attachments and files.* | `~/kepler/tasks` |

Type a path, or click **Choose a folder** beside the field to browse. An edit saves when you leave the field. The worktrees folder and the repositories folder are in [Settings → Repositories](/kepler/settings-repositories#default-locations).

### Automatically name new tasks

The following settings name and group new tasks for you:

| Setting | What it controls | Default |
|---|---|---|
| **Automatically name new tasks** | *Names a new task with AI from its prompt and attached resources. A task created from a single issue or PR keeps that item's name.* | On |
| **Automatically group new tasks** | When you start a task from the launcher without picking a group, AI puts it in the existing groups it fits, usually just one. It never creates a group | On |

A change takes effect on the next task you create. To pick a group yourself, use **Add to group** in the **New task** composer. See [Your groups](/kepler/arranging-your-work#your-groups).

<a id="task-page"></a>

## Task page and panels

**Task page and panels** sets where a task opens and how its page and Dashboard panel look. Kepler saves these settings on this machine:

| Setting | What it controls | Default |
|---|---|---|
| **Where tasks open** | Whether a task you open from a link, Go To, or a notification opens as its own page or as a Dashboard panel | Automatic |
| **Where a new task opens on the Dashboard** | Where a new task's panel appears among the open panels | Beside the focused panel |
| **Show tabs on the task page** | Keeps sessions, worktrees, and resources open as tabs you can pin, drag between groups, and arrange side by side | Off |
| **Preview tabs** | *A single click opens a preview that the next click replaces. Double-click, or edit, to keep it open.* | On |
| **Open the side pane in Dashboard panels** | When a Dashboard panel has room, shows its worktree's changes beside the session, or its resources when it has no worktree | Only when there are changes |

**Where tasks open** has these options:

- **Automatic** opens a Dashboard panel when you are on the Dashboard, and the task page everywhere else.
- **Task page** always opens the task's own page.
- **Dashboard panel** always opens a Dashboard panel.

Ctrl/⌘ + click on a task or session link, or **Ctrl/⌘ + Enter** on a focused one, opens the task as a Dashboard panel beside the open ones, whatever **Where tasks open** says. The phone app always opens the task page.

With **Show tabs on the task page** off, each column of a task shows one thing at a time, and you switch between them from the list on the left. **Preview tabs** works only with it turned on. Sessions always open as permanent tabs. See [The task view](/kepler/task-view).

**Open the side pane in Dashboard panels** has these options:

- **Always** opens the side pane whenever the panel has room.
- **Only when there are changes** opens it for a worktree with uncommitted files or commits on its branch.
- **Never** leaves it closed. Open it from the panel header.

Closing the pane keeps it closed for that task in that view.

### Where a new task opens on the Dashboard

**Where a new task opens on the Dashboard** sets where the panel of a task you start, or open from a notification, appears among the Dashboard's open panels. Pick one of these options from its dropdown:

| Option | What it does |
|---|---|
| **Beside the focused panel** | The default. Opens the panel next to the one you are reading, or at the end once the panels fill more than one row |
| **At the end** | Always opens the panel after every open panel |

<figure style="text-align:center">
  <a href="/wp-content/uploads/settings-new-task-panel-nov-2026-v3@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/settings-new-task-panel-nov-2026-v3@2x.png" class="help-center-img img-bordered" alt="Where a new task opens on the Dashboard, in Settings › Tasks, with its dropdown open: Beside the focused panel (selected), which opens at the end once the panels fill more than one row, and At the end, always after every open panel.">
  </a>
  <figcaption style="text-align:center; color:#888">Where a new task opens on the Dashboard, in Settings → Tasks.</figcaption>
</figure>

## Task statuses

**Task statuses** sets when a task counts as finished and how each status reads on your board. With the default, **When merged**, a task is **Done** as soon as its work merges. With the other options, a merged task reads **Merged** until it is Done.

| Setting | What it controls | Default |
|---|---|---|
| **Mark tasks Done** | When a merged task becomes Done: **Manually**, which leaves it at **Merged** until you, an agent, or an automation marks it Done, **When merged**, or **When linked issues close** | When merged |
| **Status names** | Renames how each status reads on your board. Search and agents keep the standard names | Standard names |

See [Set a task's status](/kepler/arranging-your-work#set-a-tasks-status).

<a id="groups"></a>

## Task groups

**Task groups** lists all your task groups, including archived ones. To open it from the Dashboard, choose **Manage groups…** in a group header's menu.

- To add a group, click **New group** in the section header.
- To edit a group's name or color, click its name.
- To reorder groups, drag a row by its grip.
- To archive or delete a group, use its **⋮** menu. You can archive a group once all its tasks are archived.

Archived groups are listed under **Archived**, where their menu has **Restore group**. When you delete a group, its tasks stay, and a task in no other group becomes ungrouped. When the group has tasks, you can delete them too, even those in other groups: in the confirmation, select **Also delete all *N* of its tasks**. See [Your groups](/kepler/arranging-your-work#your-groups).

<figure style="text-align:center">
  <a href="/wp-content/uploads/task-groups-settings-nov-2026-v3@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/task-groups-settings-nov-2026-v3@2x.png" class="help-center-img img-bordered" alt="The Task groups section of Settings › Tasks with New group: Checkout (blue, 2 tasks), Search (yellow, 1 task) and Payments (green, 1 task), each with a drag grip and a menu, then Archived with Holiday sale (pink, 1 task) and its menu.">
  </a>
  <figcaption style="text-align:center; color:#888">Settings → Tasks, with 3 groups and 1 archived group.</figcaption>
</figure>

## Budgets and spending

**Budgets and spending** sets where a task with a budget stops to report, and when Kepler warns that a task or chat is spending fast. Pick **Pay-as-you-go** or **Plan** at the top to see the values for that kind of account. To give a task a budget, see [Task Budgets](/kepler/kepler-task-budgets).

| Setting | What it controls | Default |
|---|---|---|
| **Budget sizes** | The **Small**, **Medium**, and **Large** budgets, in API dollars on pay-as-you-go accounts or as a share of the weekly limit on plan accounts. Each size must cost more than the one before it | $5, $25, and $100; or 0.25%, 1%, and 4% of the weekly limit |
| **Alert when a task or chat spends faster than** | A checkbox, and the rate at which a task or chat raises a **Spending fast** alert: $30 to $150 an hour on pay-as-you-go, or 1% to 8% of the weekly limit an hour on a plan | Selected, at $75 an hour, or 3% of the weekly limit an hour |
| **Stop tasks and chats that spend unusually fast** | Stops the turn and waits for you, instead of only alerting you | Off |

These settings also cover chats in Chat mode that belong to no task and are not archived, such as Ask Kepler and [repository chats](/kepler/kepler-repos#chat-about-a-repository). To turn the alerts off, clear **Alert when a task or chat spends faster than**. No task or chat then raises a **Spending fast** alert or is stopped, and the rate and **Stop tasks and chats that spend unusually fast** become unavailable. See [When a task spends fast](/kepler/kepler-task-budgets#when-a-task-spends-fast).

On a plan account, Kepler starts from an estimate until it learns how fast the account uses its limit. What happens when a usage limit is reached is in [Settings → Agents](/kepler/settings-agents#usage-limits).

***

---
