---
title: "Repos and the Commit Graph in Kepler"
description: "Browse your repositories in Kepler's Repos view, read each one's commit graph, act on commits and branches, and chat about a repository."
post_date: "2026-12-08 12:00:00"
post_excerpt: "Browse your repositories in Kepler's Repos view, read each one's commit graph, act on commits and branches, and chat about a repository."
product: Kepler
feature: Repos
content_type: how-to
audience: developer
plan_required: all
os_support: [Windows, macOS, Linux]
git_hosts: [generic]
integrations: []
hosted_variant: both
status: preview
last_verified: 2026-12
llms_include: true
tags: [repos, commit-graph, branches, commits, compare, squash, ask-kepler]
taxonomy:
  category: kepler
custom_fields:
    nav_category: "kepler-working-in-kepler"
    nav_label: "Repos and the Commit Graph"
    nav_order: 65
    nav_parent: "kepler-working-in-kepler"
    page_type: "content"
    card_icon: "git-branch"
    card_color: "blue"
    card_description: "Browse your repositories, read the commit graph and act on commits and branches"
    rank_math_description: "Browse your repositories in Kepler's Repos view, read each one's commit graph, act on commits and branches, and chat about a repository."
---
<kbd>Last updated: December 2026</kbd>

Kepler by GitKraken lists your repositories in the **Repos** view on the Dashboard, and opens each one's commit graph with the tasks and agents working on its branches marked. From the graph you can ask about a commit, start a task from it, compare commits, and switch, rebase, or squash branches.

> **Note:** The Repos view is marked **Experimental** and is available in the desktop app only, not on a phone. To tell us what works for you, click **Give feedback** at the right end of the view's header.

***

## The Repos view

Every desktop profile has a **Repos** view in the Dashboard's tab row. To add another one, click **New view** and choose **Repos**.

The view lists your repositories on the left, with how many active tasks and worktrees each one has. Select a repository to open its commit graph as a panel beside the list.

<figure style="text-align:center">
  <img src="/wp-content/uploads/ade-repos-view-dec-2026-v2@2x.png" class="help-center-img img-bordered" alt="The Repos view on the Dashboard, marked Experimental, with acme-api, acme-docs and acme-web listed on the left and acme-web open: its header shows the main branch switcher, 2 tasks and 2 worktrees, Run commands, Fetch and the panel toggles. The commit graph on Active work lists main and the task branches kepler/product-search and kepler/fix-cart-total with their commits above main's history, with Add product search and Fix the cart total as task chips in the scope bar, and the Details tab shows the selected commit, Format prices with two decimals.">
</figure>

The view's toolbar works like the other Dashboard views' toolbars (see [Arranging Your Work](/kepler/arranging-your-work#group)):

- **Filter** narrows the list by **Starred**, **Task**, **Active session**, **Waiting for you**, or **Worktree**. You can also type a filter such as `has:task` or `is:starred` in the search box.
- **Group by**, in the **View** menu, groups the list by **Inbox**, **Project**, or **None**.
- **Refresh** fetches every listed repository.

Right-click a repository in the list for these items:

- **Open beside** and **Open in new Repos view**.
- **Star**, or **Unstar** for a starred repository.
- **Start a task…** and **Ask about this repository**, for a trusted repository.
- **Open in terminal** and **Repository settings**.

### The repository panel's header

A repository panel's header holds the branch switcher, the repository's **Run** commands and a terminal, the sync control (see [Publishing and syncing the branch](/kepler/review-changes#publishing-and-syncing-the-branch)), and a button that shows or hides the details pane.

The main checkout is the repository's own folder, as opposed to one of its worktrees. To switch the main checkout to another branch, click the branch name in the header and pick a local or remote branch. A branch checked out in another worktree is unavailable. Kepler refuses the switch, and says why, while an agent or a repository chat is working in the main checkout, or when the switch would overwrite your local changes. In the graph, a branch's right-click menu offers the same switch as **Switch to *branch***.

***

## The commit graph

The commit graph shows a repository's commits with their branches and tags. A branch that a task works on carries the task's chip, and a commit an agent made shows the agent's icon before the author. Each worktree has a row for its working changes at its tip.

The graph opens in 2 places:

- **In the Repos view**, as a repository panel.
- **From a task.** On the task page, open a worktree row's menu and choose **Open commit graph**. The graph opens in a ***branch* · graph** tab, scoped to that branch. On the Dashboard, a worktree's menu offers **Open commit graph beside**, which opens the graph as a panel beside the task.

### Choose what the graph shows

The scope button above the graph sets which branches it shows:

| Scope | Shows |
|---|---|
| **Active work** | The default: branches with a running agent or work that is not merged yet |
| **Current branch** (Repos view) or **This branch** (a task's graph tab) | The checked-out branch with its upstream and merge target, or the task branch's commits since its base |
| **All branches** | Every branch in the repository |

To see a single branch or task, choose **Show only a branch** or **Show only a task** from the scope button, and **Stop showing only *name*** to go back. Branches and tags you hide with **Hide from graph** are counted as ***n* hidden** above the graph; click the count to show them again. To jump to a branch or tag, use **Find a branch or tag**.

To change how the graph is laid out:

- **Tasks** / **Worktrees**, the switch in the toolbar above the graph, sets what the bar beside it shows.
- **Choose visible columns**, in the graph's column headers, sets its columns.
- **Panel position**, in the details pane's **More actions** (**⋮**) menu, places the details pane: **Automatic**, **Beside**, or **Below**.

***

## Act on commits and branches

Right-click a commit, a branch, or a working-changes row in the graph for what you can do with it.

<figure style="text-align:center">
  <img src="/wp-content/uploads/ade-repos-commit-menu-dec-2026-v2@2x.png" class="help-center-img img-bordered" alt="The right-click menu of a commit on the kepler/fix-cart-total branch in the commit graph, Clamp the discount at the subtotal: Open changes, Start a task for this commit, Ask about this commit, Copy SHA and Copy message.">
</figure>

A commit's menu offers **Open changes**, **Start a task for this commit**, **Ask about this commit** in Ask Kepler, **Copy SHA**, and **Copy message**. With a task's agent working in that checkout, it also offers **Ask *task* about this commit**.

A branch's menu offers these actions:

- Open the branch's task or session.
- **Ask about *branch*** and **Start a task from *branch*…**.
- Pull, push, or fetch.
- **Compare with *target***, **Rebase onto *target*…**, and **Squash commits into one…** (see [Squash a branch](#squash-a-branch)).
- Open the branch's pull request, or **Create pull request…**.
- **Show only *branch*** and **Hide from graph**.
- **Switch to *branch*** and **Remove worktree and branch…**.

A working-changes row's menu asks an agent about the changes, or has it review them, compose commits, or resolve conflicts. You can also start a task for them.

When you ask about a commit or start a task from it, the commit goes into the prompt as a chip with its short SHA and its branch or subject. Click the chip in the composer or the conversation to open that commit in its repository's graph.

### Squash a branch

Squashing turns every commit on a branch since its merge target into a single commit. Uncommitted changes stay as they are. To squash a branch:

1. In the graph, right-click the branch and choose **Squash commits into one…**.
2. In the **Squash commits on *branch*** dialog, review the **Commits to squash** and edit the **Commit message**.
3. Click **Squash**.

When the squash is unsafe, for example with staged changes or a rebase in progress, Kepler refuses it and says why. When an agent is working in that checkout, the branch's menu offers **Ask agent to squash commits** instead.

***

## Commit details and compare

Select a commit, and the details pane beside or below the graph shows its **Commit details**: the author and dates, the message, the agent that made it, and the **Files changed**. Click a file, or **Open changes**, to read the diff inside the graph. **Back to graph** returns to the graph, and **Open in changes overlay** opens the full [Changes overlay](/kepler/review-changes#the-changes-overlay).

To compare commits, select 2 or more (Ctrl/⌘ + click, or Shift + click for a run of commits), or right-click and choose **Compare selected commits**. The pane shows the **Changes in *newer* since *older***, with **Swap direction** and **Close compare**.

Select a working-changes row to stage and commit that checkout's changes, or to hand them to an agent, from the same pane.

***

## Chat about a repository

To chat in a repository, you need to trust it first. See [Trust a repository](/kepler/settings-repositories#trust-a-repository). Each repository panel has a **Chat** tab beside **Details**: an Ask Kepler chat about that repository. It starts with suggestions such as **What changed on *branch* this week?** and **What is safe to clean up?**.

The chat runs in the main checkout by default. To run a new chat in one of the repository's worktrees, click the line that names where it runs (**Change where this chat runs**) and pick the worktree. A chat keeps its place, so start a new chat to work somewhere else. The chat can read, change, and run things there, under your agent settings.

Repository chats are also listed in Ask Kepler's chat picker, with the repository's name. See [Ask Kepler](/kepler/ask-kepler).
