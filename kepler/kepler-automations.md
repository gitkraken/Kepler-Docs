---
title: Automations in Kepler
description: "Have Kepler run an Action or your own prompt on a schedule, or when new GitHub or Jira activity matches a query."
post_date: "2026-11-12 19:53:13"
post_excerpt: "Have Kepler run an Action or your own prompt on a schedule, or when new GitHub or Jira activity matches a query."
product: Kepler
feature: Automations
content_type: how-to
audience: developer
plan_required: all
os_support: [Windows, macOS, Linux]
git_hosts: [github]
integrations: [github, jira]
hosted_variant: both
status: preview
last_verified: 2026-12
llms_include: true
tags: [automations, schedule, actions, agents, github, jira, issues, pull-requests, tasks]
taxonomy:
  category: kepler
custom_fields:
    nav_category: "kepler-working-in-kepler"
    nav_label: "Automations"
    nav_order: 75
    nav_parent: "kepler-working-in-kepler"
    page_type: "content"
    card_icon: "calendar-time"
    card_color: "blue"
    card_description: "Run an Action or a prompt on a schedule, or when GitHub or Jira activity matches a query"
    rank_math_description: "Have Kepler run an Action or your own prompt on a schedule, or when new GitHub or Jira activity matches a query."
---
<kbd>Last updated: December 2026</kbd>

An **automation** in Kepler by GitKraken runs an [Action](/kepler/actions) or a prompt of your own without you starting it. It runs on a schedule, such as every weekday morning, or when new activity on a GitHub or Jira issue or pull request matches a query. Each run starts a task with its own worktree, so you review the agent's work the way you review any task.

Automations are marked **Experimental**. To use them, you need to be signed in to your GitKraken account, and Kepler has to be open on one of your installs when a run is due. To tell us what works for you, click **Give feedback** at the right end of the page's header.

***

## Open Automations

To open your automations, click the **Automations** tab near the right end of the Dashboard's tab row, before **Insights**. The tab shows how many runs need you.

<figure style="text-align:center">
  <a href="/wp-content/uploads/automations-dashboard-button-nov-2026-v3@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/automations-dashboard-button-nov-2026-v3@2x.png" class="help-center-img img-bordered" alt="The Dashboard's tab row, Todo, Tasks, Agent Graph and New view, with the Automations tab ringed at the row's right end, its workflow icon and an orange 1 for the run that needs you.">
  </a>
  <figcaption style="text-align:center; color:#888">The Automations tab, with 1 run that needs you.</figcaption>
</figure>

To go back, click a view's tab or the **Automations** tab again, or press <kbd>Esc</kbd>.

***

## Create an automation

Click **New automation** (**+**) in the header of the Automations list, next to the **All** and **Unread** filter. With no run selected, the summary has a **New automation** button too. Before you have any automations, the page shows the templates straight away.

<figure style="text-align:center">
  <a href="/wp-content/uploads/automations-new-dialog-nov-2026-v2@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/automations-new-dialog-nov-2026-v2@2x.png" class="help-center-img img-bordered" alt="The New automation dialog: a box reading Describe what should run… with the Ask Kepler button beside it and an example request under it, then Or start from a template with the Start blank menu, and template cards under Routines (Write my standup notes, Plan my day, Weekly repo checkup and Write my weekly summary, each with its schedule), Review (Review pull requests awaiting my review, Address feedback on my pull requests) and Plan & build (Plan issues assigned to me, Plan my sprint issues, Triage new bugs, Implement issues assigned to me), each card naming GitHub, Jira or both.">
  </a>
  <figcaption style="text-align:center; color:#888">The New automation dialog: describe it, pick a template, or start blank.</figcaption>
</figure>

You can start an automation in 3 ways:

- **Describe it.** Type what should run, such as *Every Monday at 9, check my repos for outdated dependencies*, and click **Ask Kepler**. [Ask Kepler](/kepler/ask-kepler) sets the automation up in a new chat and creates it paused. To start it, click **Turn on** on the card the chat shows.
- **Pick a template.** **Routines** run on a schedule, such as **Write my standup notes**. **Review** and **Plan & build** watch your pull requests and issues, such as **Review pull requests awaiting my review**. The template fills in the form, and you adjust it before you save.
- **Start blank.** Choose **GitHub**, **Jira**, or **Schedule** from the **Start blank** menu.

GitHub and Jira automations need that account connected. A source you have not connected is marked **Not connected**. See [Integrations settings](/kepler/settings-integrations).

***

## Set up an automation

The form has 3 cards: **When** sets what the automation watches, **Do** sets what it runs, and **Where** sets where it runs. Click **Save** when you are done.

<figure style="text-align:center">
  <a href="/wp-content/uploads/automations-editor-nov-2026-v3@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/automations-editor-nov-2026-v3@2x.png" class="help-center-img img-bordered" alt="The New automation form for the Review pull requests awaiting my review template. When watches GitHub pull requests Awaiting my review, Do runs the Review Action on your default agent, and Where runs in each pull request's own repository.">
  </a>
  <figcaption style="text-align:center; color:#888">A new automation from the Review pull requests awaiting my review template, in its When, Do, and Where cards.</figcaption>
</figure>

### What it watches

In the **When** card, choose **Schedule**, **GitHub**, or **Jira**.

- **GitHub**: under **Watch**, pick the repositories or organizations, choose **Pull requests** or **Issues**, and pick how they involve you, for example **Awaiting my review**. That choice also matches review requests sent to a team you are on. To run only on requests made to you, choose **Awaiting my review (requested from me, not a team)**. Open **Filters** to narrow the items further. To see the search the filters make, click **Show query**.
- **Jira**: pick the projects from one Jira site, your role, and the statuses.
- **Schedule**: pick how often it repeats and the time. To run it at more times of day, click **Add time** and pick another hour. Every time runs at the same minute past the hour. The form lists the next runs.

An issue or pull request automation runs when an item gets new activity, not on items that match when you save it. Open **Options** to set **Runs per item**: **On new activity** runs each time an item changes, and **Once** runs only the first time.

For GitHub, **Ignore my own activity**, also under **Options**, is on by default, so updates that are only yours do not start the automation again. That includes what the agent does as you, such as pushing a commit or posting a review.

### What it runs

In the **Do** card, choose **Action** and pick one, or choose **Custom prompt** and write your own. **Agent** shows the agent that runs it. For an Action, the Action sets the agent, such as **Your default agent**; to change it, edit the Action in Actions. For a custom prompt, keep **Your default agent** or pick another agent.

Automations run unattended, on text other people write in issues and pull requests. Choose a mode that acts without asking only if you trust everyone who can open or comment on those items. See [Setting an Action's agent](/kepler/actions#setting-an-actions-agent).

### Where it runs

In the **Where** card:

- For an issue or a schedule, pick where the agent works under **Runs in**: one of your repositories, a folder of them it picks from, or **Enter a path…**. A GitHub issue automation can also run in **Each item's own repository**. A pull request automation always runs in the pull request's own repository.
- For a repository, pick the **Base branch** each run's new branch starts from.
- Open **Options** to choose **Run on**: **Any of my installs** runs it on whichever of your Kepler installs picks it up first, and **This install** runs it only on this one. To file the tasks its runs start in one of your groups, pick it under **Task group (optional)**, or choose **New group**.

Each run works on its own new branch in a new worktree, never in your own checkout. If the repository is not trusted on the install that runs it, its runs fail until you trust it. See [Trust a repository](/kepler/settings-repositories#trust-a-repository).

***

## Follow the runs

The Automations page lists your automations, each with its runs. **Needs you**, at the top, holds the runs that failed, could not start, or are waiting on you. Use **Unread** to show only runs you have not looked at.

<figure style="text-align:center">
  <a href="/wp-content/uploads/automations-view-nov-2026-v4@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/automations-view-nov-2026-v4@2x.png" class="help-center-img img-bordered" alt="The Automations page, opened from the Automations tab on the Dashboard, listing Needs you and each automation with its runs, with the New automation (+) button beside All and Unread. On the right, the selected run acme/acme-web#61 reads Done, with its times and the Open item and Edit automation buttons.">
  </a>
  <figcaption style="text-align:center; color:#888">The Automations page, with a finished run selected and a failed run in Needs you.</figcaption>
</figure>

Click a run to open it beside the list. A run that started a task shows the agent's session, where you answer its questions and approvals as you would in the task. Otherwise you see the run's details, with **Edit automation**, and **Open item** for a run on an issue or pull request.

With no run selected, the page shows a summary of your runs:

- How many runs need you, are running or queued, finished today, and failed today
- The runs that need you, and the recent runs
- Each automation with its last run, and its last 10 runs as colored squares. Hover a square for that run's status. Click it to open the run while it is still in the list.

Each run's task also appears in your task list, with an **Automation** badge on its row. When a run finishes, Kepler marks its task **Done**, until you send the task a message. Right-click a run to **Pin** it, **Mark as unread**, **Open in Tasks**, or **Clear from Needs you**.

After a while, Kepler removes a finished run's worktree from disk. The task and its branch stay, and Kepler keeps any worktree with uncommitted changes or a running session. When you continue the task, Kepler restores the worktree first.

A run that another of your installs picked up reads, for example, **Done on another install**. Its task and conversation are on that install.

***

## Manage an automation

Each automation's row has these controls:

- The refresh button (**Check *name* now**), for a GitHub or Jira automation, looks for new activity right away. On a schedule, the play button (**Run *name* now**) runs it right away.
- The **More actions** (**⋮**) menu holds **Edit**, **Duplicate**, **Pause** or **Resume**, and **Delete**. You can also right-click the automation's row to open the same menu.

**Duplicate** opens a copy in the form. If you save a copy that does exactly what the original does, Kepler asks you to confirm, since each run would then happen twice.

A paused automation is dimmed and marked **Paused** in the list, and starts no runs on its own. You can still run it once with **Run *name* now** or **Check *name* now**, and it stays paused. To start it again, choose **Resume** from its **More actions** menu.

You cannot delete an Action while an automation runs it. Delete the automation first.

***

## When a run does not start

Click the run to see why. The reasons you can fix:

| What the run says | What to do |
|---|---|
| **Didn't run**: *Kepler wasn't open while it waited to run* | Keep Kepler open on one of your installs when runs are due |
| *The automation's repositories folder does not exist here* | Click **Set repositories folder**, or edit the automation |
| *The automation's Action was deleted* | Edit the automation and pick another Action |
| *Its agent isn't signed in on this computer* | Sign in to that agent. See [Agent Integrations](/kepler/agent-integrations#sign-in-to-an-agent) |
| **Stopped to prevent a loop** | The automation ran too many times on one item. Set **Runs per item** to **Once** |

A run skipped on this install can still run on another of your installs.

---
