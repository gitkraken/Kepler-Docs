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

To add repositories, click **Add Repositories** at the foot of the list, or **Or add repositories** on the **Select a repository** panel. Both open the **Add Repositories** dialog. See [Add a repository](/kepler/settings-repositories#add-a-repository).

<figure style="text-align:center">
  <img src="/wp-content/uploads/ade-repos-view-dec-2026-v3@2x.png" class="help-center-img img-bordered" alt="The Repos view on the Dashboard, marked Experimental, with acme-api, acme-docs and acme-web listed on the left above the Add Repositories button, and acme-web open, its row showing the star and its actions button. The acme-web panel shows the main branch switcher, Fetch and a commit graph on Active work with main and the task branches kepler/product-search and kepler/fix-cart-total, and the Details tab shows the selected commit, Format prices with two decimals.">
</figure>

The view's toolbar works like the other Dashboard views' toolbars (see [Arranging Your Work](/kepler/arranging-your-work#group)):

- **Filter** narrows the list by **Starred**, **Task**, **Active session**, **Waiting for you**, or **Worktree**. You can also type a filter such as `has:task` or `is:starred` in the search box.
- **Group by**, in the **View** menu, groups the list by **Inbox**, **Project**, or **None**.
- **Refresh** fetches every listed repository.

Right-click a repository in the list, or point to it and click its **⋮** button, for these items:

- **Open beside** and **Open in new Repos view**.
- **Star**, or **Unstar** for a starred repository.
- **Start a task…** and **Ask about this repository**, for a trusted repository.
- **Open in terminal** and **Repository settings**.
- **Remove repository…**, which asks you to confirm, then removes the repository from Kepler and deletes its sessions, terminals, and configured commands. Its running agent and terminal sessions end. This cannot be undone, but Kepler leaves the folder on disk untouched.

### The repository panel's header

A repository panel's header holds the branch switcher, the repository's **Run** commands and a terminal, the sync control (see [Publishing and syncing the branch](/kepler/review-changes#publishing-and-syncing-the-branch)), and a button that shows or hides the details pane. Kepler remembers, in each window, whether a repository panel's details pane and chat are showing, even after a restart.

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

### Highlighted commits

A [Kepler link](#links-to-commits-branches-and-changes) to a set of 2 to 25 commits in one repository opens the graph with those commits highlighted, under a **Highlighted:** strip that names or counts them. To move through them, use **Previous highlighted commit** and **Next highlighted commit**. **Show only these** hides the other commits, and **Clear highlight** ends the highlight. When some of the commits are older than the history the graph has loaded and **Show only these** is off, the strip counts them and offers **Load** to bring them in.

***

## Act on commits and branches

Right-click a commit, a branch, or a working-changes row in the graph for what you can do with it.

<figure style="text-align:center">
  <img src="/wp-content/uploads/ade-repos-commit-menu-dec-2026-v4@2x.png" class="help-center-img img-bordered" alt="The right-click menu of a commit on the kepler/fix-cart-total branch in the commit graph, Clamp the discount at the subtotal: Open changes, Open changes in overlay, Start a task for this commit, Ask about this commit, Copy SHA, Copy message and Copy link.">
</figure>

A commit's menu includes **Open changes**, **Open changes in overlay**, **Start a task for this commit**, **Ask about this commit** in Ask Kepler, **Copy SHA**, **Copy message**, and **Copy link**. With a task's agent working in that checkout, **Ask task about this commit**, with the task's name beside it, takes the place of **Start a task for this commit**.

**Open changes in overlay** opens the commit's changes in the full [Changes overlay](/kepler/review-changes#the-changes-overlay) instead of inside the graph, and so does Alt/⌥ + click on a commit row's **Open changes** button. Neither is offered on a phone. The menu item is only for a single commit.

A branch's menu includes these actions:

- Open the branch's task or session.
- **Start a task from *branch*…**, **Ask about *branch***, and **Explain warning** when the branch has a warning mark (see [Branch warnings](#branch-warnings)).
- **Switch to *branch*** in the Repos view for a branch that is not checked out, pull, push, or fetch, and **Create pull request…** when the branch can open one on its host.
- For a branch checked out in a worktree, **Compare with *target***, **Rebase onto *target*…** (**Ask agent to rebase onto *target*** when an agent is working in that checkout), and **Squash commits into one…** (see [Squash a branch](#squash-a-branch)).
- **Open pull request #*n*** when the branch has one. When an agent is working in that checkout and a pushed branch other than the default branch has none, **Ask agent to create a pull request**.
- **Show only *branch*** and **Hide from graph**.
- **Copy branch name** and **Copy link**.
- **Remove worktree and branch…**, for a branch checked out in a worktree other than the main checkout.

A working-changes row's menu has an agent review the changes, compose commits, or resolve conflicts, and **Ask about these changes** asks Ask Kepler about them. You can also start a task for them, or copy a link to them with **Copy link**.

In the Repos view, when the task has 2 or more active sessions in that checkout, **Ask task about this commit** and the other items that ask the task's agent open a submenu of those sessions, so you pick which one gets the question. A session that is not taking messages right now is listed but unavailable.

### Links to commits, branches, and changes

**Copy link** copies a Kepler link to what you right-clicked: a branch (not a tag), a checkout's uncommitted changes, or a commit (not a stash). With several commits selected, the menu offers **Copy link** when they form one unbroken line, and **Copy links** when they do not.

The Ask Kepler items, such as **Ask about this commit**, **Ask about *branch***, and **Ask about these changes**, put what you ask about into the prompt as a chip. The chip names a commit with its short SHA and its branch or subject, a branch, **Uncommitted changes** with the branch name, or a set of commits. When Kepler cannot make a link, the item goes in as plain text instead. These items add to the open Ask Kepler chat when that chat can take a message, and start a new chat otherwise. While the repository's panel is showing in the Repos view, they add to its **Chat** instead, even with **Details** in front.

Click a chip in the composer or the conversation, or open a link, to go to that place in the repository's panel in the Repos view. This works when the Repos view is available and the repository is in Kepler. A branch link opens only while the branch exists. A link to a checkout that has no uncommitted changes now selects its latest commit. A link copied in a window on another machine opens only in a window on that machine.

### Branch warnings

A branch checked out in one of the repository's worktrees, other than the main checkout, shows a warning mark at its tip in either of these cases:

- It changes the same files as another worktree's branch: **Overlaps with *branch***, or **Overlaps with *n* branches**
- Its merge target has moved ahead of it: ***target* moved, rebase needed**

Hover the mark for details. To have Ask Kepler explain the warning, click the mark, or choose **Explain warning** from the branch's menu. Both are offered when the repository is in Kepler.

### Squash a branch

Squashing turns every commit on a branch since its merge target into a single commit. Uncommitted changes stay as they are. To squash a branch:

1. In the graph, right-click the branch and choose **Squash commits into one…**.
2. In the **Squash commits on *branch*** dialog, review the **Commits to squash** and edit the **Commit message**.
3. Click **Squash**.

When the squash is unsafe, for example with staged changes or a rebase in progress, Kepler refuses it and says why. When an agent is working in that checkout, the branch's menu offers **Ask agent to squash commits** instead.

***

## Commit details and compare

Select a commit, and the details pane beside or below the graph shows its **Commit details**: the author and dates, the message, the agent that made it, and the **Files changed**. **Files changed** is the same file tree as in the Changes overlay, with its own filter. Click a file, or **Open changes**, to read the diff in the graph's place. **Back to graph** returns to the graph. For a commit a checked-out branch has added since its base, **Open in changes overlay** moves the files to the full [Changes overlay](/kepler/review-changes#the-changes-overlay). To open every file straight in the overlay, Alt/⌥ + click or Shift + click **Open changes**. On a phone, the files open in the full overlay.

To compare commits, select 2 or more, or right-click and choose **Compare selected commits**. The pane shows the **Changes in *newer* since *older***: everything the selected commits changed. The pane offers **Swap direction** and **Close compare**. A compare between 2 commits also has **Ask about these changes**, which asks Ask Kepler about the compare, and **Copy link**.

Select a working-changes row to stage and commit that checkout's changes, or to hand them to an agent, from the same pane.

***

## Chat about a repository

To chat in a repository, you need to trust it first. See [Trust a repository](/kepler/settings-repositories#trust-a-repository). Each repository panel has a **Chat** tab beside **Details**: an Ask Kepler chat about that repository. It starts with suggestions such as **What changed on *branch* this week?** and **What is safe to clean up?**.

The chat runs in the main checkout by default. While the graph shows only one branch or task, it runs in that branch's or task's checkout instead. When an agent is working there, Kepler picks a checkout no agent is working in. To run a new chat in one of the repository's worktrees, click the line that names where it runs (**Change where this chat runs**) and pick the worktree. You can pick a checkout where an agent is working, and the composer then warns **An agent is working here. Both would edit the same files.** A chat keeps its place, so start a new chat to work somewhere else. The chat can read, change, and run things there, under your agent settings.

While the repository's panel is showing, even with **Details** in front, the graph's Ask Kepler items, such as **Ask about this commit**, add to this chat (see [Links to commits, branches, and changes](#links-to-commits-branches-and-changes)). Review comments on a commit or compare opened from this panel, and on uncommitted changes that no task holds, go to this chat too. See [Write and send a comment](/kepler/review-changes#write-and-send-a-comment).

While a repository is untrusted, or no longer in Kepler, its chats refuse the messages you send. For example, after you remove its trust in Settings, a notice above the message box reads **Trust this repository to keep chatting in it.**, with **Trust** to trust it again.

Every Repos view's tab shows a mark on its icon with the most urgent state of your repository chats across all repositories, the way a Tasks view's tab does for its agents. Archived chats do not count.

Repository chats are also listed in Ask Kepler's chat picker, with the repository's name. See [Ask Kepler](/kepler/ask-kepler).
