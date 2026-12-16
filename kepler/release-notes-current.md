---
title: Kepler 0.x
description: View the latest features, improvements, and fixes shipping in the current version of Kepler.
post_date: "2026-09-22 16:27:40"
post_excerpt: "View the latest features, improvements, and fixes shipping in the current version of Kepler."
product: Kepler
feature: Release Notes
content_type: release-notes
audience: all
plan_required: all
os_support: [Windows, macOS, Linux]
git_hosts: [github, github-enterprise, gitlab, gitlab-self-managed, bitbucket, azure-devops]
integrations: [claude-code, codex-cli, copilot-cli, cursor, auggie, opencode]
hosted_variant: both
status: preview
last_verified: 2026-12
llms_include: true
tags: [release-notes, changelog, whats-new, upgrades, version-history]
taxonomy:
  category: kepler
custom_fields:
    nav_category: "release-notes-current"
    nav_label: "Release Notes"
    nav_order: 70
    nav_parent: ""
    page_type: "content"
    layout: "release-notes"
    rank_math_description: "View the latest features, improvements, and fixes shipping in the current version of Kepler."
---
<kbd>Last updated: December 2026</kbd>

Kepler is GitKraken's **Agentic Development Environment (ADE)**: one place to direct coding agents across every issue and pull request assigned to you, in as many repositories as you need, at the same time. You bring the agent; Kepler attaches the context and carries the result through to a reviewed, mergeable change.

<img src="/wp-content/uploads/release-notes-hero-amethyst-oct-2026@2x.png" class="help-center-img img-bordered" alt="Kepler's top toolbar in the Amethyst theme, with the Update available button highlighted next to the Local environment picker, beside the Kepler planet logo.">

This release notes page tracks what's new and changing in the current version of Kepler, including new features, improvements, bug fixes, and breaking changes. Use it to see what shipped in the most recent release, confirm when a capability became available, or review changes before upgrading.

**Requirements and limits**

- This page covers the current version line of Kepler, 0.x. Archived version pages will be listed here as later lines ship.
- Each entry applies only to the specific release listed under its version heading.
- Kepler is in public preview. A GitKraken account is all you need to run it.
- Kepler updates itself. You're prompted to restart when a new version is published, and **Check for Updates** in the app menu asks straight away.

<a href="https://www.gitkraken.com/kepler/download?source=help_center" target="_blank" class="button button--basic ">Download Current Version Now</a>

New to Kepler? [Getting Started with Kepler](/kepler/kepler-getting-started) takes you from install to your first agent-run task.

***

<a id="v0-28-0"></a>
## Version 0.28.0

<kbd>Tuesday, December 15th, 2026</kbd>

### Highlights

- **Review GitHub pull requests and request reviewers.** A review no longer means a trip to GitHub. Reading the threads, answering them and asking for reviewers all happen from the pull request's menu, and an agent can do the same once you approve it.
- **A turn cut short by a crash carries on by itself.** Work you leave running survives a crash. An agent whose process died partway through a turn used to stay stopped until you came back and noticed.
- **Add several repositories from one dialog.** Setting up several repositories took one trip per repository, and scanning a folder added everything it found.

### Features

#### Pull requests

A review no longer means a trip to GitHub. Reading the threads, answering them and asking for reviewers all happen from the pull request's menu, and an agent can do the same once you approve it.

- Reviews and threads, in a GitHub pull request's menu, lists its reviews and their threads. Approve, request changes or comment, reply to a thread, resolve or reopen it, and dismiss a review.
- Manage review requests, in the same menu, finds the users and teams you can ask, removes a request and re-requests a review.
- Both work on GitHub Enterprise Server, which names an action your server doesn't offer instead of failing on it.
- Agents can read a pull request's reviews, submit one, answer its threads and manage its review requests. Each change asks for your approval.
- Hold a pull request back until it is ready: the GitHub pull request menu marks a draft ready for review or converts it back, Azure DevOps pull requests can be created as drafts, and a conversion that would clear reviewers' votes shows them first. Agents can open drafts and change draft status on both.
- Creating a pull request on GitLab, Azure DevOps or Bitbucket has a task field, filled in when you start from a task, so the new pull request shows on that task without attaching it by hand. Agents can name the task too.

#### Agents & terminals

Work you leave running survives a crash. An agent whose process died partway through a turn used to stay stopped until you came back and noticed.

- When an agent stops unexpectedly mid-turn, Kepler starts it again and asks it to continue, checking first whether its last action already took effect. It tries at most 3 times in 5 minutes, and a setting under Keep agents running turns it off.
- A session that stopped mid-turn and wasn't continued for you leads with Continue.
- A session that can no longer resume, but whose history Kepler saved, offers Continue in new session with that history filled in, instead of a blank conversation.
- An agent's question that has scrolled out of view gets a Needs answer chip above the message box, which jumps to it.
- Change an MCP server's connection settings from its page without removing it or re-entering its secrets. It keeps its name, scope and switches, and says when running sessions need a restart.
- Agents working in a task add the files you asked them to produce to its Resources, so a report or an export is one click away instead of a path in the transcript.

#### Repos

Setting up several repositories took one trip per repository, and scanning a folder added everything it found.

- Add Repositories lists the repositories Kepler found for you to pick from. Type a folder to narrow the list, paste a URL to clone, or create a new repository, all in one dialog that opens from the Repos list, Settings and a task's resource picker.
- Start new tasks from the branch your team actually works on: a repository can name its Default base branch, from the branch picker or its settings, instead of always using the remote's default.
- A repository's menu in the Repos list offers Remove repository.

#### Task groups

- A task can belong to several groups, so work that serves two projects shows under both. Its row carries one color per group.
- Task, selection and group menus pick groups from one Groups checklist, and the new-task composer can file a task into several.
- Dragging a task from one group to another moves it out of the first only, and dropping it on Ungrouped takes it out of all of them.

#### Everything else

- PDF files open in the file viewer instead of a "No preview" card.
- A file opened from the Resources panel has Previous file and Next file, and a full-screen image steps to its neighbors with the arrows or the Left and Right keys.
- Editing a note while someone else saves it no longer ends in a surprise: the editor names who changed it, shows what changed and offers to load the latest version.
- The Files tab offers Discard on changed files and untracked folders, as the Changes tab does.
- A task you open from a link, search or a notification shows in the Dashboard list while its panel is open, even when the active filters hide it.
- Run now works on a paused automation, so you can try one without resuming its schedule.

### Improvements

#### Performance

- Kepler uses less CPU in the background: Kep's idle animations pause while the window is hidden or unfocused.

#### Agents & terminals

- A limit on one Claude model holds only the sessions on that model, so a session on another model keeps working.
- Your phone stays quiet while you are at your computer, even with another app in front. Held notifications arrive once the computer is idle or locked, if they still apply.
- A pull request that a Claude terminal session opens shows on its task right away instead of minutes later.
- Wrap up on a Spending fast alert reaches only the sessions on the account that is spending.
- A session that fails to start shows the agent's own reason instead of "Internal error".
- A question's introduction shows above its fields, in chat and on the phone.
- A signed-out agent shows one sign-in row in the picker instead of a warning for every saved choice.

#### Insights

- The Rhythm card draws agents, you and automations as three stripes per hour, with the share of agent time that needed nothing from you.
- Open pull requests are listed by title with their stage, the stage bar starts with the work done before the pull request opened, and Pull requests gains a Merge stage.
- The Context card shows what a new session starts with for each agent, and opens a breakdown by part with compactions by week.
- Cost by day is colored by agent, Agents and models has a row per model version, and Tasks in progress shows each task's first work, last activity and pull requests.
- Discuss with Kepler adds the card to the Ask Kepler chat you have open instead of starting a new one.

#### Everything else

- A failed sign-in names the network problem behind it, through a proxy too, and offers Show Logs.
- View on a toast closes the Changes or file overlay for you, asking first about unsaved edits, instead of telling you to close it.
- Linear issues can be filtered by whether they have labels.

### Fixes

#### Agents & terminals

- After `/compact` or `/clear` in a terminal session, the agent gets Kepler's workspace guidance again with your next message.
- Codex chats in the installed app start with the GitKraken tools, and keep them after the app updates.
- A message sent while an account waits out a usage limit reaches the agent once the limit lifts, instead of staying held.
- A Codex account with most of its allowance left no longer holds messages until its weekly reset.
- Chat about this and Cancel on an agent's question work for every agent, not only Claude.
- Antigravity's questions show their options by name, and Codex's show the question's own text.
- Antigravity chat sessions no longer ask for approval on every Kepler tool call, and another agent can start one in a named mode.
- A saved model is kept when Kepler's list of models is older than the agent's.
- A terminal session whose conversation the agent no longer has says so instead of offering a Restart that can't work.
- Codex device sign-in on a Windows machine shows its link and code instead of timing out.
- An MCP switch applies to a server with a dot in its name, and Codex starts when a switch names a server the folder doesn't define.
- A prompt that Kepler, another session or an automation sent into a terminal is labeled with its sender instead of reading as your message.
- An approval waiting inside a collapsed group of messages shows.
- An agent in a new worktree starts once the commands set to Run on worktree creation finish, so it sees the skills and dependencies they install.
- A new task whose agent needs you to sign in asks right away, instead of showing checkout progress until the other worktrees are ready.

#### Pull requests

- The Changes view no longer says "No changes on this branch yet" for a branch with commits when the repository is busy.
- Azure DevOps pull requests show their real number, and their actions menu is back on the rows that lacked it.
- A Bitbucket repository cloned from ssh.bitbucket.org is linked to your Bitbucket account, so its pull requests show.
- One Bitbucket pull request whose target branch was deleted no longer empties the whole list.
- A GitHub draft pull request no longer reads as ready to merge.
- The pull request menu no longer shifts under the pointer as Merge and Close load.
- An issue or pull request that a starting task already holds is marked as taken in the link picker.
- A change to an issue is sent once, and is not repeated after a connection failure.

#### Remote and platforms

- A Windows machine where Defender blocked Kepler's setup script can be opened as a remote.
- Remote Access no longer drops and reconnects every few seconds when the relay keeps refusing the connection.
- Quit in a profile's window quits that profile only, and Quit All quits every profile.

#### Everything else

- Zoom In works with the + key on keyboard layouts where it sits on a different key than on a US keyboard.
- Up and Down keep walking the message history past a recalled prompt that starts with `/`, `$` or `@`.
- In Insights, a pull request merged or closed after its task was archived no longer stays open.

### Breaking changes

- Phone notifications for a finished reply are off by default, as on the desktop. Questions, permissions, approvals and errors still notify, and a choice you made yourself is kept.
- The Remove from group rows in task menus are replaced by the Groups checklist, where No group leaves every group.
- Scan no longer adds every repository it finds. It opens Add Repositories, where you pick which to add.

***

<a id="v0-27-0"></a>
## Version 0.27.0

<kbd>Tuesday, December 8th, 2026</kbd>

### Highlights

- **Make a usage limit last, and see what is on standby.** A tight usage limit no longer stops everything at once. Kepler holds back only the work it has to, shows you what it held, and lets you bring any of it back in one step.
- **Split a task's sessions into a side-by-side grid.** Watch several sessions of one task at once. A task's panel on the Dashboard is no longer one session at a time.
- **Rename, edit and clear a task's resources in place.** Tidy a task where you are looking at it. The Resources pane used to open or delete a resource, and everything else meant a trip to Manage resources.

### Features

#### Usage Saver

A tight usage limit no longer stops everything at once. Kepler holds back only the work it has to, shows you what it held, and lets you bring any of it back in one step.

- When an account's limit runs tight, Usage Saver puts only as many lower-priority tasks on standby as the account's pace requires, never one you messaged in the last 15 minutes, and brings them back as usage allows.
- See what is waiting from any page: an "on standby" count in the title bar opens a Usage Saver menu with each account's usage, when its tasks return and Resume all. The Dashboard lists them in an On hold section, and the palette has commands for both.
- A task on standby says when it returns ("On standby until ~Wed 9:40 PM"). Sending a message resumes it, as does Resume now, and Continue on another account moves the session to one that isn't being saved.
- Set a task to High priority or Low priority from its Usage menu, or pick Never put on standby from the notice.
- Usage Saver is on by default, in Settings next to the other usage limit choices.

#### Session grid

Watch several sessions of one task at once. A task's panel on the Dashboard is no longer one session at a time.

- Split a task panel's sessions into up to four cells: drag a tab to a cell's right or bottom edge, or pick Split right or Split down from the tab's menu. Move to sends a tab to another cell.
- A wide panel fits three sessions across. The grid folds when the panel gets narrow or short and comes back when there is room.
- Move a terminal out of the Terminals panel into a cell with Move to sessions, and back with Move to terminal panel.
- With sessions split, Changes and Resources cover one cell while the others stay live.

#### Task resources

Tidy a task where you are looking at it. The Resources pane used to open or delete a resource, and everything else meant a trip to Manage resources.

- Rename a resource from its menu or with F2, edit a note, describe a file and archive with Undo, all in the pane.
- Clear a dozen files in one go: Select on a section's heading gives its rows checkboxes, with Archive, Delete and Copy links, and Detach for missing worktrees.
- Fix a web link's address with Edit link instead of deleting and re-adding it, which lost its name.
- Add lists what you can attach: Note, Link, Pull requests, Issues, File, and Repo or folder.

#### Agents & terminals

- An agent's question, permission request or plan in a terminal session floats over the terminal's bottom edge instead of shrinking it. A permission request shows the command or diff with Reject, Always allow and Allow, answered by click or number key. A setting shows them as a one-line bar instead.
- A terminal session shows the same worktree status row as a chat: branch, changes, pull request and what to push or pull. Switch the task's worktree from it. One setting, "Show worktree status above the message box and the terminal", covers both.
- Weigh what each login has left before picking it: account rows in the agent picker and the account menus show that account's usage and its next reset.
- A stopped or archived session shows its account's usage, so you can tell whether resuming there will work before you do.
- Chats that belong to no task, such as repository and Ask Kepler chats, get the Spending fast alert and stop. A new setting in Settings → Tasks turns spending-fast alerts off altogether.
- When Claude's own settings turn Artifacts off, Kepler's Artifacts switches say so instead of appearing to do nothing.

#### Repos

- Copy link on a commit, a branch, the uncommitted-changes row or a compare copies a Kepler link that selects it, to paste into any chat or note.
- Kepler can point at several commits at once: a link to a set of commits highlights them in the graph, with a strip to step through them or show only them.
- Ask about a repository, a branch, uncommitted changes or a range of commits, and it travels with the request as a link, like a single commit does. Ask task lists the task's live sessions when it has several.
- A branch's warning icon offers Explain warning, which asks Kepler what overlaps or what moved.
- Open a commit's changes in the full overlay from its menu, or with Alt+click on Open changes.
- A repository chat can start in a checkout an agent is working in, with a warning that both would edit the same files.

#### Pull requests and issues

- Agents can create, update and delete Linear issues, Trello cards and Asana tasks. Deleting one asks for your approval.
- Agents can create, update and merge pull requests on GitHub Enterprise Server. A merge asks for your approval each time.

#### Everything else

- Start a task without opening an overlay: with no task open, the empty side of the Tasks list holds the new-task composer, and the task opens in the same place. Turn it off in Settings → Advanced.
- Settings → Advanced lists options that are still settling, with a filter, a reset beside each changed setting and Reset all.
- Copy contents, in the file viewer's toolbar and the Changes file header, copies a file's whole text with its own line endings.
- File menus offer Save as in the desktop app, where only remote windows had Download.
- On a phone, a worktree file opens in the changes viewer, so you can edit it and comment on lines by touch.
- Ctrl+Tab and Ctrl+Shift+Tab step through Ask Kepler's recent chats while you are in it.
- About shows Update ready with Restart to update once an update has downloaded, so the place you check your version also offers the update.
- Right-click an automation's row for Edit, Duplicate, Pause or Resume and Delete.

### Improvements

#### Performance

- Saving a file with the Changes pane or a task panel open does less work: Kepler runs fewer git commands and redraws only the figures that changed.
- Worktrees behind the switcher and Dashboard columns that are off screen no longer read git on every edit.
- A filtered commit graph keeps up with busy repositories, reading only the branches it shows.
- An open file that changes many times in a row is read fewer times.
- In a remote window, a session's conversation loads before its usage chip.

#### Task preview

- The merge target has one menu everywhere it appears: what is new on the target, Update, and Change merge target, with Review conflicts first when an update would conflict.
- Fold a task panel's header down to its title row by dragging the worktree row's edge or clicking the chevron. Folded, one chip shows the worst state among the task's worktrees.
- The header shows one pull request, one issue and one artifact chip, the one that most needs you, and counts the rest on Resources, so a task with many links no longer crowds it.
- The worktree switcher counts the other worktrees and groups them by repository, in an order that no longer shifts as their status changes.
- A task's planned worktrees show in its panel before its first session, with the reason when creating one failed and a Remove.
- Ctrl+click (Cmd+click on macOS) a worktree row's pull request badge to open it in a tab.
- Renaming a task in a crowded header gives the name room instead of squeezing it to a few characters.

#### Agents & terminals

- An account's nickname stands in for its login in pickers, menus, usage chips and session cards, and the CLI account can take a nickname too.
- Usage tips name when the window closest to its limit resets, and show pace forecasts.
- With several agents that take more than one login, the Agent menu has one Add another account row instead of one per agent.

#### Repos

- A commit's message takes the height it needs, up to a limit you set by dragging, instead of a fixed share of the panel.
- A commit's files are listed in the same tree as the changes viewer, and every commit file opens in that viewer.
- A repository panel remembers hidden details and its chat column across restarts.
- The Repos tab shows when a repository chat is waiting on you, failed or finished unread.
- A pull request's card in the graph names its title and author.

#### Everything else

- The palette's Recent tasks leads with the tasks you opened last, so switching between a few keeps them on top, and includes archived tasks you opened lately.
- Menus, pickers and chip menus open the moment the mouse button goes down. On touch they open on the tap, so a scroll that starts on a chip no longer opens its menu.
- Pull requests use the arrowed icon GitHub draws, and a queued one shows GitHub's merge-queue icon in amber instead of a color that read as blocked.
- With reduced motion on, small status cues such as running dots and the Saved check keep playing, and large entrances fade instead of sliding.
- Settings → Profiles lists each profile's servers with their machine, account, task count and last use, and any window can switch a profile's server.

### Fixes

#### Security

- Updated Electron to pick up Chromium and V8 security fixes.
- Updated bundled libraries to pick up their security fixes.
- A repository chat no longer takes new messages once you stop trusting its repository.

#### Agents & terminals

- A failed Grok turn no longer freezes the app.
- Agents get your login shell's PATH even when Kepler starts slowly, so tools installed through nvm, fnm or asdf are found and `node` MCP servers start.
- A Claude turn that finishes on its usage limit shows the limit banner and offers a fallback, instead of ending as if nothing happened.
- Continuing a Claude conversation on another account in a terminal no longer stops at Claude's account dialog.
- Answering Claude's request to read artifact comments in Kepler answers it in the terminal too, instead of leaving Claude waiting.
- Restart on a tab attached to a backgrounded Claude conversation brings Kepler's tools back.
- A terminal session's plan no longer opens empty, and a plan approved in Claude's own prompt reads Approved.
- A terminal scrolled back into view no longer shows interleaved text or a doubled status line.
- A terminal an agent starts is selected in the task's Dashboard panel, not only on the task page.

#### Git and tasks

- A branch no longer reads as landed, and its worktree as safe to delete, when the target only happens to hold the same lines or hasn't moved since the branch forked.
- In a partial clone, Kepler's background checks no longer download the files the clone left out.
- A pull request's checks and merge state no longer differ between lists, worktree rows and hover cards.
- Closing the New task overlay untouched no longer overwrites the draft you had saved.
- A Jira link whose issue was deleted, or that you can no longer see, says so instead of showing its last known state.
- A GitHub merge that was waiting for checks when Kepler quit is reported as possibly not sent, not as sent.
- Default folders saved in Settings show after you switch settings sections.

#### Repos

- Compare selected commits includes the oldest commit's own changes.
- A link to a commit lands on it when the link opens the repository's panel.
- A bare repository no longer shows errors for a working tree it doesn't have.
- A changes overlay opened on a commit closes with one Escape.
- A commit link you declined with Keep editing no longer opens on your next visit to the Dashboard.

#### Remote and profiles

- When a server is newer than this app, the screen says how to update installs that can't update themselves, such as Snap and Flatpak, and no longer offers a Replace that would be refused.
- Check for updates is no longer offered where it can't work, and an empty check no longer reads as up to date.
- Deleting a profile names the folder it actually removes, with a button to open it.
- A remote window takes its profile's color when its machine has none.
- A file open in a window that was hidden during a reconnect is re-read when the window is shown.

#### Everything else

- The caret and selection line up with the text in file and diff editors, including with proportional fonts and combining characters.
- A terminal taking focus in the background no longer selects what you typed in the palette, so the next key doesn't replace it.
- A click on a Dashboard panel cut off at the edge works the first time, then the panel slides into view.
- The panel strip stays on the same panel when the window is resized.
- Widening the window while you type in the side pane no longer moves focus to a new-session draft.
- A Board tab's hidden list stays a board and is named one.
- Resting the pointer on a Ctrl+Tab switcher no longer changes which row opens.
- Tab moves through a task panel in the order it is drawn, pickers name their lists for screen readers, and a settings checkbox is announced by its label alone.

### Breaking changes

- Remote windows always use this app's interface, and the "Always use this app's interface" setting is gone. Connecting updates an outdated server unless agents or terminals are running on it.
- Update, Rebase onto and Merge into are one "Update from…" row, and you pick rebase or merge in the dialog it opens. The Changes pane's Update, Review conflicts, Fetch and Merge buttons no longer have a dropdown.
- A click on a worktree row's pull request badge opens the pull request in the side pane. Its menu moved to right-click.
- A worktree whose folder Kepler can't find reads Missing instead of Gone.
- The palette's Frequent tasks section is now Recent tasks.
- A terminal's changes chip is replaced by the worktree status row, and its setting merged into the chat one.
- The Resources pane's Manage resources moved from the three-dot menu into Add.
- Usage pausing is now Usage Saver, and a paused task reads On standby.

***

<a id="v0-26-0"></a>
## Version 0.26.0

<kbd>Saturday, December 5th, 2026</kbd>

### Highlights

- **Browse a repo's commit graph with its agents in it.** See what your agents did in the history itself. Branches, commits and the tasks working on them sit in one commit graph inside Kepler.
- **See where your agents' time and money go.** Tune how you work with agents from what they actually did. Cost, waiting and pull request progress are gathered in one view.
- **Give a task a budget and get told when it spends fast.** Keep agent spending in check. A task stops and reports when it spends its budget, and Kepler tells you when one spends unusually fast.

### Features

#### Repos

See what your agents did in the history itself. Branches, commits and the tasks working on them sit in one commit graph inside Kepler.

- A Repos tab on the Dashboard and a commit graph tab in every task show each repository's full history, with the agents and tasks working on each branch marked in it. The Dashboard tab is marked Experimental.
- Ask Kepler about a commit or start a task from it from its right-click menu, and the commit travels with the request as a link.
- Repository chats, stars and groups live in the Repos view, and a new repository chat lets you search for the checkout it should run in.
- Compare selected commits, or a checkout's uncommitted work with its merge target, in a changes viewer built into the graph. It also opens commits that no checkout holds.
- The palette has a Repos tab that finds a repository and opens its panel.

#### Insights

Tune how you work with agents from what they actually did. Cost, waiting and pull request progress are gathered in one view.

- An Insights view, marked Experimental, shows your tasks with their lifetime cost and pull requests, how long pull requests spend in each stage, what waited on you, approvals and tool calls.
- Costs include an estimate for turns whose agent reports no price.
- Discuss a card with Kepler, or attach one to an Ask Kepler message.
- Settings → Insights sets how long its history is kept.

#### Budgets

Keep agent spending in check. A task stops and reports when it spends its budget, and Kepler tells you when one spends unusually fast.

- Give a task a Small, Medium or Large budget from the new-task composer or at any time after. Sizes follow each account's own usage limit, or dollars for pay-as-you-go keys, and can be changed in Settings.
- A task stops to report once it has spent its budget.
- A Spending fast alert names the task and offers Wrap up or Stop. "Stop tasks that spend unusually fast" stops them for you, and is off by default.

#### Task preview

- Take a branch from first edit to merge in the Changes pane: it says where each step stands, from uncommitted changes to the merge target ("2 of 4 commits to push"), and offers the action that moves it on, such as Commit, Push, Pull, Update or Create pull request. Change the merge target from its chip.
- The header lists the task's worktrees and folders as rows, each with its own Open in, Run, Terminal and menu, its changes against the merge target and its pull request. Fold it to one row from the worktree switcher or by dragging the splitter.
- Changes and Resources open beside the session instead of in its place, and the width is remembered per task. Pull requests, issues, notes and files open there as preview tabs with Back and Open in tab.
- Blue dots mark what an agent changed or attached since you last looked, on side tabs, worktree rows and Resources rows, in every window.
- A merged worktree says which pull request merged it and whether everything is on the target and safe to delete.
- A chat's message box shows its branch, changes, pull request and what to push or pull, and a terminal's status bar shows the branch with a changes chip. Both can be turned off in Settings.

#### Pull requests and issues

- Merge and close pull requests on GitHub Enterprise, GitLab, Bitbucket Cloud, Bitbucket Data Center and Azure DevOps from Kepler, as on GitHub.com, and reopen them where the provider allows. Create one on GitLab, Bitbucket and Azure DevOps from the add dialog's pull request tab. Azure DevOps Services needs an OAuth connection for these.
- Every pull request's three-dot menu lists the actions that are available right now, and says why one isn't, such as a draft or a pull request already in the merge queue.
- Agents can create, update and merge pull requests on GitHub.com, GitLab, Bitbucket and Azure DevOps, and create, edit and delete issues in Jira, GitLab and Azure DevOps. They can also search GitHub issues within a repository and manage their relationships.
- An agent's pull request merge can be approved once, for the whole session, or always.
- Read issues and pull requests from several accounts of one provider at once, and pause a provider's reads in a profile, from Settings → Integrations.

#### Task status

- A task whose work has landed reads Merged, and Done means finished. "Mark tasks Done" in Settings → Tasks chooses when a merged task becomes Done: when merged (the default, so nothing changes), when its linked issues close, or only when you say.
- Rename how each status reads on the board and in menus, in Settings → Tasks → Status names.
- A Done you set yourself is withdrawn when the task gets new commits or a new pull request, so restarted work doesn't hide in Done.
- A finished task's row says Ready to archive.

#### Agents & terminals

- Move a session to another task from its menu, keeping its conversation, terminals and worktree.
- Worktrees Claude Code makes for itself become Kepler worktrees on the session's task, where you can see and review them. Empty ones are cleaned up.
- Answer or cancel an agent's question in Kepler as in Claude's own dialog. A terminal question can be collapsed to a Question waiting bar, offers Chat about this for Claude, and takes number keys for its options.
- Prepare for a Break, in the Window menu and the palette, interrupts working sessions and compacts large idle ones in one step. Messages queued behind an interrupt are held for you to send or edit.
- Terminals draw images inline. Hovering an image chip such as [Image #1] shows the pasted image, and hovering a pull request link shows its state.
- Claude's context meter marks where it will compact on its own.
- Prompts Kepler sends to Claude and Pi terminals fold to one line, and a Claude terminal reply can be read aloud from a speaker button on its end-of-turn line.
- A session waiting for a usage limit to reset says when it will continue instead of showing a failed turn. Agents that report no reset time get their queued prompts retried on a timer.
- Grok Build 2.x is supported, including sign-in from a remote window. A Cursor CLI that has switched to Grok Build runs as Grok Build, and a Cursor session can continue there.
- Copilot chat sessions at the auto level run with Copilot's Assisted approvals.
- Settings warns when an inherited `ANTHROPIC_API_KEY` or token can override a Claude sign-in, and a credit failure points at it.
- A custom terminal agent that reports how to relaunch itself can be resumed after a restart.

#### Palette

- New commands add or clone a repository, create a project or task group, add a remote machine, open a terminal, switch theme, go to a Dashboard view and set the default agent.
- Archived tasks rank alongside live ones, and Ask Kepler is placed by the shape of your query.
- On a phone, tapping the task name opens the palette, and holding it opens the task's menu.

#### Everything else

- Start a new task in a task group from the composer or the group's menu. New tasks from the launcher are filed into a matching group on their own, which "Automatically group new tasks" turns off.
- Ctrl+click (Cmd+click on macOS) a task or session link to open it as a Dashboard panel beside the others.
- Move panel to start and Move panel to end, in the panel menu.
- A Needs attention task you opened stays in its section until you move on.
- Edit and save a text file outside any worktree in the file viewer.
- Selecting several files in Changes gives them the single-file bar, with a count and previous and next.
- Pick a project's repositories and color while creating it.
- "Widen the message box with the conversation" makes the chat input follow the conversation width.
- Dictation can keep its model loaded for a faster start, with "Keep model loaded" in Settings → Voice.
- Kepler reopens every profile that had a window open, or one you choose, and Quit quits them all.

### Improvements

#### Performance

- Kepler opens sooner, and windows and pop-outs open faster.
- Long streaming replies stay smooth as they grow, and long chats follow the newest line in fewer steps.
- All 16 terminals of a full Dashboard grid draw on the GPU, for smoother scrolling and typing.
- A Dashboard with many panels scrolls and resizes more smoothly, switching views is quicker, and panels stop redrawing when another worktree commits.
- A new task starts sooner, and deleting a task with many sessions finishes faster.
- The palette shows a full first screen at once, without a loading flash.
- Kepler uses less CPU while idle and less memory with many tabs open.
- GitHub pull request lists refresh faster with fewer requests.
- A remote or phone window loads faster, and a WSL server starts faster.

#### Agents & terminals

- The usage chip names the limit window that is warning, and the account sits in its card, where you can switch it even when a usage read failed.
- Read aloud is a start and stop toggle, and a speed or voice change applies to the read under way.
- Antigravity usage is read through the agy CLI (1.1.11 or later).
- A Stop on a terminal session shows Stopping until the turn ends.
- Starting a sign-in while an earlier one is still running replaces it instead of being refused.
- A failed agent install names its cause, such as Windows blocking the installer or an npm install that left the program out.

#### Pull requests and issues

- A pull request's checks and merge state read as plain phrases ("Checks passing", "Blocked by branch rules") with their own icons, and a pull request in the GitHub merge queue shows as Queued.
- An agent's GitHub merge waits for running checks and is refused when checks already failed.

#### Everything else

- A dropped update download resumes where it stopped, and Windows installers are verified without a PowerShell check that could time out.
- A window whose page stops responding reloads on its own.
- Settings names which account's sign-in failed, offers Disconnect for that account, and Add account for providers that allow several.
- The composer's footer opens agent settings and the budget as menus, with a summary on hover, and sends with an arrow button.
- On a phone, the new-task launcher fits the screen and a session's composer rests as one row until you tap in.
- Searchable pickers open a row's choices beside it, and the keyboard reaches every row.
- Palette commands have short names, and those that open a dialog end in "…".
- Tooltips switch straight to the next one, and a sideways swipe over a tooltip scrolls what is under it.
- The Dashboard and the task page work better with screen readers: a main landmark, named controls and one announcer, and toasts over an overlay can be reached by keyboard.

### Fixes

#### Security

- Updated Electron to pick up Chromium and V8 security fixes.
- On Windows, a session id that could reach outside Kepler's data folder is refused.
- A run approved by an Always rule no longer runs if you remove the rule before it starts.
- Kepler no longer passes the terminal resume token of the terminal it was launched from to the shells and agents it starts.

#### Agents & terminals

- After /compact or /clear, the agent gets Kepler's workspace guidance again instead of working without it.
- A session paused for a usage limit no longer resumes within the minute when its account has no credit left.
- A question you answered in Kepler is no longer raised a second time.
- OpenCode no longer runs a prompt Kepler sends it twice, and its MCP servers show the right sign-in state and switch on and off.
- A Claude terminal keeps the model you switched to with /model instead of reverting to the old one.
- Kepler notices when you sign in again in an agent's CLI and resumes the sessions waiting on it.
- Codex accounts with a monthly limit show it as monthly.
- Copilot chats are named after your prompt, not Kepler's context.
- Kepler's guidance no longer shows as your words in terminal Reading mode, and Codex no longer gets it twice after a reattach.
- Messages around a tool call are no longer merged into one bubble with broken code blocks or tables.
- Pull request links to merged or closed pull requests show their state card.
- Continue here and Fork work on an imported session whose recorded folder differs from the task's worktree.
- Apps launched from the Dock or Finder on macOS run agents with your own tools ahead of the system's older ones.
- Remote sign-in works with Claude CLI 2.1.332.
- Antigravity signs in on the first try, and picking the Antigravity app instead of its CLI no longer breaks it.
- Auggie 1.2.3 starts sessions, and Windows no longer offers an Auggie update that could only fail.
- Grok sessions on Windows no longer fail to start on an unexpected answer from the agent.
- A terminal is sized correctly after scrolling back into view, a zoom or a display change.
- Win+V clipboard-history image pastes register in Windows terminals.
- Agents reading a running terminal session no longer get an empty history.

#### Composer and voice

- Starting a task with an attachment you removed is refused before the task is made, keeps your draft and names the missing file.
- Pasting or dropping a folder adds it as a reference, and start failures name their cause.
- Typing a code block with a dead-key backtick no longer breaks the editor.
- A stopped chat that accepts replies has its composer actions enabled, and one whose worktree was deleted is locked with Resume available.
- Dictation stops when you send, and the terminal mic works from an unfocused panel.

#### Git and tasks

- Push and pull are no longer cut off after 60 seconds.
- A task on a same-repository pull request launches when the remote isn't named origin.
- A base you chose to keep local is no longer fetched or fast-forwarded when a task starts.
- A new branch in a repository's own checkout starts when its base branch is gone.
- On Windows, a worktree folder left by a partly failed delete no longer blocks later launches on that branch.
- A task no longer reads Done before its work has landed, and no longer drops out of Done when a read fails.
- A failed git command shows git's error instead of line-ending warnings.
- A paused cherry-pick or rebase chip clears when a commit finishes it.
- Launching a task opens its real panel at once, without a hitch, and a failed launch no longer offers a Retry that duplicates it.
- Comments on a task note go to the selected session, then the note's agent.
- A task's notes that don't fit in the agent's instructions are listed whole instead of cut mid-note.

#### Remote and phone

- iPhone notices close when you answer or read the item, don't ring while Kepler is open on the phone, and the app badge stays current.
- A tapped notification reaches its task after a page reload, and one for an answered request no longer opens an empty sheet.
- Touch selection in chat keeps your selection and offers copy.
- A line comment box fits a phone-width diff.
- A remote window no longer refetches its startup data on every load.

#### Everything else

- Row commands such as Star and Archive picked in the palette run, and the palette keeps your place when tasks update.
- The branch menu's choices for each branch can be reached by keyboard.
- Dragging from a review comment's + across line numbers selects the range.
- Review comments on a checkout the task doesn't hold reach the task's session.
- Pasting an abandoned or completed Azure DevOps pull request link finds it.
- The setup popover stays open when opened from Settings.

### Breaking changes

- Terminal reading mode toggles with F9 instead of Ctrl+Shift+X, as "Toggle reading mode".
- The Tasks Progress axis is now Status, and the Todo's PR and issue Status is now PR/Issue state. Saved views move over, and typed `progress:` still works.
- The Todo no longer has a Create pull request button for GitHub. Create in the Changes pane opens the provider's page.
- Pull request menus no longer edit a title or description, except on GitLab Self-Managed.
- Ctrl/⌘ + P (Cmd+P on macOS) is Go to file everywhere, so the Changes file filter moved to Ctrl/⌘ + Shift + F (Cmd+Shift+F).
- Quick look and Archive appear at a task row's end on hover.
- Remote windows no longer work with servers older than v0.22. They offer to update the server and name the sessions an update would end.

***

<a id="v0-25-0"></a>
## Version 0.25.0

<kbd>Wednesday, November 25th, 2026</kbd>

### Highlights

- **Create, merge and close GitHub pull requests in Kepler.** Finish the work where you started it. The last steps of a task, opening the pull request, getting it through CI and merging it, no longer need a browser tab.
- **Type into a stopped session to resume it.** Pick a conversation back up by answering it. A stopped session no longer needs a separate Resume before you can type.
- **Have each reply read aloud as it arrives.** Listen to an agent while you do something else, and stop looking for the model setting.

### Features

#### Pull requests and issues

Finish the work where you started it. The last steps of a task, opening the pull request, getting it through CI and merging it, no longer need a browser tab.

- Create a GitHub.com pull request from the Todo, then edit, close, reopen, merge or add it to the merge queue from its preview or its task. Kepler shows whether a merge completed, was queued or is blocked.
- Close a GitHub issue with a reason, reopen it or delete it from its preview, its link card or its task, on GitHub.com and GitHub Enterprise. Deleting asks you to confirm.
- An agent can stop polling CI: it watches its pull request and is woken when checks pass or fail, a review or comment arrives, a conflict appears, the merge queue moves, or it merges. A failure report names the failed checks and quotes their logs.
- Agents can create, edit, close and reopen GitHub issues on the account you name, and deleting one always asks for your approval.
- `#1234` in a terminal or a chat opens the pull request or issue when the task links one with that number, and shows its state card on hover.
- A pull request or issue link in a chat shows the same card as a task's link chips, with the link's own right-click menu.

#### Resuming sessions

Pick a conversation back up by answering it. A stopped session no longer needs a separate Resume before you can type.

- Type a reply into a stopped or archived chat or terminal session and send it: Kepler resumes the session with the agent, model and account the bar shows, then delivers the reply.
- Stopped chats, terminals, external conversations and archived sessions share one resume bar that says what happened and leads with the fix: Sign in, Resume anyway, Open agent settings, a missing folder that Resume recreates, or another account when this one is at its limit.
- Every composer and the terminal bar have the same agent, account and usage controls, and the terminal's agent button opens the settings popover chat has. The account shows once, as a badge on the usage chip.
- Switch account or agent from a session's settings popover or its usage card. A choice that can't carry the conversation is marked New session and asks first.
- Continuing in a new session opens a filled-in draft with a Continues from card instead of launching at once, so you can change the prompt or the agent before it starts.
- Draft session tabs follow you to every window, remote ones included.
- An archived Ask Kepler chat picked from search or the panel's history opens read-only, and a reply restores it, instead of opening a blank chat.

#### Voice

Listen to an agent while you do something else, and stop looking for the model setting.

- Continuous reading, next to the chat mic and in a terminal's status bar, reads the latest reply and then each new one, and says when the agent is waiting for you or a turn fails.
- Pause a read, resume from the same sentence or skip to the next reply, from a bar above the chat input or the terminal's status bar.
- Every mic and read-aloud button opens a menu that shows the model in use and downloads or switches to another, so setting up dictation no longer means leaving for Settings.
- The title bar shows dictation and read aloud while they run, with the words being heard or read, and a click stops them. On the phone the status chip does the same.
- Dictation pauses a read so it isn't spoken into the mic, and the reply to a dictated prompt is still read.

#### Agents & terminals

- Reading view replaces a terminal session's Transcript button: read a running terminal session as a conversation without restarting it, opening on the latest turn, and Escape returns to the terminal.
- A Claude plan in a terminal session opens in Kepler's plan review, where Approve picks the mode to continue in and Request changes sends your feedback back in the same turn.
- A terminal's status bar shows how many tasks an idle agent still runs in the background, such as a dev server, with their descriptions on hover.
- With only Claude Desktop, the Codex or ChatGPT app, the GitHub Copilot app or OpenCode Desktop installed, Kepler runs the CLI that app keeps instead of finding no agents, and Settings offers to install the standalone CLI.
- A coordinating agent can compare the usage left on each of your accounts before choosing where to start a session.
- Send anyway delivers a message that is waiting for a terminal's input line to clear, without you finding and emptying the line first.

#### Chat

- Run a shell command an agent suggests without copying it to a terminal: a shell code block gets a Run button, shows its output under the block, and the agent is told the result.
- Prompts from other sessions and automations fold into one line naming the sender and the first sentence, so a supervised session's transcript reads as your conversation, not other agents' traffic.
- A failed tool call shows its error's first line without being opened.
- Links to a Kepler task, session or note show the record's name instead of a long address, in the transcript and in the composer, with a hover card in the transcript.
- A session's first line says how it was started (delegate of, reviewing for, follow-up to, started by) and links to that session.
- A fork's Continues from notice names an archived source and opens it, where it can be restored.

#### Profiles

- A profile made on two computers can share one server on a host, so tasks made from one show on the other. Settings → Profiles and the account menu list a host's profiles from other computers, to open here or remove.
- Adding a profile a host already has, or first connecting one, offers the host's existing profile instead of quietly starting a second server.
- Opening a host's profile asks which of this computer's accounts to sign in with, so it opens straight onto the host.
- The tray menu marks a profile that is still running after its last window closed.

#### Dashboard

- `is:archived` finds archived tasks in a Dashboard search.
- Quick look and Archive appear right after a task row's title on hover, and the star keeps one place before the title on every row.
- Right-click anywhere blank in a panel header for the task menu, not only on the task's name.
- List titles with nothing happening on them are dimmed, so active sections stand out.

#### Everything else

- Import workspaces and conversations from T3 Code, next to Conductor, Orca, herdr and Vibe Kanban.
- Take a file off another machine: file menus in a remote window or a browser tab offer Download, and the desktop app saves a large file straight to disk.
- Markdown file previews show local images, and reload them when the file changes.
- The phone palette lists commands and todos like the desktop one, and a pasted pull request or issue link offers to open it as a todo or start a task from it.
- In the palette, the left and right arrows switch tabs while the search field is empty.
- Auto-hide closes the floating Ask Kepler panel when you click outside it, for using it as a quick popover. It is off by default, in the panel's right-click menu and Settings.
- Time fields take typed times such as "9p" or "21:30" and list every 15 minutes, in the automation schedule and Hold until.

### Improvements

#### Performance

- A long chat stays responsive while a reply streams in.
- A session that links other sessions starts sooner, without reading their whole history first.
- With reduced motion on, dragging a split and other live changes no longer make the whole window do extra work.

#### Agents & terminals

- Kepler's own prompts to Claude, Pi and OpenCode terminals (another agent's message, a retry, a usage-limit continue) are handed to the agent instead of typed into its input box, so a half-typed draft neither delays them nor gets mixed in.
- A retry or continuation Kepler sends shows as From: Kepler with its reason, so it doesn't read as something you typed.
- Claude Code's file and URL links are clickable in Kepler terminals.
- A new task's first message carries snapshots of the tasks and sessions it links, so an agent without Kepler's tools, such as Cursor or Grok, can read them.
- The MCP server list groups servers by where they apply: all repos, this repo shared with your team, or this repo for you only.
- Turning off artifact comments applies to terminal sessions too, and Settings lists the running ones that need a restart.
- A terminal session started before 0.24 offers a restart when idle, to move onto the current background process.
- An exited terminal keeps its whole final screen after a restart, however long its output was.
- The text Kepler adds around another agent's message is shorter, so less of a terminal fills with framing.
- The resources dialog is rebuilt around picking: select repositories, folders, issues and pull requests from one list per tab, and nothing changes until Save changes.

#### Usage limits and accounts

- When a usage limit stops a delegate or reviewer, its banner names the session that decides whether to continue and links to it, and your own Continue and Wait stay available.
- A worker its planner already replaced no longer wakes at the reset and spends the new window. The session that started it is told when the limit resets instead.
- Coordinating agents can see that a session's prompt is held for a usage limit and when it will go out, so they don't start the same work twice.
- Redeeming a usage-limit reset says what it refills before you confirm and what was refilled after.
- The session menu groups Switch account, Continue in Chat or Terminal, and Continue in new session together.

#### Remote and SSH

- Remote windows use this app's interface by default. When the server runs another version, the window offers to update the server or this app.
- A server shared by two computers signed in to different GitKraken accounts asks before switching accounts, instead of flipping on every connect.

#### Everything else

- The title bar's search field narrows to fit the room it has before any label collapses, and its counts stay visible.
- Its tooltip lists what needs you, what is unread and what is working as separate counts, for this machine and each other one.
- Settings grows taller on tall displays and keeps its margins in short windows.
- Worktree cleanup filters show their counts while checks are still running.
- Dragging a Dashboard preview panel highlights the panel whose place it will take.

### Fixes

#### Security

- Updated Electron to pick up Chromium and V8 security fixes.

#### Agents & terminals

- Kepler no longer deletes files an agent wrote into a task's attachments folder when it starts.
- A task started from its prompt no longer gives Claude that prompt twice, and the prompt card no longer shows a second copy.
- A resumed Claude chat stays on its conversation's model, without stray "Set model" messages in the conversation.
- A switch between Chat and Terminal that can't carry the conversation puts the session back, instead of starting a fresh conversation and saying it continued.
- A permission request left unanswered when Kepler quit no longer comes back as a live prompt.
- Agent questions with optional fields, yes or no fields or no fields at all are shown, instead of being declined with nothing on screen.
- The Other field under an agent question no longer sends on Shift+Enter or on the Enter that confirms an input method's conversion.
- Messages from other agents are no longer held back after a one-key menu choice in Claude Code.
- A prompt from another session or an automation that is resent after a usage limit keeps its sender, instead of reaching the agent as your words.
- A Claude session moved to another account no longer asks again to trust its task's attachments folder.
- Claude terminal sessions start on machines whose managed policy forbids extra MCP servers or plugins, instead of exiting at launch.
- Antigravity CLI sessions can call Kepler's session and task tools, which it used to refuse.
- Antigravity Chat launches on Windows when the CLI's version can't be read.
- Auggie signs in on 1.2.2 and other newer releases.
- Installing Claude Code or OpenCode works with npm 12, and agent installs work under Windows' default PowerShell policy.
- Updating OpenCode no longer fails when your default Node differs from the one that installed it.
- A slow first launch of a newly installed agent on Windows no longer fails before the agent has started.
- A session's MCP menu no longer shows every server on while the agent starts.
- Recreating a worktree no longer breaks its setup command by updating the branch under it.
- The working icon on a terminal's status bar and tab spins again.
- With "Open links with a click" on, a click opens a link in an unfocused terminal.
- A terminal restored after a restart shows at its own size, with the cursor under its last line.
- A file path Claude Code wraps beside an `[image]` label is linked.
- Picking the current account in the Resume menu resumes the session.

#### Voice

- The dictation shortcut works in every composer, including Ask Kepler's new chat and the new-task launcher.
- A mic hidden behind another tab stops recording, and no longer shows as recording when you come back.
- Installing Parakeet no longer fails when a Qwen model is removed during the download.

#### Remote and phone

- Kepler added to an iPhone's Home Screen keeps your sign-in.
- Scrolling a long changes list on a phone no longer opens files.
- A remote browser recovers from a dropped connection instead of showing a "Failed to load" error.

#### Everything else

- Arrowing through the Dashboard list no longer pulls keyboard focus into a task that was still loading.
- A dragged Dashboard preview panel lands on the panel under the pointer.
- The Changes overlay stays open when you start a line comment from the gutter.
- The title bar's Ask button opens Ask Kepler's chat, not the terminal tab you used last.
- Opening a file in an editor works on Windows when the editor's path has a space, such as VS Code under Program Files.
- The Windows file-watching helper no longer crashes when a folder stops being watched.
- When a worktree's folder can't be fully removed because of files you lack permission to delete, Kepler names the file and says you can delete the folder yourself.
- A deleted task's folder is removed with it.
- Issues and pull requests on a self-hosted provider open when their link uses http and the connection uses https.
- Providers no longer show as unavailable when Kepler starts offline or wakes from sleep.
- A Jira connection whose credential is refused is marked for reconnecting.
- A focused Dashboard row shows its keyboard focus in forced-colors mode.

### Breaking changes

- "Continue as" is now Switch account, and "New session from this one" is now Continue in new session.
- A terminal session's Transcript button is now Reading view, and its Read last reply button is replaced by the reading bar.
- Switching tabs, closing Ask Kepler or leaving the page stops dictation and read aloud, and keeps the dictated text in the draft without sending it.
- In the palette, the right arrow no longer jumps from a task to its files. Use the Files tab.
- Deleting a profile no longer removes its servers on other machines, since another computer may use them. Remove one from Settings → Profiles.
- With remote windows on this app's interface by default, connecting updates an outdated server even while other devices use it. Turning off "Always use this app's interface" restores the old behavior.

***

<a id="v0-24-0"></a>
## Version 0.24.0

<kbd>Friday, November 20th, 2026</kbd>

### Highlights

- **See everything that needs you from the title bar.** Know what needs you without opening a menu, and get to it in one press.
- **Answer your agents from your phone, even when locked.** Step away from your desk without leaving agents stuck on a question until you get back.
- **Dictate to terminal agents as you speak.** Talk to a terminal agent instead of typing, without leaving your machine.

### Features

#### Search Kepler

Know what needs you without opening a menu, and get to it in one press.

- A Search Kepler field in the middle of the title bar opens the palette and shows at a glance what needs you, what is unread and what is running, on this machine and your others.
- The palette's first screen lists every task waiting on you, so clearing your queue starts from one place. The phone gets a chip with the same states.

#### Phone notifications and approvals

Step away from your desk without leaving agents stuck on a question until you get back.

- Your phone gets a notification when a session needs you, and it clears once you answer anywhere.
- Answer an approval from a sheet on the session, from the palette, or straight from the lock screen, where buttons appear only for requests that are safe to answer there.

#### Voice

Talk to a terminal agent instead of typing, without leaving your machine.

- Dictate into an agent terminal from the mic in its status bar and watch your words appear as you speak: each phrase goes in when you pause, and saying "send" submits it.
- Toggle dictation (Ctrl/⌘ + Shift + Space) acts on the focused session.
- Parakeet joins Qwen and Whisper as a local dictation engine, faster and covering English and 24 other European languages, on GPUs that support it.
- Settings → Voice picks your microphone and speaker and checks both, so dictation and read-aloud use the devices you mean.
- Right-click a terminal's read-aloud button to change engine, voice and speed without opening Settings.

#### Agents & terminals

- Pick the tools a task needs: switch MCP servers on or off for one session from the composer, and save the switches in a preset.
- Agents can list, start, read and stop terminals, and a Run command can be set to ask you before an agent starts it, so a deploy stays behind your approval while the rest run freely.
- Always approve is offered for destructive requests too, after a confirmation that names what is at risk, so an agent working overnight stops waiting on you for the same rebase.
- A shell or Run command that failed or was killed stays after Kepler restarts, with its final screen and exit code, so you can still read what went wrong.
- A new session's composer shows the task's saved prompt and whether it goes out as the first message, as context or not at all.

#### Dashboard

- Work the task list from the keyboard: I stars, E archives, U toggles read, H holds, R renames, O opens, S sets progress, X selects, and J and K move.
- Quick look opens a task's preview over the grid, so you can check on a task without rearranging your panels, and Open as panel adds it.
- A Smart sort lists what needs you first, then unread, starred and recent, and keeps on-hold, Done, Later and archived tasks below active work.
- Find where a dev server or shell is still going with `has:terminal`, or the rest with `no:terminal`.
- Delete task groups together with their tasks, and the dialog lists the worktrees it would remove and keeps any with unsaved or unpushed work.
- Move a task to another group or a new one from its group chip, and turn grouping by your groups on or off from a toggle beside View (Shift+G).

#### Settings

- Settings opens over the page you are on, so you can check or change a setting without losing your place, and it can pop out into its own window.
- Settings is reorganized around agents, their tools and the app: each agent opens its own page, Agent tools, Approvals and Chat and terminal get pages of their own, and one default applies to every agent unless its page overrides it.
- Settings search finds a setting by its own name and opens right on its control.
- Drag Settings' top or bottom edge to resize it; Kepler remembers the height per window.

#### Everything else

- Open in new window works for a file or folder you open, not only a task's Changes, so a file can sit on a second screen at the line you were reading.
- A daily or weekly automation can run at several times of day, so one automation covers 9:00 and 15:00, and Ask Kepler can set that up.
- A self-hosted provider token can stay on this device only, never uploaded to your GitKraken account, and can be moved either way later from its Settings row.
- An "Open links with a click" setting under Appearance → Terminal opens terminal links without holding Ctrl/Cmd.

### Improvements

#### Performance

- Waking a session with a very long history no longer freezes Kepler while it loads.
- Switching Dashboard views and picking a tab respond sooner, and a hidden draft keeps its undo history.
- Opening a dialog or maximizing a panel no longer lags in a window with many tasks.
- Remote windows and the phone recover faster after a dropped connection.
- Terminals restore more faithfully after a restart or in a new window, and use less CPU on heavy output.
- Resizing one window on macOS no longer makes your other Kepler windows redraw.

#### Agents & terminals

- Quiet terminal sessions nobody is watching now sleep like chat sessions and wake on your next send, while a running dev server keeps a session awake. Task agents and Ask Kepler chats get separate idle-sleep settings.
- Agent CLI updates gather in one title-bar chip with Update all, Skip these versions and an Agent updates section in Settings, and Cursor and Antigravity updates are now found too.
- A session still running an older agent version offers a restart once a newer one is installed, and stays quiet while it is working or waiting on you.
- A retry, a usage-limit continue or another agent's message waits for you to finish a half-typed terminal line, instead of landing in the middle of it.
- "Unable to resume" offers Resume anyway, after a warning, when Kepler can't prove the earlier process has ended.
- Antigravity, Codex, Grok, Cursor and Pi terminals no longer stop on a "trust this folder?" question in a folder you trust in Kepler, so automations there don't time out.
- Sub-agents show as summary cards with their prompt, result and step count, and long sub-agent transcripts load in pages.
- New Antigravity sessions start in Chat by default and need no separate download.
- Auggie 1.2 is supported, so you can update the Auggie CLI without losing it in Kepler.
- A file dropped onto an agent terminal in a remote or browser window shows that it is uploading.

#### Usage limits and accounts

- Usage-limit notices say what Kepler did about the limit (switched accounts, waiting, or needs you), with Switch account and Stop waiting on the bar.
- Each usage limit leads with its reset countdown, so you can see when you can work again at a glance.
- Codex terminals show the retrying banner while a model request is retried, so a stall explains itself.
- Estimated cost reads in whole dollars, and the session hover card shows the context share instead of a bare figure that looked like a charge.

#### Dashboard

- An automation marks its task Done when its run finishes, so finished automation work leaves your active list on its own.
- The side pane opens on its own only when a worktree has changes, by default; Always and Never are in Settings.
- Opening a task that another view already shows switches to that view instead of adding a duplicate panel.
- An unread task you open stays in the Inbox's Unread section until you move on, so its row doesn't jump away under your cursor.
- Click a focused row again to close its lone preview.

#### Remote and SSH

- A failed remote connect says why (a server that isn't responding, port forwarding refused, a full disk, an unwritable home folder), and offers Restart server.
- An SSH connect, install or update asks for your sign-in once instead of several times when your SSH client doesn't share connections.
- A WSL server that Windows' localhost relay can't reach connects through `wsl.exe` instead of failing until `wsl --shutdown`.
- A repository's settings warn when WSL reaches it on a Windows drive, where git, file watching and agents run much slower, and suggest cloning it into Linux.

### Fixes

#### Agents & terminals

- A session that showed "Unable to resume" or stayed stuck after a restart resumes, including on Windows machines that restrict process lookups.
- Hook installers an agent runs, such as lefthook, no longer write one repo's git hooks into every session's repos.
- Kepler no longer replaces a symlinked agent config, such as `~/.claude.json` from a dotfiles repo, with a plain file when it saves MCP changes.
- A Claude session with a scheduled wake or loop is no longer put to sleep, so the wake still fires.
- Stop ends a session's background tasks even when no turn is running.
- A question, permission or plan review stays answerable when an answer is refused, instead of saying it was already answered.
- A Claude plan that arrives with its approval request is shown instead of "No plan provided".
- When Codex refuses a turn, Kepler shows the provider's reason instead of "Internal error" and a Reconnect that fails again.
- Codex skills from plugins no longer go missing from the `$` and `/` menu until a restart.
- A large Copilot session no longer fails to wake after a short stall.
- A session you are looking at no longer flashes as unread when a turn ends.
- A session whose folder was removed while Kepler was closed shows "Folder missing" instead of "Ended" with a Resume that can't work.
- Idle agents are woken for their reports, and an orchestrator is no longer woken each time a child you drive yourself goes idle.
- A finished task whose agent still has a stuck background shell offers Ready to archive.

#### Usage limits and accounts

- Continue as no longer refuses a session whose first prompt was held by a usage limit; it starts over on the new account.
- Account pickers show the account or login name instead of "Signed in".
- "Add another account" opens the add-account dialog for that agent.
- Provider settings no longer stay locked after you cancel a sign-in.

#### Remote and SSH

- Connecting to a Windows host over SSH no longer fails on a too-long install check, and Kepler's SSH key works for Windows administrator accounts.
- A machine's Remote Access address survives restarts and relay drops, so a phone's home-screen app keeps working.
- A remote window that loses its connection says the connection dropped, instead of claiming the server restarted.

#### Everything else

- Typing in the palette's All view finds todos.
- The palette closes when you click outside it.
- Detaching a pull request or issue that Kepler found by branch now sticks, and you can restore it from the task's archive.
- A deleted detached worktree no longer breaks launching tasks on other branches or reviewing pull requests.
- A damaged saved-connection file no longer stops self-hosted integrations from saving or connecting.
- Dashboard search suggestions open only when you type, click or press Down, so F6 moves between regions.
- A preview pane you dismissed stays dismissed when you come back to a view.

### Breaking changes

- The title bar's What needs you menu is replaced by the Search Kepler field, and Dashboard view tabs can no longer sit in the title bar.
- The Dashboard's Search box setting is gone; search always fills the free toolbar space.

***

<a id="v0-22-0"></a>
## Version 0.22.0

<kbd>Tuesday, November 17th, 2026</kbd>

### Highlights

- **Find any task, command or past conversation from one palette.** One place to find a task, a todo, a command, a file, or the conversation where something was decided.
- **Keep agents working through usage limits and outages.** Work you leave running keeps going: a usage limit or a provider outage no longer ends a turn until you come back.
- **Keep work and personal apart with profiles.** Keep work and personal, or one client and another, fully apart without signing out or running a second install.

### Features

#### Command palette and search

One place to find a task, a todo, a command, a file, or the conversation where something was decided.

- The palette opens on an All view of what needs you and searches tasks, todos and commands together, so you rarely pick a tab first.
- The Chats tab, or typing `?`, searches what was said in every chat and terminal-agent session, archived ones included, and opens a hit at that exact message.
- Commands and tasks you use most come first, archived tasks are found by name, link or id, and a command's shortcut can be changed from its row.
- Find in a session counts matches earlier and later in the conversation, and live terminal sessions gain a Transcript view to read and search like a chat.
- `in:name`, `in:prompt`, `in:notes`, `in:files`, `in:links` and `in:chats` say where a Dashboard search looks, so a common word doesn't match every task. Agents can search the same way.
- Dashboard search takes OR groups, AND and comma lists, and `no:`, `has:` and `is:` filters, including per-provider filters in the Todo.

#### Usage limits and accounts

Work you leave running keeps going: a usage limit or a provider outage no longer ends a turn until you come back.

- When a usage limit stops a turn, a bar on the composer, in chat and in terminals, offers to continue on another account, wait for the reset or start a new session, and the work picks up where it was cut off.
- A run left overnight survives an outage: turns ended by an overloaded model or a temporary server error are retried for up to 12 hours, with Retry now and Stop retrying on the banner and a setting to turn it off.
- Settings → Agents → Usage and recovery picks what a limit does on its own: ask you, wait for the reset, or switch accounts. Waiting for the reset is now the default.
- Order each agent's accounts in one list: new sessions start on the top account with usage left, and a usage limit continues on the next one.
- Switch a session's account from the Continue as list on its usage card, and redeem Claude's earned usage-limit resets there.
- Give each account one of twelve colors, to tell at a glance which account a session runs on.

#### Profiles

Keep work and personal, or one client and another, fully apart without signing out or running a second install.

- Each profile runs side by side with its own repositories, tasks, folders, themes, GitKraken sign-in and agent logins.
- Start a profile blank or as a copy of another, and manage profiles from the account menu, Settings → Profiles or the tray.
- Tint a profile's windows to always know which one you are in; the account avatar wears the same color.
- Every agent works in every profile; one that can't keep separate logins uses your own and Settings says so, and a Data folder set in a profile keeps it apart.
- Deleting a profile removes the servers it started on other machines, and leaves your accounts and other profiles alone.
- Quitting the default profile offers to quit them all, and updates close and reopen every profile.

#### What needs you

- One title-bar menu lists the tasks waiting on you, on this machine and your others, and leads with Go to next.
- F8 jumps to the next session waiting on you, across every task, so you can clear questions and approvals one after another.
- With Kepler in the background, the tray menu lists the tasks that need you and what each needs, and a click opens the task.
- The app icon shows their count on the macOS Dock, the Windows taskbar and the Linux launcher; Settings → Notifications turns it off.
- Needs attention stays short: failed turns and red CI leave once you've seen them, while questions and approvals stay until answered.

#### Ask Kepler

- Ask Kepler to take you there: it can show a task, session, note, Dashboard view or setting in your window and press Kepler's shortcuts for you, while you keep typing.
- Ask how your work with agents is going: tokens and cost, how long agents worked and waited on you, how often you hit a usage limit, and how quickly your pull requests merged.
- It can read your custom Actions and edit their prompts, asking before a change.
- Ctrl/⌘ + K now opens Ask Kepler, with Ctrl/⌘ + L kept as an alias.
- On the phone it opens full screen from a button in the Dashboard bar, and its past-chats picker has search.

#### Chat

- Fix a prompt instead of arguing with its result: edit a sent prompt in place to rewind a Claude Code or Codex chat and resend it.
- A follow-up shows whether it joins the running turn or waits for it, before you send it, and the composer glows while a turn runs.
- Mermaid diagrams render as diagrams instead of code, with zoom and full screen.
- A full context window says so and offers Compact, instead of a Reconnect that fails again.

#### Reviewing changes

- Review on a second screen: Open in new window gives a task's Changes its own window, keeping your place and sending comments to the same session.
- Closing a window with unsaved edits asks whether to save or discard them, instead of losing them.
- Commit… sits on the Working changes row, whichever changes you are viewing.
- Find in diffs gains an Only in changes toggle: turn it off to search whole files.
- With the panel hidden for more diff room, the header keeps a view picker and a Comments menu that lists comments by file and jumps to one.
- The panel is redrawn, with the branch line in its own card so what you are diffing reads apart from the files.

#### Agents & terminals

- A terminal session's permission prompt shows the command and its diff as chat does, and a Claude prompt waits for your answer across restarts instead of expiring after a minute.
- An idle task worktree is fast-forwarded when a stopped session resumes, so a session picked up days later doesn't start from an old base.
- A task's agent can offer to show you a task, session, note or setting, as a banner with View and Dismiss that never moves your screen by itself.
- Grok's questions and plans now reach you, in Kepler's question form and plan review.
- Artifacts Claude publishes in a terminal session attach to the task, as they do in chat.
- Agents can read a repository's details and Run commands, and changing a Run command asks you first.
- An agent coordinating other tasks adopts one into its family once, with your approval, instead of asking on every call.

#### Dashboard

- Auto columns in the layout picker fits as many panels as the window holds while keeping terminals readable, and Shift-dragging a panel edge sets the width it aims for.
- Each view restores its preview panels as you left them, so switching views doesn't cost you your place.
- A wide task preview opens its side pane on its own, showing the worktree's changes without a click, and note links open there.
- Automations appear as a tab at the end of the tab row.

#### Automations

- The editor is redesigned as When, Do and Where cards that read top to bottom, with the composer's own pickers for the agent and where runs happen.
- A new trigger fires on review requests made to you directly, so an automation picks up only the reviews that are yours, not your team's.
- Finished runs stop filling your disk: their worktrees are removed, never one with uncommitted changes or a live session, and restored when you continue the task.
- Send feedback on Automations from its page header.

#### Remote and SSH

- Kepler asks for an SSH password, key passphrase or one-time code in the window, on Windows too, so connecting needs no terminal on the side.
- The SSH wizard can use your SSH agent or SSH config, which covers keys kept in 1Password, Secretive or a security key.
- A remote window reconnects by itself after your computer wakes, and connects over slow links that used to give up.
- A restarted remote server comes back on the port it last used, so reconnecting takes fewer sign-ins.

#### Import from other apps

- Onboarding offers to import your workspaces from Conductor, Orca, herdr and Vibe Kanban when it finds any, and you can start working while they come over.
- Every import runs in the background, with a title bar chip showing per-app progress, Stop and Retry.
- The import picker groups workspaces by repo and pre-ticks those active in the last 30 days, so you bring over current work, not old clutter.

### Improvements

#### Performance

- Opening a terminal is about as fast as a native shell.
- After a Pull, Commit, Push or Fetch, the button and file lists update right away.
- Changes lists and find in diffs open faster on large changes.
- Switching Dashboard views shows the new view's panels sooner.
- Typing in a remote window echoes sooner on slow or lossy links when Windows is on either end.
- Remote desktop windows load more at once and reconnect sooner.

#### Agents & terminals

- Agents and terminals always run in the background process that keeps them alive, and "Keep agents running" now decides one thing: whether they outlive Kepler.
- A failed terminal turn explains why, in the agent's own words.
- When an agent's endpoint doesn't serve the model you picked, the chat says so and names the provider.
- A launch that fails because the disk is full or blocked says so, with diagnostics you can copy.
- A large Claude chat stays awake until its idle compaction can run, and that compaction no longer marks the session unread.
- Antigravity terminal sessions report tool activity, cancelled turns and refusals with their reason.
- Antigravity usage shows every limit for the selected model, 5-hour and weekly included.
- A failed Copilot sub-agent says why on its card, without opening it.
- An approval mode changed inside a Codex terminal shows in Kepler.

#### Repositories

- Trust a repo or folder where it arrives, in onboarding, scans and the composer, and Start asks instead of failing on an untrusted repo.
- Settings → Repositories gains Trusted and Untrusted views and folder-wide and bulk trust, so a folder of your own repos is trusted in one step.

#### Everything else

- A setting chooses where tasks and links open.
- Restore and resume an archived task whose folder is gone.
- The worktree switcher groups worktrees into live, merged and gone.
- The delete dialog names who holds a worktree's lock and lets you unlock and delete.
- Onboarding asks where new tasks work: an isolated worktree, a new branch or the current branch.
- Zoom in and out in finer steps.
- Right-click a terminal session's status bar for its tab menu.

### Fixes

#### Security

- On Windows, text a server sends as an SSH sign-in prompt can no longer run as a command through the saved-password helper.
- A device connected through Remote Access can no longer read or replace the key that signs its sessions.
- Electron is updated to 44.11.3 for its security fixes.

#### Agents & terminals

- The model picker lists the models of the account a session runs on, so a model that account has no longer goes missing.
- Claude Code 2.1.326 no longer asks about the task's folders when a terminal launches.
- A signed-out account reads "not signed in" and offers Sign in instead of a Retry that could not work.
- Cursor and Codex chat turns that ended in an error are shown as failed, Antigravity quota refusals are shown instead of a clean finish, and an interrupted OpenCode terminal turn reads as cancelled.
- Continue here and Fork no longer stay disabled when Kepler wrongly thinks an external session is mid-turn.
- A session keeps its model when its MCP servers change mid-session.
- A stopped background task shows as its own row instead of text stuck to the reply.
- Emoji and wide characters in a terminal line up the way agent CLIs draw them.
- Terminal text draws at its font size on all Electron builds.
- Installing or updating agents on Windows no longer stops on prompts, finds the folders the vendors' installers use, and works under a user name with non-English characters.
- Flatpak builds keep agents and terminals running in the background like the other Linux packages, and a stopped agent can no longer be started twice on one conversation.
- Grok CLIs too old for chat say so, and an agent that refuses a session for having no model tells you how to give it one.

#### Remote and SSH

- Connections through a ProxyJump host no longer fail, for remote windows and for git fetch, pull and push.
- A saved SSH password is tried once instead of up to three times.
- Hosts imported from `~/.ssh/config` connect by their alias, so their ProxyJump, 1Password agent and other per-host settings apply.

#### Everything else

- Keyboard focus stays in the composer after you send.
- Kepler links in notes stay clickable.
- Dragging on a board keeps working when the pointer leaves it, and drops where the drop line shows.
- Home and End work in palette and picker search fields, and F2 renames the task while a text field has focus.

### Breaking changes

- In the palette, `#` no longer switches to the Todo; use the Todo tab.
- The palette's Commands tab is now All, and `>` still narrows it to commands.

***

<a id="v0-19-0"></a>
## Version 0.19.0

<kbd>Thursday, November 12th, 2026</kbd>

### Highlights

- **Put your agents on autopilot with Automations.** Automations watch GitHub or Jira for new activity that matches a query, or run on a schedule, and start a task that runs an Action or your own prompt.
- **Bring your workspaces over from another app.** Import workspaces from Conductor, Orca, herdr and Vibe Kanban as tasks, with their chats resumed.
- **Have agent replies read aloud.** Agent replies can be read aloud from a button on each chat reply, or from "Read aloud from here" in the message and terminal menus, with Stop in the title bar.

### Features

#### Automations

- Automations watch GitHub or Jira for new activity that matches a query, or run on a schedule, and start a task that runs an Action or your own prompt.
- Open Automations from the Dashboard to see runs that need you, runs in progress and earlier runs, and open any run's details or task.
- Start from templates such as reviewing pull requests awaiting your review, planning or implementing issues assigned to you, triaging new bugs and addressing feedback on your pull requests.
- Choose whether an automation runs once per item or on each new activity, whether it ignores your own activity, the base branch, and the task group its tasks join.
- Pick whether an automation runs on any of your installs, only this one or another one, and see runs from your other installs.
- Ask Kepler can draft an automation for you to review and create, and More actions duplicates one, warning when the copy would do the same thing as the original.
- Run now checks right away, an automation that keeps running on one item stops itself to prevent a loop, and a run whose agent is signed out is skipped instead of leaving an empty task.

#### Import from other apps

- Import workspaces from Conductor, Orca, herdr and Vibe Kanban as tasks, with their chats resumed.
- Open the import from the Tasks empty state or the File menu; it lists the apps found on this machine and marks workspaces already imported.
- Cursor CLI chats you started in the terminal now appear in Cursor's history and can be resumed.

#### Read aloud

- Agent replies can be read aloud from a button on each chat reply, or from "Read aloud from here" in the message and terminal menus, with Stop in the title bar.
- Only prose is spoken: code, diffs and tables become short summaries, and the sentence being read is highlighted.
- Download the Kokoro voices for far more natural English speech, or use your system's voices.
- Settings → Voice now holds Dictation and Read aloud, each with its own downloads, and voice input is now called Dictation.

#### Task notes

- Edit a note in the code editor with syntax highlighting, find and undo, and a save that would overwrite someone else's change asks first.
- Leave review comments on a note, on a selection, a section or a line, and send them to an agent like code comments.
- See who last edited a note, and what changed between any two of its versions.
- Checklists in a note render as checkboxes you can tick.
- Copy a link to a note or one of its sections, and the link opens the note scrolled to that section.

#### Dashboard

- Type filters as qualifiers in the search box, like `group:"Release work" -progress:done`, with suggestions as you type, and save them with the tab.
- Ask Kepler can create and change Dashboard views for you.
- Group the Todo by milestone.
- A pull request's chips show whether its CI is passing, pending or failing.
- Each group in a task's Resources pane has a "+" that adds that kind of resource.

#### Command palette

- A Commands tab, or typing `>`, lists and runs commands, Settings pages and window actions.
- A Todo tab, or typing `#`, searches the Todo's pull requests and issues by title, number or link.

#### Keyboard shortcuts

- Rebind any shortcut in Settings → Keyboard shortcuts, with search, conflict checks and reset.
- New commands jump to the next task that needs attention, the next unread one, or either.
- Send chat messages with Cmd/Ctrl+Enter instead of Enter, set in Settings → General.

#### Repositories

- Repos found by scanning your repositories folder stay untrusted until you trust them, and Kepler runs no git in them meanwhile; each repo and folder has a Trusted switch in Settings.
- The guided start gains a Repos step that lists the repos and folders found on this machine for you to pick from.
- A removed repo or folder is no longer added back by the next scan.

#### Updating branches

- The batch update can publish branches that have no remote branch yet, and shows what will happen to each branch before you press Update.
- Set each repository's default update method and when to push after an update, and override both for one batch update.

#### Antigravity and Grok

- Antigravity terminals show Kepler's status line, use the workspace tools without asking each time, and take your model, mode and effort picks.
- Antigravity and Grok receive your first message right away, without waiting for you to press Enter.

#### Smaller additions

- Review comment replies show their count on the task, the Dashboard preview and session tabs, and appear in the agent's transcript.
- A setting in Settings → Tasks chooses whether a started task's panel opens beside the focused one or at the end.
- The phone terminal's key row gains Shift, by swiping up or holding on Ctrl.

### Improvements

#### Dashboard

- The Columns and Grid toggle is replaced by one layout picker: one row lays panels side by side, more rows draw a grid.
- A started or revealed task opens beside the panel you're reading, and the task list scrolls to the active panel's task.
- Clicking a row whose panel is already open focuses it instead of closing the others.
- A grid page that isn't full stretches its last panel to fill the empty cells.
- A stopped agent now reads "Agent stopped" instead of "Turn failed" in Needs attention.

#### Interface

- A narrow desktop window keeps the desktop layout instead of switching to the phone one, and folds panes away when they don't fit.
- The default agent setting is now the same agent pill as the composer, with a checkbox to start on your last pick, and Ask Kepler has its own copy of that setting.
- An agent's on/off options, like Fast mode, sit together in one Options menu.

#### Performance

- Kepler runs background git work only for repositories you're using, so a long repo list costs much less.
- The Changes overlay, All files and Go to File open faster.

### Fixes

#### Agents

- A session restarted after its agent process died keeps its model and mode picks.
- A chat that ended without an error code can be continued with a new message.
- A session whose background work ends during its final answer no longer looks finished too early.
- After switching accounts, the usage gauge shows the picked account's usage.
- A finished OpenCode terminal turn is marked unread.

#### Tasks

- Archiving or deleting a task with its worktrees now also ends their terminals, so the folders are removed on Windows.
- A session in a repo not yet added to Kepler no longer attaches to a folder task above it, such as your home folder.

#### Remote

- Remote Access no longer crashes with "Something went wrong" on iOS 26 and Safari 26.
- The phone of the account that owns Remote Access can sign a signed-out computer back in.

#### Connections

- With two accounts on one self-hosted installation, issues, comments, images and git all use the same account.
- Jira Server attachment images and comments load on installations with special characters in their path.

### Breaking changes

- The `Ctrl+\` (`Cmd+\` on macOS) shortcut that switched between Columns and Grid is gone, along with the toggle.

***

<a id="v0-18-0"></a>
## Version 0.18.0

<kbd>Friday, November 6th, 2026</kbd>

### Highlights

- **Jump to any task or file from one palette.** F1 or Cmd/Ctrl+Shift+P, or View > Command Palette…, opens your tasks in Dashboard order, ranked by name as you type.
- **Review and commit from one list on your branch line.** One list on the branch line replaces the five-mode toggle: All changes, Working changes, each commit and the base, where you click, Shift-click or Cmd/Ctrl-click to diff any unbroken run.

### Features

#### Command palette

- F1 or Cmd/Ctrl+Shift+P, or View > Command Palette…, opens your tasks in Dashboard order, ranked by name as you type.
- Switch between Tasks and Files from the tabs under the field, or type `@` to search the files of the current task.
- Paste a task or session link to find its task.
- Alt+Enter opens the highlighted row's actions, with the same actions a task has on the Dashboard.
- A task search ends in New task and Ask Kepler rows that carry what you typed.
- Open Folder… (Cmd/Ctrl+Shift+O) picks a folder, and file search lists the folders holding a task's files.

#### Changes

- One list on the branch line replaces the five-mode toggle: All changes, Working changes, each commit and the base, where you click, Shift-click or Cmd/Ctrl-click to diff any unbroken run.
- Commit… opens a commit mode for staging and the message, and a commit that fails after you've moved on offers to take you back to it.
- The base branch's landing rows show each commit's author and tooltip.

#### Agent set-up

- The set-up dialog offers only the install methods this machine can run, including Pi's native installer and Codex's standalone installer on Windows, and says when one needs Node.js.
- It notes when the vendor's desktop app is installed but Kepler still needs the command-line tool.
- Sign-in is offered right after an install.

#### Connections

- Asana joins as an issue tracker: its tasks reach Todo and the issue explorer, and you can filter by workspace and project.
- Connect several self-hosted installations of a provider, each managed and refreshed on its own in Settings, so one failing server leaves the others working.

#### Composer

- Inline code and fenced blocks are drawn as you type, and commands, mentions and quotes are colored.
- A picked file mention shows as a chip.
- A finished quote becomes one collapsible block, and clicking it scrolls the transcript to where it came from.

#### Task notes

- Browse a note's saved versions, restore one, and bring back deleted notes from a Deleted list.
- Save a note as a Markdown file from its menu.

#### Dashboard

- Right-click a selection of tasks to set Progress, read state and stars, or shut down their agents.
- Filter Todo pull requests by author and reviewer.
- Agent Graph is offered in the New view menu.
- A panel's takeover is now Solo, with drag edges to resize it and a Maximize toggle to fill the space.

#### Codex

- A Codex session shows each sub-agent's own messages, tool calls and permission requests, with nested sub-agents underneath.
- Continue a Codex session as another account.

#### Smaller additions

- Running background tasks appear as chips above the composer.
- Open an external session right from a new session's draft.
- A task on hold can wait on any of its pull requests.
- Suggest automatically in Settings → Actions controls whether linking an item switches the launch button to its suggested Action.
- Add the web UI to a phone's home screen to open it without browser chrome.
- Open a repo on its host from its settings page.
- Delete a worktree from its row's menu in a task.

### Improvements

#### Tasks and sessions

- Only a task's own resources open as tabs; any other file from a link or Go to File opens in the overlay, with Add to task.
- A new session in a task with several live worktrees or folders starts across all of them.
- A task's resources appear in one order everywhere, and are grouped by kind on the phone.
- Tabs lose their kebab menu, and an inactive tab shows its close control on hover.
- The model picker always shows every option, and changing one on a preset reads "(unsaved)".

#### Remote

- When a server is newer than the app and no update is available, you can replace it after a confirmation, and a replacement is refused if the server's data is too new for that build.
- Preview headers start folded on the phone and in multi-row grids.

#### Settings

- The Actions page explains what an Action is and how each built-in one differs.
- The task panel and Settings are drawn as cards, like the Dashboard.

#### Performance

- The app launches faster on later starts.
- The Dashboard, the Changes list and large diffs redraw and load less.
- Ask Kepler shows your message as soon as you press send, instead of after the agent boots.
- Open terminals use less memory.

### Fixes

#### Platforms and networks

- Sign-in, account requests, provider reads and the agents Kepler launches now go through your system or `HTTPS_PROXY` proxy, and a failure through a proxy names it.
- Windows updates no longer fail with "Failed to uninstall old application files".
- On macOS without the Command Line Tools, Kepler no longer opens the install dialog on every launch and now finds a Homebrew git.
- Local connections on macOS wait while you answer the local network permission prompt, instead of failing.
- On WSL, agent lookups skip Windows-drive PATH entries.

#### Agents

- An agent's sign-in refusal is now shown, instead of the session closing silently.
- Copilot's sign-in state and usage are read correctly.
- A Codex session resumes on its own model, and Codex sign-in recovers from a ChatGPT login with no tokens.
- An install that exits cleanly without an agent Kepler can find now fails.
- A launch prompt stays as a draft when sign-in is dismissed.

#### Git

- A first push onto someone else's branch says the branch name is taken.
- Force delete is offered for branches git kept as unmerged, and a branch already gone from the remote counts as deleted.
- A teammate's open pull request no longer attaches to a task whose branch has the same name, and branch lookups no longer query contributors' gitlab.com forks.

#### Remote

- A remote window keeps its page across a reconnect that spans a sleep, and retries a reload that fails during one.
- A restore that updated its server retries until the server answers.

#### Interface

- Every visible Grid panel loads an ended session's transcript, instead of spinning until focused.
- Attachments over the 20-file limit are refused before any upload.
- Tab stays inside confirm dialogs, and focus returns after task dialogs.
- Kepler comes forward after a browser sign-in.

### Breaking changes

- Presets now belong to one agent: presets that spanned agents are removed, and the built-in Default preset is gone.

***

<a id="v0-17-0"></a>
## Version 0.17.0

<kbd>Tuesday, November 3rd, 2026</kbd>

### Highlights

- **Build the Dashboard from your own saved views.** The Dashboard runs on saved views you name, add, duplicate, reorder and delete, each keeping its own layout, grouping, sort, filters, search and previews.
- **Put a task on hold until CI, a review or a merge wakes it.** Put a task on hold until its pull request's CI passes, a review arrives, it merges or closes, another task is done, or a time you pick.
- **See what landed on the base branch before you rebase.** A chip beside the base branch shows how much is new on it, how much overlaps your branch and what may conflict, and opens those changes to review.

### Features

#### Dashboard views

- The Dashboard runs on saved views you name, add, duplicate, reorder and delete, each keeping its own layout, grouping, sort, filters, search and previews.
- Show the views as tabs, as pills, in the title bar or down a side rail, and give each view its own icon from a larger set.
- Todo can show everything open in Kepler's repositories, not just what relates to you, narrowed to the repos you pick.
- Needs attention now lists tasks with a failed turn, failing CI or a new changes-requested review, and names the reason on the row.
- The Inbox gains Important, Not started and Later sections, and each view shows how many tasks it matches.

#### Task holds

- Put a task on hold until its pull request's CI passes, a review arrives, it merges or closes, another task is done, or a time you pick.
- The task wakes by itself when the condition is met, even if it happened while Kepler was closed, and tells you why.

#### Changes

- A chip beside the base branch shows how much is new on it, how much overlaps your branch and what may conflict, and opens those changes to review.
- Open the host's compare page from the same chip.
- Discard a folder, a single file or all working changes from the changes tree and its toolbar, keeping a partly staged file's staged part.
- Edit a file straight from a commit's view, and keep an unsaved edit when switching between File and Changes.
- Pick Stacked or Split diffs from a menu beside Search and Wrap.

#### Idle agents sleep

- Agent sessions you are not using go to sleep after a quiet spell, freeing their processes, and wake on your next message with the conversation intact.
- Set the sleep timer in Settings.
- Tasks set aside for later or archived stop their agents; their sessions resume when you open them.

#### Task resources

- A new screen lists, adds and tidies a task's issues, pull requests, repositories, files and links, with a tab per kind.
- Archive a resource to hide it from the rail and Dashboard, and undo a removal while its Undo shows.

#### Agent presets

- Save an agent, model, mode and effort as a preset and pick it in the composer, with Manage presets right in the Preset picker.

#### Smaller additions

- New worktrees copy the ignored files listed in `.worktreeinclude`, such as `.env`.
- Answer an agent's permission request straight from its task row.
- Run a command or open the worktree in an editor from the collapsed task preview header.
- Paste a task or session link into Dashboard search to find it, archived ones included.
- Alt+Shift+Up/Down steps through the task list, and Cmd+Shift+Backspace deletes the current task.
- Cmd/Ctrl+Shift+K starts a new Ask Kepler chat, Cmd/Ctrl+Shift+L starts a new chat, and panel layout moves to Cmd/Ctrl+\.
- Mark a session as read or unread from its own menu.
- Finished agent replies show their time.
- Archive an Ask Kepler chat from its header, and see each chat's state and your archived chats in the picker.
- Manage task groups from a Groups section in Tasks settings, with four new group colors.
- Agents attach files up to 200 MB, and WSL files attach by path.

### Improvements

#### Tasks

- A task's worktree catches up with its base branch when a session starts, if it has no commits of its own yet.
- New-branch worktrees an agent plans for a task are only created when the task's first session starts.
- Resuming or starting a session in an archived task restores the task.

#### Agent setup

- Set up an agent from the composer when none is installed, or point Kepler at one you already have.
- Onboarding's agents step can rescan, or continue without an agent.

#### Settings

- The Chat, Code, Terminal and new-task settings are redrawn, and the Advanced page is a searchable, foldable grid.
- Settings search stays pinned above the side list and is focused when Settings opens.

#### Remote

- A new opt-in always uses this app's interface in remote windows.
- A remote window retries a failed page load before showing the recovery screen, and keeps its loading cover up through an update or restart.

#### Windows

- Updates download and stage in the background, on ARM64 too, and swap in on restart.
- Ctrl+V in a Windows-host terminal pastes the local clipboard.

#### Performance

- Long chat transcripts open faster, loading earlier messages on request.
- Sessions start sooner, the app launches faster, and the Dashboard redraws only what changed.
- Archiving many tasks at once is quicker.

### Fixes

#### Agents

- A model or mode picked while a session is starting now applies.
- A chat session no longer leaves its view while it stops.
- Agents no longer stop when a command prints very large output.
- Prompts the agent can't accept right away are kept with their attachments instead of lost.
- Kepler's hooks work in every extra Codex login.

#### Windows

- Background processes no longer flash a console window.
- Maximized and fullscreen windows no longer draw a top border.

#### Terminal

- Live terminals no longer go blank white after others close.
- A restored terminal puts its cursor back in the right place.

#### Interface

- Popovers and menus close when you click the top bar.
- Attachments with the same name are told apart.
- Pull request lookups no longer use up a GitHub rate limit or query contributors' forks.
- A notification opens its task with the task list scrolled to it.

***

<a id="v0-16-0"></a>
## Version 0.16.0

<kbd>Thursday, October 29th, 2026</kbd>

### Highlights

- **Sort your tasks into your own groups.** Make task groups with a name and a color, and group the Dashboard list and board by them, alone or nested with Inbox, Progress, Activity or Repository.
- **Comment on any line of a diff and send it to an agent.** Leave a comment on any diff or file view, then queue it for a session or send it right away. Agents reply in a thread and can resolve your comments.
- **Find, change or link to any setting.** A new **Advanced** page lists every setting, `kepler://settings` links open Settings at the setting itself, and Ask Kepler and your agents can change settings for you.

### Features

#### Task groups

- Make your own task groups, each with a name and a color, and group the Dashboard list and board by them, alone or nested with **Inbox**, **Progress**, **Activity** or **Repository**.
- Add tasks to a group from the task menu or by dragging them onto it. Reorder, recolor, archive or delete a group from its header.
- Select several tasks and act on them together from the right-click menu, or drag them together.
- Agents can read and change task groups too.

#### Review comments

- Leave a comment on any line of any diff or file view, then queue it for a session or send it right away.
- Agents reply to your comments in a thread and can resolve them. A comments list shows every comment on a task, by file or by status.
- A comment stays in place as the code changes, or is marked **Outdated** when its lines are gone.

#### Settings

- A new **Advanced** page lists every setting, and typing `@id:` in **Search settings** jumps to one setting.
- `kepler://settings` links open Settings right at the setting's control.
- Ask Kepler and your agents can find and change Kepler settings for you.

#### Ask Kepler

- A docked mode makes room for the panel instead of covering the page.
- Cmd/Ctrl+K also toggles Ask Kepler, unless a terminal has focus.
- Attach files to a new chat's first message.
- The top bar button shows whether a panel chat is working or needs you.
- Ask Kepler keeps its own default agent, separate from the one your tasks use.

#### Tray icon

- The tray icon shows the most urgent agent state: needs you, failed, unread or working.
- Clicking it opens the window that needs attention, and its menu lists your windows and opens a new one.

#### Smaller additions

- Copilot account usage shows in Kepler, and an exhausted quota is clearly marked.
- Approve or deny any approval from its alert, and on macOS from the desktop notification.
- Create a task from the worktrees and branches you selected in Settings.
- Pick a Linear project in **Add resources**.
- Jira issues link from commits and branches.
- Several active tasks can share the same pull request.

### Improvements

#### Dashboard

- Collapse the task list beside open panels. Hover its toggle to peek at it, or press Cmd/Ctrl+Shift+B to float it.
- A row's pull request and issue chips open their link card, which lists every linked item.
- Todo pull requests and issues show the tasks already started from them.
- Folded group sections stay folded after a restart, and groups follow the selected sort.
- Dragging rows and opening a selection feel quicker.

#### Agents

- **Continue as another account** and switching between **Chat** and **Terminal** now ask before stopping a session that looks busy, instead of refusing.
- A session with only background work running shows as idle, not running.
- A live session picked from another app opens read-only, with **Continue here** and **Fork live** on its task tab.
- If the browser can't open for sign-in, Kepler shows a link you can copy.

#### Updating branches

- Choose between rebase and merge when updating a branch. A clean merge applies and pushes by default.
- A failed push offers clear ways to recover, and undo keeps working after Git restores files.

#### Interface

- The task page rail shows the worktree's state, a detached HEAD and errors.
- A Linear issue synced with GitHub shows once, and both copies share the same tasks.
- Large text pastes in the composer become attachments.

### Fixes

#### Agents

- Claude browser sign-in completes even when `ANTHROPIC_API_KEY` is set, and signed-in Claude accounts stay signed in.
- A signed-in agent account is no longer asked to sign in again.
- A usage limit hit by one sub-agent no longer leaves its session stuck as running.
- An npm-installed agent CLI that's missing its native binary shows as not installed.
- Repositories that use Husky.Net run their own commit hooks again in agent worktrees.

#### Windows

- Copilot CLI installed with the MSI installer is found, and VS Code's Copilot launcher is no longer mistaken for it.
- npm-installed agents and agent installers start correctly.

#### Tasks and composer

- A pasted pull request launches in its own repository, and a link that can't be read no longer stops the launch.
- A Linear issue looked up from the Dashboard starts in its GitHub copy's repository.
- The **Commits** tab no longer hangs when a branch has no base, and says **No commits** when the branch is level with it.
- Settings closes in one click from any sub-page.

***

<a id="v0-15-0"></a>
## Version 0.15.0

<kbd>Tuesday, October 27th, 2026</kbd>

### Highlights

- **Ask Kepler from any page.** The Ask Kepler side panel opens over any page with a chat that knows what you have on screen, plus quick terminals. See [Ask Kepler](/kepler/ask-kepler).
- **Work on up to 16 tasks side by side.** Open Dashboard items as panels in a grid of up to 16, with resizable rows and columns, and open every visible row at once.
- **Browse, install or create your own themes.** Try and install themes from the theme gallery, load your own from a folder, or ask an agent to create one. Themes now color terminals, diffs and code blocks too.
- **Approve what your agents do.** Before an agent starts a session, rewrites a branch or changes a task's notes, Kepler shows the whole request as a card and runs it only once you approve it.

### Features

#### Ask Kepler

- The Ask Kepler side panel opens over any page from the Kepler mark in the top bar or with Cmd/Ctrl+L, with a chat that knows what you have on screen.
- The panel keeps quick terminals too, opened with Ctrl+&#96;, and docks on the left or right.
- Past panel chats stay in a history picker, and a chat can continue as a new task.

#### Dashboard

- Open items as panels laid out in a grid of up to 16, with resizable rows and columns, and open every visible row at once.
- A **Manual** sort lets you drag tasks into your own order, and task cards can be dragged between groups on every Tasks grouping.
- Rows say what a task needs from you and show its linked pull request or issue, its sessions and its running terminals.
- A task preview has a side pane for its resources and its worktree's changes, toggled with Cmd/Ctrl+Shift+E and Cmd/Ctrl+Shift+G.
- Board columns fold to a rail and resize together from any column's edge.
- Drive the list and panels from the keyboard: Cmd/Ctrl+W closes the active panel, and Ctrl+Tab lists recently replaced ones.
- Todo pull request and issue rows have a right-click menu, and a finished task's row offers **Archive**.

#### Approvals and agent teamwork

- Before an agent starts a session, rewrites a branch or changes a task's notes, Kepler shows the whole request as a card and runs it only once you approve it: once, for the session or always.
- A session waiting on an approval shows as waiting on its row, its tab and the window title, and you can approve simple requests from the alert.
- Each session has an inbox of reports from the sessions it works with, and an idle agent wakes up to read them.
- Stop or message one sub-agent without stopping the turn, and see what a running sub-agent is doing.
- Copy a task or session as a Kepler link. Links and ids in chat and the terminal open the task or session, and agents accept them too.

#### Themes

- Browse, try and install themes from the theme gallery, and update them when a new version is published.
- Pick an appearance and a dark and a light theme from theme tiles. The appearance follows your system by default.
- Load your own themes from a folder and see edits live, or ask an agent to create one. The agent checks the theme's contrast before saving it.
- Themes now color terminals, diffs and code blocks.

#### Changes and files

- An **All changes** tab shows committed and uncommitted work together, **All files** browses the whole worktree, ignored files included, and **Commits** lists the branch's commits.
- The file overlay has a file tree and a breadcrumb to browse folders.
- Cmd/Ctrl+click a file path in chat or a terminal to open it in Kepler, or Cmd/Ctrl+Shift+click to open it in your editor.
- Find text across every file of a code view, and select and copy across long files.
- Stage and discard with Space and Delete, and move between changes from the keyboard.

#### Agents

- Run Claude Code through Amazon Bedrock, Google Vertex, Microsoft Foundry or an LLM gateway.
- Past sessions from Pi, OpenCode, Copilot, Grok, Auggie and Antigravity CLI are listed and can be previewed.
- Move a session to another account, or continue as another account when one reaches its usage limit.
- Move a session between **Chat** and **Terminal** from its menu.
- Copilot, Cursor and OpenCode get plan review in chat, and their sub-agents' work nests under the call that started it.
- Terminal launches offer each CLI's own options, such as Grok modes, Pi thinking and reasoning effort, and more CLIs get the first prompt at launch.
- Chat shows when the context is compacted and offers Fast mode as a toggle. Codex's and Cursor's own questions show in Kepler.

#### Voice dictation

- A new on-device dictation engine, Qwen3-ASR, is the default for new users. It detects the language you speak and supports all of its languages. See [Voice input](/kepler/voice-input).
- Dictation learns the words you correct and suggests them for your approval.

#### Smaller additions

- Settings manages worktrees and branches together in one list, with search, filters and each branch's tasks, sessions and pull requests.
- A code font size for every code and diff view, and a **Conversation width** setting for the chat.
- Hide organizations, repositories and projects per integration.
- Connect self-hosted code hosts and trackers with a URL and a personal access token.
- Pasted Jira, Linear, Azure DevOps, Bitbucket and self-hosted links turn into chips in the composer.
- Browse Jira project backlogs in **Add resources**.
- Set, change or unset a branch's upstream from its menu.
- Rename a task or a note by double-clicking its name.
- Antigravity IDE, Kiro and Trae are offered as editors.

### Improvements

#### Getting started

- New users get a guided start through agents, theme, repositories and a first task, and existing users see it once.
- Kep, Kepler's mascot, keeps you company on loading, empty and launch screens.

#### Agents and terminals

- Agents keep running through app restarts and updates by default, and so do Run-command terminals.
- **Restart agent** picks up changes to your login shell's environment.
- Usage bars show your pace against the time elapsed, turn amber above 75% and red above 90%, and refresh when a usage window resets.
- Code blocks in chat collapse and keep their controls in view, and the transcript remembers where you scrolled.
- Desktop notifications when an agent needs you are on by default.

#### Phone and tablet

- The phone layout is rebuilt around one bar per screen, bottom sheets, touch-sized controls and a task switcher you can swipe.
- Phone terminals have a key row, long-press to paste and open links, and tap to click in full-screen programs.

#### Updating branches

- Review each AI-resolved file's versions, with the reason for every resolution, before you apply.
- Batch update also covers local branches with no worktree, and pushes updated branches that have an upstream.
- Update again or recalculate a stale result without discarding the last one.

#### Performance

- Kepler's background service idles while no window or session needs it.
- Kepler watches and refreshes only the checkouts you have open, so large workspaces stay responsive.
- The Changes overlay opens at once, and diffs are highlighted for files up to 20,000 lines.
- Long agent terminal histories use less memory.

#### Interface

- The **Add resources** dialog is rebuilt around a list of issues and pull requests, with filter presets.
- Pull requests, issues and worktrees have the same menu wherever they appear.
- Overlays can be resized from either edge, and the Changes and file overlays have a maximize toggle.
- Remote Access has its own button in the title bar and asks before turning off.

### Fixes

#### Agents

- OpenCode sign-in works and shows as signed in, with browser sign-in for OpenCode Go.
- A second Copilot account no longer signs in as another user, and a Codex login lands in the account being signed in.
- A slow-starting agent CLI gets more time to connect, and agents find PowerShell on Windows.
- A linked issue's description reaches the agent when a task launches.

#### Git and worktrees

- Deleted remote branches are pruned on fetch, and an SSH key that needs a PIN can fetch.
- A worktree whose branch and base were both deleted can be recreated, and a folder still in use says so instead of failing.
- A fork's pull request is no longer matched to your own branch of the same name, and a retargeted pull request follows its new base.

#### Providers

- Moved Jira and Linear issues are followed to their new key.
- Azure DevOps work item descriptions render, and branches match their work items by project.
- **Reconnect** fixes the failing connection instead of the primary one.

#### Terminals and remote

- A terminal keeps its size and stays readable through a dropped connection, and one shown off screen no longer resizes it.
- A remote server reconnects once and brings back all its windows after a drop, an update or a relaunch.
- The SSH wizard lists a private key that has no matching .pub file.

#### Interface

- A window reopens maximized on the monitor it was moved to, and Linux windows no longer flash light before the theme loads.
- A clicked notification opens in the window already showing its work.

### Breaking changes

- Kepler's workspace tools for agents have new names. If an agent's settings allow-list `mcp__kepler-workspace__` tools by name, update them to the new names. See [Tasks and resources](/kepler/tasks-and-resources) for the full list.

***

<a id="v0-13-0"></a>
## Version 0.13.0

<kbd>Tuesday, October 13th, 2026</kbd>

### Highlights

- **Resolve update conflicts with AI.** When updating a branch would conflict, choose **Rebase with AI** or **Merge with AI** in the sync panel. You follow each commit's resolutions as they happen, and the AI's review, with a confidence score and reasoning for each file, stays with the branch.
- **Keep shells running through updates and restarts.** Shell tabs survive a Kepler update and come back after a restart. Programs that report their status show it on the terminal tab and in the status bar, and notify you when they need you or finish.
- **Find any setting faster.** Settings is organized around what each setting changes. The side rail links to each page's sections, and search matches what a setting does, not only its name.
- **Start sessions without waiting.** A new session opens at once as a draft tab, and a new task appears on the Dashboard as soon as you press **Start**.
- **Recover when a remote server is unreachable.** A full-screen recovery screen offers **Try again**, **Reconnect** or **Switch to local**, and a server you stop on purpose stays stopped.

### Features

#### Terminals

- Shell tabs keep running through a Kepler update and come back after a restart. Choose **Quit** to end them, as you would in any terminal app.
- A terminal program that reports its status shows it on the tab and in the status bar, and notifies you when it needs you or finishes.
- A terminal session whose program reports its own status shows as working, blocked or done, with no extra setup.
- On a remote machine, a dev server or build running in a terminal keeps the server up for up to 12 hours after every window disconnects.

#### Sessions

- **New session** opens a draft tab at once, in the tab strip and the task rail, in place of the old New session menu. Choose the branch or folder, agent and mode in the draft before you send. Right-click a draft to discard, move or pin it.
- Drag session and terminal tabs on the Dashboard to reorder them.
- A new task appears on the Dashboard as soon as you press **Start**, and shows its progress while Kepler prepares its worktrees.
- When a session fails to start, Kepler says why and offers **Retry** and a link to the agent's settings.
- A session that uses the **Default** model shows which model it runs on, and the chat notes when that model changes between turns.
- The session modes are now called **Chat** (formerly Rich chat) and **Terminal**, and each has a short description:
  - **Chat** runs the agent inside Kepler, with replies, diffs and plans you can read, review and search.
  - **Terminal** runs the agent's own command-line app, with its usual commands, shortcuts and settings.

#### Updating branches

- When an update would conflict, choose **Rebase with AI** or **Merge with AI** in the sync panel, and follow each commit's resolutions as they happen.
- The AI's review, including each file's confidence and reasoning, stays with the branch after a reload.
- **Roll back** returns an applied update to **Ready to apply** without running the AI again. **Roll back and discard** undoes the update completely.
- After a rebase rewrites a branch, Kepler offers **Force push** instead of a pull that would bring back the old commits.
- Update several worktrees at once: select them in **Settings › Repositories › Worktree cleanup** and choose **Update** or **Update + Push**. You can roll back each row afterward.
- **Rebase** and **Merge** on the Dashboard's merge-target chip now start an update.

#### Remote

- When a window can't reach its server, a full-screen recovery screen offers **Try again**, **Reconnect** or **Switch to local**.
- A server you stop on purpose, from any device, stays stopped until someone starts it again.
- Other windows follow a server update instead of disconnecting, and a failed update keeps the window's saved server.

#### Settings

- Settings is organized around what each setting changes, across new **Tasks**, **Notifications**, **Keyboard shortcuts** and **Updates** pages. The side rail links to each page's sections, and **Search settings** matches what a setting does.
- Many settings moved. For example, the default agent is now in **Settings › Tasks › New tasks**, and **Repos & Folders** is now **Repositories**.
- Repositories, custom agents, Actions, MCP servers and remote machines each have their own editing page. Pressing Escape asks before discarding your edits.
- Choose which events notify you, such as **Replies**, **Questions**, **Permission requests** and **Errors**, and whether each one notifies you on the **Desktop** or **In Kepler**.
- Copy an MCP server from one agent to another with **Also add to…** on the server's page.
- Open the release notes from **Help** and **Updates**.

#### For your agents

- Agents can name and rename the sessions they start, and see what another session is waiting on.
- The chat shows which session started a session and which session wrote a prompt.

#### Smaller additions

- Issue labels show in detail previews.
- Azure DevOps images load in issue and pull request previews.
- Linear reads the workspace from each connection.

### Improvements

#### Performance

- Terminal and external sessions use far less memory, and long transcripts load without stalling the app.
- Idle sessions no longer use CPU in the background.
- Dashboard preview terminals load only when they're on screen.
- Archived tasks no longer refresh their links on every update.

#### Interface

- Pickers and toggles in forms line up with the inputs around them.
- Failed tool calls that the agent already moved past fold into the collapsed group.
- The pull request picker explains why its list is empty.
- Reveal actions name your operating system's file manager.

### Fixes

#### Agents and terminals

- Kepler no longer throws away your typing after a connection drops. The terminal resumes on its own instead of waiting for **Continue**.
- A Claude Code session stays in the working state while the model answers after a background task wakes it.
- A Chat session that you opened but never prompted accepts its first message after going idle.
- Questions and background tasks survive Kepler reconnecting to a running agent, and a full-screen agent redraws correctly afterward.
- A very large agent message no longer freezes its session.
- A terminal no longer receives stray input after a restart.

#### Remote

- Kepler retries the reconnection after an update or restart stops the server, and remembers a remote machine's operating system after the server stops.
- **Show logs** on the crash screen works in remote windows.

#### Providers

- Kepler keeps Linear connections to different workspaces apart. Switching workspaces clears the previous workspace's teams and issues.
- Kepler recognizes GitLab and Azure DevOps work item links attached to a task.
- Pull requests from a working provider keep loading while another provider fails.

#### Interface

- **Open folder** works from the quick launcher.
- You can select text in issue and pull request bodies and in task notes.
- The mouse wheel scrolls the branch picker in **Add resources**, and a hover card no longer covers a menu opened from the same element.
- If the agent kept answering while you were away, the chat returns to the prompt you sent.
- Linux deb and rpm installs update again after an update restart.

***

<a id="v0-12-0"></a>
## Version 0.12.0

<kbd>Wednesday, October 7th, 2026</kbd>

### Highlights

- **More issue tracking and pull request integrations.** Jira Server and Data Center join the Bitbucket and Azure DevOps servers added in 0.11.0. Bitbucket and Azure DevOps pull requests waiting on your review now show up, and Jira descriptions render with their images and wiki markup.
- **Save your Dashboard views.** Save a combination of segment, search, grouping, filters and layout under a name, and switch back to it from the Saved views chip next to the search box.
- **Manually update task progress.** Drag a task between Exploration, In Development, In Review and Done, or put it On hold. Kepler moves a task to Done only once its branches have landed, including rebase- and squash-merged ones, and your agents can set the stage too.
- **Review, edit, commit and resolve conflicts in Kepler.** Leave review comments on diff lines, then drop them all into your agent's prompt in one step. Amend the last commit, resolve merge conflicts from the file tree, and change a branch's merge target or compare against a different one.
- **Control your agents' MCP servers.** Kepler lists the MCP servers each agent loads. Add or remove servers, sign in or out, and turn a server or a single tool on or off for one repository from the composer's agent menu. Set the defaults for every repository in Settings › Agents › MCP servers.
- **Pick up where you left off after a usage limit.** Sessions resume and send queued prompts on their own when a usage limit resets. The usage meter shows each session's 5-hour and 7-day limits and when they lift.
- **Open any file from a task.** A new file viewer opens code at a line, renders Markdown, images and SVG, and updates when the file changes on disk. Open a file path an agent writes straight from the chat, and upload files from your computer to a task.

### Features

#### Task progress

- Set a task's stage yourself: drag its card between Progress columns, move it from the keyboard, or pick a stage from the progress control and task menus.
- Put a task On hold, with its own Inbox group. The hold lifts when the task reaches Done, and archived tasks show in the Progress view.
- A task's pull requests and issues refresh on their own when an agent ends a turn, a branch is pushed or a pull request is published.
- Kepler suggests archiving a finished task, and the archive dialog shows what happens to each worktree, keeping risky ones unless you confirm.

#### Files

- Open any file in a new file viewer from File › Open File… and Go to File…, or as a tab on the task page: code at a line, Markdown with Preview and Source, images and SVG.
- An open file updates in place when it changes on disk, and can show what changed since you opened it.
- Open a file path an agent writes straight from the conversation.
- Upload files from this computer in Add resources. Uploads belong to the task, show in Files with a Delete action, and can be saved to disk.
- The folder picker was rebuilt around a path bar that checks what you type.

#### Changes and commits

- Comment on diff lines and files, and send the comments to the composer.
- Amend the last commit from the commit box, which now looks like the prompt composer, waits for staging and shows hook output.
- Resolve merge conflicts and delete files from the file tree. Deleted and discarded files go to the Trash first.
- Change a branch's merge target from its chip or the task menu, or compare against a temporary target in the Changes overlay and worktree panel.
- Kepler notices a branch that landed in its target without a pull request, and picks up merge targets changed in GitLens.
- Large untracked folders show as one entry with a file count.

#### Chat

- Copy a prompt or a reply, start a new session from any message, and save images from thumbnails and the lightbox.
- Each message shows when it was sent, with dividers for long gaps.
- Agent thinking shows as a collapsed block, and permission prompts say why the agent is asking.
- Preview a published Claude artifact beside the chat, and choose whether artifact comments start new turns.
- See Claude Code background tasks in idle sessions and stop one from its card.

#### Usage limits

- Sessions resume and send queued prompts on their own when a usage limit resets.
- The usage meter shows a session's own 5-hour and 7-day limits, when a limit lifts and how old the reading is, with a Refresh button.
- See a session's prompt-cache expiry and hit rate, and how long it has been since the model last replied.
- The terminal status bar was reworked around the session and its usage.

#### Remote

- Forward an SSH remote's ports to this computer from a link click or the Ports list. The remote chip shows forwarded ports, and localhost links in a task open through forwarding.
- Reopen the last closed remote window on its host, and peek at your connections by hovering the remote chip.
- An experimental setting loads remote windows' interface from this computer.

#### Dashboard

- Save a set of filters and view settings as a named view.
- A full-width Worktrees view shows each worktree's tasks, agents, pull request and base, and bulk cleanup can clear stale locks.
- The task preview's worktree row is a two-row pill you can step through, and the title shows an unread dot and the task prompt on hover.
- Press Start on an empty box to start a task with its prompt.

#### MCP servers

- Manage MCP servers inside Kepler, from the composer's agent menu or Settings › Agents › MCP servers, including sign-in and sign-out.
- Kepler warns when Claude sessions stop reporting to it, with a Repair action.

#### For your agents

- Agents can set their task's stage, put it on hold, and refresh its pull requests and issues.
- Agents know their related tasks and who started them, can message the sessions they started without asking, and attach the dev servers they start to the task.

#### Smaller additions

- Jira Server and Data Center are supported, Jira images and wiki markup render in descriptions, and you can pick a Linear team when adding issues.
- Swipe with a trackpad or Magic Mouse to go back and forward.
- Right-click a dropdown to open its menu, and walk the branch picker with the arrow keys.
- Save logs as a zip from Settings › Help › Logs, or show them from the Help menu.

### Improvements

#### Performance

- Dashboard navigation is instant with side panels open, and only the parts an update changes re-render.
- Large diffs open fast.
- Pull requests and issues load for what is on screen instead of whole-account lists.
- Busy terminals no longer flood windows that can't keep up, and the app no longer freezes on process, PATH, SSH or Keychain lookups.
- New worktrees check out faster on Windows.

#### Interface

- Tooltips say what a click does, show shortcuts under the title, and open below their trigger.
- Split buttons share one keyboard model with a visible focus outline, and Tab moves from the prompt to Send.
- The agent menu is grouped by agent, and an empty one explains why and offers the fix.
- Headers, toolbars and the composer footer fit the window as it resizes.
- Unsent composer drafts survive a reload.
- Each pull request and issue state has its own icon and color, and open buttons name the provider.

### Fixes

#### Agents and terminals

- A session no longer loses its conversation or retries forever when its background process dies, and shows a reconnecting overlay while Kepler reattaches.
- An effort or mode changed inside a terminal CLI survives relaunches, and a terminal follows Claude when it continues under a new conversation.
- Terminal pastes and sends no longer wait forever, and the input pause explains itself and waits for Continue.
- Wrapped URLs and file paths stay clickable on every row, and Codex can copy to your clipboard from a remote window.
- Codex API-key and remote ChatGPT sign-in work, a signed-in Cursor CLI shows as signed in, and Codex capacity errors are explained.
- A terminal or external session blocked on a prompt notifies you, for every agent.
- Model lists refresh after an agent is upgraded or signed in.

#### Git and worktrees

- Rebase- and squash-merged branches show as merged, cleanup no longer warns their commits will be lost, and unpushed commits are counted before a worktree is deleted.
- Kepler's fetches no longer break a git pull you run at the same time, and creating a worktree no longer times out.
- Edits to a symlinked file save to its target, and Escape never discards an unsaved inline edit.
- A task reaches Done only once its own branches have landed, including a diverged branch whose pull request merged.

#### Providers

- Linear no longer lists Done and Canceled issues, and canceled issues are no longer shown as completed.
- Azure DevOps and Bitbucket Data Center pull requests you review and Bitbucket Cloud review requests now show up.
- Images in issue and pull request previews load, and merged pull requests keep their details.
- An unreachable provider server shows as unreachable instead of signed out, and GitHub organizations that block Kepler are named.

#### Remote

- A remote window keeps its page when its connection is rebuilt, and the first remote window opens in place.
- A re-verified host key is saved with the host in one step, and a new address on a saved host gets its key checked.

#### Interface

- Escape closes only the top layer, overlays over a dialog scroll, and toasts stay clickable while a dialog is open.
- A sideways scroll or mouse wheel no longer goes Back.
- "3m ago" labels keep updating.
- Dictated text is kept after a segment finishes transcribing.
- Kepler trusts certificates installed in your system's certificate store.

***

<a id="v0-11-0"></a>
## Version 0.11.0

<kbd>Tuesday, September 29th, 2026</kbd>

### Features

#### Agents that keep running

- Agents and terminal sessions now run under a supervisor that keeps them alive through a Kepler restart or update, and recovers them when Kepler comes back. A new switch in Settings turns it on or off.
- Kepler warns before an update only for the agents it would actually interrupt, and Quit & End Sessions ends them on the way out.
- A detached agent that has produced no output for an hour is ended on its own.
- A terminal session resumes after a reboot, keeps its keyboard and paste modes across a restart, and keeps running through a context compaction.

#### The task page and Dashboard previews

- Tabs on the task page are now free-form: drag them into groups and splits, with terminals listed after Changes in the rail.
- Every open Dashboard preview gets its own column, up to 16, with a placeholder until its item loads. Panel widths are remembered across reloads and segment switches.
- Maximize one preview over the others, restore it with a click outside, and reorder panels by dragging their headers or from the panel menu.
- Resize every panel at once with a Shift-drag, and scroll the strip with Shift+wheel or a sideways swipe, even over a terminal.
- Preview headers were rebuilt, and can collapse for a pull request or an issue. The task page header matches.
- The task's prompt is a context item of its own, shown in the rail, the card and the preview, and a new session can start without the task's context.
- Start a session on another branch from the New session menu, start a new session from an existing one, and name a session yourself.
- Tasks moving to Running stay there for 10 seconds after work stops, so the list stops flickering.

#### Todo and filters

- Filter Todo items by iteration and sprint, and sort the Todo and Tasks lists.
- Exclude a filter value instead of only including it, and see search and filter pills inside the search box.
- Issues show their own provider state, and issues included by mention say so.
- Bitbucket and Azure self-managed servers are supported.

#### Deep links

- `kepler://` links open a pre-filled task composer, open a task or a session, start a session, check out a linked pull request's branch, and can carry a prompt that starts immediately.
- A link that only half-resolves offers a clone, a resume or one clear warning.

#### Remote and hosts

- Remote management moved into Settings. Each saved host gets a color and can be muted, hosts can be added or edited by hand with WSL on par with SSH, and a startup reconnect failure explains why.
- A host already open in another window is recognized and reached through that window.
- New Window opens on the same connection as the window it came from.
- The connection popover was redesigned, and a connected server can be restarted or updated from the host chip, which says what the update will stop.

#### Terminals and links

- File paths in a terminal are links: relative paths, line suffixes and paths wrapped across lines. Open them in an editor at their line, in the default app, in the Changes viewer, or preview a markdown file rendered.
- A terminal session shows its model, effort and mode read-only in chat.
- Terminals answer a TUI's background-color query and re-theme a running TUI when you change themes.

#### Chat

- Claude artifacts show as cards and stay attached to the task as links, and `/design` and `/slides` work in chat sessions.
- Open a subagent in its own read-only transcript pane.
- Attach files by path, sending only what the session's host can't already read, and open or reveal an uploaded file from its card.
- A transcript remembers where you stopped reading, and a new autoscroll setting never fights you.

#### Updates and windows

- A ready update is one chip in the top bar with a popover on every screen, and downloads show progress, size, speed and time left.
- Kepler reopens the last closed window where it was, and each window remembers its own layout.
- Back and Forward buttons are in the top bar.

#### Keyboard

- Navigate the Dashboard and task page from the keyboard, switch panels with Ctrl+Tab, rename a task with F2, and move tabs with Ctrl+Shift+PageUp/PageDown.
- Cmd/Ctrl+N opens a new task, Cmd/Ctrl+Shift+N a new window, Cmd/Ctrl+, toggles Settings, and Cmd/Ctrl+Shift+M and Cmd/Ctrl+Shift+J maximize a panel or a terminal.
- Shortcuts now show in menu items and button tooltips.

#### For your agents

- Agents can find the workspace's tasks and sessions, send follow-ups to existing ones, choose the harness of a session they start, archive and restore a task, and add files to a task they create.
- Agents can update a branch from its base with a reviewable rebase or merge, and pass guidance to the conflict resolver.

#### Agents and harnesses

- Antigravity is supported through its ACP server, and OpenCode v1 and v2 work side by side.
- Each agent account can have its own color tinting the agent icon, and accounts appear on the agent card.

#### Smaller additions

- Edit, reorder and add commands in the repository dialog, with a Variables menu that also appears on default folder fields.
- Open on {provider} at the end of every worktree Open in menu, Open in default app in every file menu, and Delete worktree in the worktree pill menu.
- A Wrap lines toggle on every code view.
- Running commands appear on the run button and its menus.
- The English and Spanish interface now covers the remaining hardcoded copy.

### Improvements

#### Performance

- Typing in the composer and streaming updates no longer slow the session view, and transcripts load without unread tool output.
- The Dashboard re-renders only the rows and panels a change touches, loads the Todo feed only on its segment, and opens previews one per frame.
- Terminals stay responsive on busy sessions: closed views resume by delta, output is batched, and windows only receive output for terminals they show.
- Worktree state is no longer re-read when nothing changed, and the Windows agent start is about 2.5 times faster.

#### Look and feel

- Dialogs were redesigned and every confirm reworded, with Enter running a dialog's primary action.
- Popovers, menus, tooltips and dialogs share a 6px radius, and tooltips open after a slightly longer delay.
- Back arrows are now a left chevron, and ghost buttons sit flush against their container's edge.
- What's New is redesigned around a release hero and a grouped version rail.
- The changes panel and overlay chrome were redesigned, with the worktree strip's controls ghosted until hovered.

#### Agents and MCP

- Kepler says why a first prompt is waiting for you, and warns in Settings when an installed agent's version can't be read.
- Terminal agents disclose how their first prompt is delivered and which workspace tools they get.

### Fixes

#### Agents and terminals

- A terminal session ended cleanly by its CLI is no longer reported as a crash, one blocked on a prompt needs attention, and one stopped during startup can resume.
- Terminal sessions keep their conversations when a task is archived or its worktree goes, and sessions stop cleanly when their worktree is removed outside Kepler.
- Hook-tracked sessions keep running while background subagents work, and held permission prompts go back to the CLI instead of being approved.
- A slash command sent as a session's first prompt runs as a real command.
- Agent CLIs resume after Ctrl+Z, a Codex first prompt is sent on its command line, and a prompt that quotes an install path no longer refuses to launch.
- Claude folder trust is read where the CLI records it, and a worktree inherits it.
- Queued prompts survive restarts and show their attachments.
- Codex Sign out actually signs you out, and Kepler follows a CLI sign-in performed outside it.
- Custom agent server environment values are encrypted at rest.
- Terminal typing stays out of crash reports, and typed input, resizes and closes are delivered reliably.

#### Chat

- Agent messages keep their paragraph breaks, and the scroll-to-bottom control shows while a turn streams.
- A resumed subagent's permission prompt is shown, and session-limit errors are clearer.
- Unread sessions are blue again.

#### Dashboard and tasks

- Closing a deleted task's preview panel no longer shows Task not found, and Back returns to the panels a task launch replaced.
- Preview panels keep their widths through closes, swaps and segment switches, and a divider stays under the pointer while you drag it.
- A background preview panel no longer takes focus on its own, and the strip no longer jumps to a session that asks for input.
- Linked issues and pull requests refresh by identity, resolve in the repository their link names, and Azure DevOps work items resolve correctly.
- Repo-less tasks start sessions in place, and a gone worktree or folder is recreated before a new session starts there.
- Closed worktree columns and the terminal drawer stay as you left them.

#### Remote

- A remote window keeps its route through a server restart or a failed reconnect, and SSH windows to one host share a connection.
- Paste-code sign-in works in remote windows, and a remote daemon stays signed in when another machine sharing it quits.
- WSL messages are no longer garbled, and Docker Desktop's own distributions are left out of discovery.
- The outdated-server error is shown in the app's language and says which side to update.

#### Updates and windows

- The update card stays put once an install starts, background update-check failures no longer toast, and Windows no longer silently accepts a downgrade.
- The About dialog opens in the window whose menu asked for it, and restored windows no longer take focus at start-up.
- The screen can turn off on Linux, and Kepler says when a machine can't be kept awake.
- The Windows agent start no longer flashes a console window.

#### Interface

- Enter in a modal's text field no longer closes the modal.
- Pressed splitters no longer take focus or stay lit after a drag.
- Links in a dropdown no longer crash the menu, and an open popover no longer disables the top bar.
- Code scrolls sideways with a trackpad under one horizontal scrollbar.
- Tab strips and the task rail line up evenly.

#### Accounts and providers

- One refusing Azure DevOps organization no longer expires the whole connection.
- "All visible" includes repositories outside your account's organizations, and GitHub issue lists stop at 50 rows per page.

***

<a id="v0-10-0"></a>
## Version 0.10.0

<kbd>Monday, September 21st, 2026</kbd>

### Features

#### Terminal sessions

- Run any agent in a real terminal inside Kepler: Codex, Cursor, Copilot, OpenCode, Auggie, Grok and your own custom agent server, alongside rich chat.
- Choose Terminal or Rich chat per session, set a default per agent, and switch to the other mode from the New session menu.
- A status bar under each terminal session shows the running model, effort and mode, plus a toggle for rich input. It stays current when you change them inside the CLI.
- Answer a terminal agent's permission requests and questions from Kepler, instead of switching to its own interface.
- Terminal agents get Kepler's workspace tools and task context, the same as rich chat, and their transcript survives a restart.
- Paste images into Claude Code and Codex terminals.
- Kepler confirms before closing a busy terminal.
- Pi and Google Antigravity are supported as terminal-only harnesses.

#### Sessions you started outside Kepler

- Kepler now finds agent sessions you started in your own terminal, and past sessions left on disk. Preview the transcript, then continue it, fork it, or adopt it into a task. Kepler binds a conversation to a task without taking it over. On by default.
- External sessions appear on the Dashboard, in the New task picker, the session view and the task rail, with a shared context card.
- Create a task in any plain folder, not just a repository.

#### Reviewing changes

- New Changes overlay for reading a worktree's diffs, over three scopes: the working tree, the whole branch against its base, or a run of commits you pick.
- View file changes in a tree or flat list.
- Toggle between stacked or split diffs.
- Unmodified files can now also be reviewed.

#### Dashboard

- New Inbox grouping sorts tasks into unread, running, needs attention, recent, earlier, done and archived. A session stays marked unseen until you look at it.
- Rebuilt worktree chip: the branch cell shows what the branch adds against its base (commits, files and line delta), and the upstream cell offers only the verb the counts call for, with force-push behind a confirmation. Terminal, Open in and Run sit alongside as split controls.
- The Terminal cell counts the shells running in a checkout and brings the most recent one forward, and the "+" lets you choose between a task's checkouts by branch.
- Tasks spanning several repositories now appear under each of them.
- The header folds its controls one at a time as room runs out.
- A selected row glides to its new position when the list reorders.
- Archived tasks are badged in their preview and detail headers.

#### Tasks and worktrees

- Open a task's worktree, sessions and terminals as tabs or as splits, with a column's tabs mirroring the rail.
- Terminals move into a drawer beneath the columns, sized by a sash. One glyph per tab carries both what the tab is and how it exited, and a finished command run offers Stop or Run again from a result bar.
- Tabs in a task now mean what they show: a session tab archives it, a terminal tab closes it through the busy confirmation, a resource tab just hides it.
- Reorder tabs and dashboard panels from their menus or the keyboard.
- The task context panel can be put away.
- Issues correlated to a task's branch attach on their own, and Related refreshes for real.
- A worktree that's gone stays bound to its task, and Kepler offers to recreate it.
- Kepler remembers which repositories you pick for a tracker project, and preselects them in Jira, Linear and Azure issue flows.

#### Starting a task

- Pick repositories and folders from one ranked list that learns which ones you use most, shared between the repo and folder chips.
- Automatic task branches are named from your task's context and namespaced under kepler/, with the prefix configurable per app and per repository, and your repository's own branch-naming policy applied.
- The New task dialog remembers an unsent draft when you close it.

#### Steering and stopping agents

- Send a follow-up while a turn is running and it steers the agent, instead of waiting for the turn to end.
- Escape stops a running turn, Interrupt & send is a chord from the message composer, and a cancel that's taking too long can escalate to Force stop.
- Stop and Restart are now explicit verbs on a session, with restart progress shown.
- Kepler counts busy terminals when you quit.
- Dormant sessions start on the first prompt, and an archived session can be previewed read-only.

#### Windows, menus and navigation

- Windows and Linux hide the native title bar and gain Kepler's own app menu behind the top-bar menu button, including Settings, Check for Updates, and a Window menu listing every open window.
- New window switcher in the top bar and the tray, showing what each other window's agents are doing. The window title leads with the remote and how many sessions are waiting.
- Back and forward now follow one rule: Back leaves the place or mode you're in, and never retraces a search, a filter or a view-mode change.

#### Appearance

- New middle-dark theme, now the default. The previous dark theme is named Midnight.
- New About dialog, opened from either menu.

#### Repositories, accounts and remote

- One repo dialog for both adding and editing: paste a path or a clone URL and Kepler inspects it into a card.
- Organization switcher in Settings › Account now lets you pick between organizations you belong to.
- Purchase or subscription changes outside Kepler are now picked up without a restart.
- Detected WSL distributions are offered from the Environments page, and voice input works in remote windows.

#### For your agents

- Agents can create tasks and sessions, and detach a task's worktrees.
- Agents can read another session's transcript by a copyable identifier, at the level of detail they ask for.

#### Smaller additions

- Start typing anywhere in a session to focus the message composer.
- Manage commands… in the run menu, deep-linking to that repository's settings.
- Cmd/Ctrl+J opens the task's terminals, Option/Alt-click opens a resource row in the browser, and text context menus offer spellcheck actions.
- Picking an editor or a command no longer silently pins it as your default. Each row carries its own set/unset toggle, reachable from the keyboard.
- Line-wrap toggle on code blocks.

### Improvements

#### Performance

- Issues and pull requests load faster: the provider only broadens its search when you ask, and issues correlate to tasks by lookup instead of a scan.
- The Dashboard reads cheap worktree signals and remembers each branch's base count, so a board of many tasks stays responsive.
- Images in a conversation load their viewer only where one can actually open, so long transcripts stay light.

#### Agents

- Kepler now uses your system Codex CLI rather than a bundled copy.
- Token usage now shows when it was last updated.

#### Writing a prompt

- Prompt controls were tightened throughout, in the New task dialog and in a session alike. The agent pill sits beside Send everywhere, the context gauge is drawn as a usage ring, the agent picker is a list of labelled rows, the agent settings menus are searchable, every control has a real tooltip, and Send shows a sending state from the moment you click.

#### Layout and windows

- The Add and Edit repository dialogs were flattened to match each other, and the path is promoted.
- Every splitter now uses one sash, and a double-click splits it evenly.
- Top bar controls are shed based on the room actually available, rather than fixed width breakpoints.
- The main window now has a 480 by 360 minimum size.

#### Clarity and polish

- Kepler's spinner is used for page and pane loading, and the mark animates on the boot curtain.
- If the app hits an unrecoverable error, you now get a Kepler screen instead of a raw crash page.
- Provider, kind and reference are fused into one source chip on todo rows.
- A task's link subtitle leads with the pull request or issue identifier, and links can be refreshed from the group header.
- The archive and delete dialogs remember your cascade choices.

### Fixes

#### Terminal sessions

- Terminal sessions keep their identity across a restart, survive idle shutdown while busy and come back on reopen, launch in the mode shown when you started them, run under the Claude account you selected, and report the CLI's own error when a launch fails.
- An interrupt is recognized whether it arrives as Escape or Ctrl+C. A turn counts as canceled once both its hooks and its output go quiet, so a stopped session no longer lingers as though it were still working.
- A Claude terminal session honors its Default model and Manual mode picks.
- A terminal session keeps its row when its worktree is cleaned up.
- Terminal input state is reconstructed after a long-running session scrolls past its startup, so Shift+Enter and pasted newlines keep working.
- Clipboard and link handling improved on Windows and over remote connections, and split-pane resizes no longer arrive as a burst.
- A terminal's close confirmation now names the job you actually launched.

#### Sessions and transcripts

- A session blocked on a permission request or a question now reports as waiting.
- Unknown hook events are read as presence rather than activity, and a replay of the registry no longer marks a live session unread or binds a terminal that was never bound.
- The status dot says what the process is doing and the title says whether it is unread, so a running session no longer reads as two kinds of busy at once.
- Opening a task lands on its own session before an external one.
- Transcript reads that fail or truncate say so, instead of showing an empty conversation.
- Transcripts show a loading state instead of "Start a conversation" while they load, preserve replayed message boundaries, and no longer loop on scroll position.
- Session tabs have context menus, hover cards show full titles, and the session picker offers the alternate run mode.
- An agent that dies unexpectedly is classified the same way on every platform, and the exit hint is kept out of the toast.
- Approving a plan records the mode it selected, and later plans still prompt.

#### Prompts and chat

- The New task dialog confirms before discarding a task you have started writing.
- The message composer stays live after an empty-draft Interrupt & send, holds its shape while a switched agent's options load, and ignores keys an input method is still composing.
- The command menu opens at the caret, not only at the start of the prompt.
- A permission prompt no longer repeats the command already shown on its tool call.
- Slash commands resolve for a session that is disconnected.
- A remembered repository you haven't touched is dropped when an issue or pull request brings its own.

#### Sign-in, plans and accounts

- An expired login is revalidated when terminal auth finishes, a scope-limited credential gets an actionable message, a self-healing token expiry recovers, and an auth error shows a retry screen instead of an endless boot spinner.
- A launch parked waiting for sign-in resumes when that sign-in lands.
- Paid plans are no longer capped where they shouldn't be: agent accounts are unlimited on Pro and above, and the per-plan cap on remote environments is gone.

#### Remote and SSH

- Remote connections reconcile desktop and daemon authentication, recover window history across a reconnect, stay bound to their daemon through a reload, no longer loop restarting on a downgrade, and show a server update as a reconnect rather than a lost session.
- Kepler reuses your own SSH host configuration before offering to edit it, and opens VS Code on SSH environments through that alias.
- Opening a link that carries an access token keeps you on the page it named.

#### Git, worktrees and repositories

- New worktrees fork off the remote tip when the base is a remote branch, record only the push remote, and avoid temporary branch reference collisions.
- Kepler authenticates its own reads against a remote, not just the clone, so a private repository resolves.
- Removing a worktree asks for confirmation before ending the sessions running in it, and a task-owned worktree can be deleted.
- Worktree change counts are measured against the branch's recorded fork point.
- Repository display names are consistent across every surface, each repository gets the shortest label that stays unambiguous, and chips no longer slice it.

#### Issues and pull requests

- Issue and pull request lists carry forward what they already had when part of a fetch fails, tell a provider failure apart from an empty result, stop re-walking a sweep that keeps failing, and no longer duplicate a pull request already in the list when you paste its URL.

#### Dashboard

- A task's status follows its real state: Development reads from the commits ahead of its recorded base, Review needs an open pull request, a dirty tree withholds Done, and a task can be finished from its stored pull-request links.
- Real profile pictures instead of letter initials, preview actions stay visible at narrow widths, groups sort on recency consistently, provider filters combine as a union rather than an intersection, the search box stays in the row until it's genuinely cramped, and external sessions stay listed under filters that can't answer for them.
- Task previews stay open when you reopen the full view.

#### Interface

- Popovers, menus and tooltips stay clear of the top bar, hand-rolled overlays remain usable over an open menu, and passive poppers no longer swallow Escape.
- Sashes have one drag that ends when the operating system takes the pointer, and no longer double the line at a pane boundary.
- A pane keeps the size you dragged it to, and a sized pane comes back at its remembered height.
- Numbered lists stay continuous in rendered markdown.
- The page header keeps its inset at every pointer width.
- The image viewer's close button stays clear of the title bar's drag region.
- The title bar shows the full branch name, with its tooltip on hover.
- Zoom is no longer reapplied on macOS display changes that only moved the work area, or on a native resize elsewhere.

#### Agents and platforms

- The GitKraken tools are installed into command-line agents only. The workspace tools are auto-approved across agents, including Auggie, which used to lose them.
- Trusted Auggie MCP settings are preserved.
- Codex installed through npm, and Cursor's PowerShell entry point, are both found and launched on Windows.

***

<a id="v0-9-3"></a>
## Version 0.9.3

<kbd>Thursday, September 3rd, 2026</kbd>

### Improvements

- Faster loading of correlated issues and pull requests for worktrees, using a single batched request instead of many sequential ones.
- Clicking Stop on a running agent turn now shows a "Stopping…" indicator while it winds down.

### Fixes

- Clicking Stop on a running agent turn no longer shows the composer as idle before the agent has actually stopped.
- Fixed a bug where a stored remote setup-token credential could block the usage chip from updating.
- Fixed repos getting duplicated when batch-selecting multiple issues from the same repo in the Add Resources dialog.

***

<a id="v0-9-2"></a>
## Version 0.9.2

<kbd>Tuesday, September 1st, 2026</kbd>

### Features

- Read a worktree's changes without leaving the Dashboard: "View changes" in the worktree popover opens the full changes view in the side panel.
- Jump around a long conversation from a new bar at the top of the chat. It names the prompt you're currently reading and opens a list of every prompt in the session.
- Copy any code block in a conversation with one press, and open links from the transcript directly.
- Rename a branch from task detail.
- Start and close a session from the keyboard; the standalone task launcher moves to Shift+Alt+N.
- The Add resources dialog can filter by linked work and shows a badge for work already on a task.

### Improvements

- The Agent Graph is much lighter and no longer burns CPU and GPU while sitting open. The picture also holds still while the fleet works: the camera frames what you selected and stays there, roots stop reordering themselves, and node panels answer the node you picked.
- Worktrees an agent creates are now attributed to the session and task that made them.
- The task page's working-changes tree shows added and removed line counts per file and per section.
- Attention toasts opened from the Dashboard now show the task in a side panel instead of navigating away from your list, panels and scroll position.
- Issue and pull request refresh no longer stalls for a minute or more on large organizations.

### Fixes

- Picking an existing branch in the Task Launcher checks it out instead of leaving the repo on a detached HEAD.
- Launching a task no longer fails permanently after a repository's default branch is renamed. It falls back to the repo's current default, and a genuinely missing branch is named along with how to fix it.
- Archive Task and Delete Worktree no longer warn that commits will be lost when those commits are already pushed and part of an open pull request.
- Typing `/` shows your agent's skills in every composer, including the launcher and the dashboard dock, and a slow first probe no longer leaves the menu permanently empty.
- Signing in to an agent account unblocks every session waiting on it, not just one.
- Pasting a pull request or issue URL resolves it directly instead of only matching rows already loaded.
- Merged pull requests stay visible in the Dashboard's Related panel, and a multi-repo task is only finished once all of its pull requests are merged.
- Tasks no longer climb through the progress lifecycle on a cold start.
- A task can attach more than one pull request again.
- Removing a worktree that git only partly removed now cleans up the leftover folder and the stale entry blocking the retry, instead of failing every retry the same way.
- Task folders no longer end up with an unresolved repository placeholder in their path, which made them illegal filenames on Windows.
- Remote windows recover on their own: a disconnect returns the window to local Kepler, and a crashed remote window recovers instead of being stranded.
- The remote tunnel no longer flaps in a reconnect loop, and Remote Access works from inside a Remote Environment.
- Updating while connected to a remote host restarts correctly, and a failed update now tells you what went wrong instead of silently reverting.
- Images returned by tool calls render in the conversation, and structured tool errors are formatted rather than dumped.
- On macOS, traffic lights are placed correctly when a window is created zoomed.
- Copying from the terminal works through Kepler's own clipboard path.
- The default repositories folder is only scanned when asked for.
- Remote access starts on another port when the requested one is refused rather than blocked.

***

<a id="v0-9-1"></a>
## Version 0.9.1

<kbd>Tuesday, August 25th, 2026</kbd>

### Features

- Changed files are now a real file tree, and every file in a diff lives in one continuous scroller. Clicking a file jumps to it instead of reloading the view.
- Large commits paint straight away: a 200-file diff no longer downloads every file before showing the first row, and full contents load per file as you expand them.
- Select several files in the tree with Cmd/Ctrl+click, Shift+Arrow or Cmd+A, and stage, unstage or discard them from a right-click menu.
- New and binary files now render properly in a diff: a new file shows as a whole file, and image changes show a before/after preview.
- Codex sub-agents now show up as their own cards in the conversation.

### Improvements

- Worktree headers show how far a branch has drifted from its base, with distinct behind, diverged and conflict states and a tooltip explaining each.
- Worktree rows in a task's Changes panel now lead with the branch you're on instead of the folder name, with the repo and base on a second line.

### Fixes

- Typing `/` in the launch composer shows your agent's skills again.
- A dormant or disconnected session's conversation is no longer blank. The saved transcript is served back.
- Deleting a git worktree no longer destroys the conversation that ran in it; the session is kept, marked as missing its worktree, and stays readable.
- Connecting an integration now names the account you're signed in to Kepler as, instead of silently using whichever account your browser is logged in to.
- Tasks backed by a folder rather than a git worktree keep their "Start a new session" button.
- "Add repository" in the Add resources dialog is no longer disabled while a repo's default branch is still resolving, or for a repo with no resolvable base.
- Resuming a session that no longer exists closes the tab and tells you why, instead of failing silently.
- A full disk during a save now says so, rather than failing without explanation.
- A sign-in code that was already used now explains what to do next.
- Agent Settings cards show the right agent name in the Accounts section instead of always saying "Claude Code".
- The action button on a Kanban column card no longer overhangs the card's border.
- Kepler's hook server falls back to another port when the remembered one is refused.
- Auto-update no longer offers a version before all of its files are published.

***

<a id="v0-9-0"></a>
## Version 0.9.0

<kbd>Monday, August 24th, 2026</kbd>

### Features

- New task detail view: every task gets its own workspace, with split panes, a rail of its resources, tabbed sessions and integrated terminals.
- New Task Launcher: start a task by writing the prompt first. Repos, issues, pull requests, files and folders attach as resources, and a task no longer needs a repo at all.
- Tasks name themselves from your prompt, and can be renamed or archived from any surface.
- Add resources: browse issues and pull requests with live filters for relationship, repo, state, draft and recency, with search pushed out to every connected provider.
- Actions: write your own prompt actions, pick an agent per action, and fire them from any surface.
- Agent Graph: a live graph of what your agent fleet is doing, with previews, replay and a time scrubber, on the Dashboard and beside a conversation.
- Interactive plan review: read an agent's plan and comment on it inline before the work starts.
- Remote Access is now generally available: a built-in tunnel to reach Kepler from anywhere, with a QR code and controls in the top bar. Your machine stays awake while it's on.
- Find in conversation with Cmd/Ctrl+F.
- Dashboard gains a "Needs my attention" grouping, an archive bucket with bulk cleanup, foldable sections, provider filters, per-worktree controls, terminals in the side panel, several task panels open at once with pinning, and a rows-and-columns list layout.
- Multiple accounts per agent for Codex, Copilot and Auggie.
- Grok Build harness is now supported.
- Bring your own agent: point Kepler at any ACP compatible agent server of your own.
- Agents can manage their own task: list and attach resources, create and discard worktrees, and write task notes.
- Add an existing local repository from Settings or the task dialog, and give repositories a custom display name and description.
- Clones now authenticate with your account's provider token, including enterprise hosts, and adopt an existing folder on disk instead of failing.
- Delete a worktree from the UI, with live guards and an explicit confirmation when something would be lost.
- New "Allow for this session" permission tier, and you can answer a permission request straight from its notification.
- Voice input has a guided, end-to-end setup.
- Dashboard, task view and Settings now work on tablet and phone screens.
- Kepler asks for confirmation before quitting with sessions still running.

### Improvements

- Rebuilt design system: one consistent set of colors, type and spacing, with contrast measured against WCAG AA in both light and dark.
- Much faster startup: cold launch reaches first content sooner, and a freshly launched task is interactive immediately.
- Issue and pull request search runs on the provider instead of locally, so long lists load instantly.
- Conversations read more calmly: consecutive tool calls collapse into clusters, batched edits group together, subagent work folds into a single card, and permission requests render inline in the transcript.
- Markdown files an agent writes render as formatted documents, with a toggle back to the source.
- Quote a selection into the composer as a blockquote, and use a right-click menu in chat, the composer and terminals.
- Rebase and merge move to a new sync engine, with a reliable conflict indicator before you start.
- Token usage is clearer: a redesigned quota gauge, Codex usage-limit resets, Auggie credits and billing cycle, and an account-wide rate-limit indicator across sessions.
- Diff highlighting moved off the main thread, so large diffs no longer stutter the UI.
- Settings split into focused sub-pages, with Remote Access on its own page, and one consistent page header across the app.
- Branch and worktree pickers, and the repo/branch selector in the launcher, were rebuilt for speed and clarity.

### Fixes

- Transcripts no longer go blank, lose their scroll position on tab switches, or restore resumed history out of order.
- Dormant and disconnected sessions recover instead of showing a mute screen, and reconnects correct a stale view.
- Your per-session model, mode and effort picks survive a restart, and a retired model no longer lingers in the picker.
- Zoom survives a macOS Space switch, a window resize and waking from sleep, and windows restore onto the monitor they were on.
- New worktrees fork off the remote default branch instead of whatever HEAD happened to be, and the launcher names the real base branch.
- A revoked or expired provider token is reported for what it is instead of failing every read. An expired Claude login is told apart from being signed out, with a warning before it expires.
- Terminal typing and panel resizing arrive in order, so fast input no longer transposes characters and a drag settles at the final size.
- External agent sessions are discovered across every account and custom home directory, including Codex's current session format.
- Long network Git operations no longer time out at 60 seconds, and an authentication failure surfaces an actionable error instead of hanging on a hidden prompt.
- Notifications are kept for what failed rather than for what worked, and toasts no longer navigate you away when a turn ends.
- Many Dashboard fixes: selection survives tab switches, status colors survive a restart, work starts in the panel it was fired from, and a provider refresh in flight is no longer read as an empty answer.

### Breaking changes

- The List, Kanban and Console views have been removed. The Dashboard is the roster and the task detail view is where work happens.
- The same-network LAN serve mode and the ngrok URL override are gone. Use Remote Access instead.
- Once your data has been migrated by this version, older builds will refuse to open it rather than risk corrupting it.

***

<a id="v0-8-1"></a>
## Version 0.8.1

<kbd>Thursday, July 23rd, 2026</kbd>

### Fixes

- Shift+Enter inserts a newline again in terminal and CLI sessions.
- Assistant messages no longer appear cut off around tool call cards in chat.
- Sessions with outdated or invalid saved model options now load reliably.

***

<a id="v0-8-0"></a>
## Version 0.8.0

<kbd>Wednesday, July 22nd, 2026</kbd>

### Features

- Redesigned remote connection experience: switch between your local and remote environments from a lightweight title-bar popover, with host setup, connection details, and diagnostics moved into a dedicated panel.
- Sign in to Claude Code through your browser without dropping to a terminal, including on remote and SSH connections.
- The repo picker now auto-populates from your Default Repositories Folder.
- Refreshed app icon.

### Improvements

- Remote connections are more secure and more stable, with stronger protection against unauthorized access and smoother recovery from dropped connections and failed sign-ins.
- Agent CLIs now report "Kepler" as the client name, so it shows correctly in places like your Anthropic dashboard.
- Skills and slash commands are now discovered per repository, not just per agent.

### Fixes

- The app now reloads itself after an update instead of failing to load with a stale module.
- Stale saved sessions are closed cleanly instead of getting stuck trying to reconnect.
- Terminal sessions launched with the Default agent no longer reuse a stale model, mode, or effort.
- The model picker is restored for agents preselected with a legacy model.
- Model and mode selection now works for Auggie.
- Terminal environment inherited from VS Code no longer leaks into spawned agents.
- Pull request links on a card now stay scoped to that card's own repository.
- The worktree header now reflects the loaded branch instead of the current git status.
- Long labels in the focused Console column now truncate instead of overflowing.

***

<a id="v0-7-12"></a>
## Version 0.7.12

<kbd>Monday, July 13th, 2026</kbd>

### Features

- Queue up prompts while the agent is busy. They're kept across disconnects, re-authentication, and reconnects.
- Disconnect a provider directly from Settings → Provider Integrations.
- Unified filter and sort menu for the task sidebar.

### Improvements

- Task sidebar keeps a stable, predictable order.
- Tooltips now show the full text on truncated picker labels.
- Updated the bundled Claude and Codex agents.

### Fixes

- More reliable session teardown, cancellation, and recovery when a prompt fails to send.
- Pull request data no longer stays frozen after repeated background refresh warnings.
- Pull request branch matching is now scoped to each card's own repository.
- Removed a spurious "Task completed" notification when resuming a worktree.
- Clicks now pass through correctly when a dialog opens over another dialog.

***

<a id="v0-7-11"></a>
## Version 0.7.11

<kbd>Wednesday, July 8th, 2026</kbd>

### Features

- Paste non-image files directly into the terminal on Windows and Linux.

### Fixes

- Worktrees now show up correctly in the sidebar on remote and production builds.
- Fixed a duplicate agent tab briefly appearing when starting a session.

***

<a id="v0-7-10"></a>
## Version 0.7.10

<kbd>Tuesday, July 7th, 2026</kbd>

### Features

- Augment's Auggie is now available as an AI agent, with in-app browser sign-in for both local and remote/SSH connections.
- Save default agent options that persist per account, so new sessions start with your preferred model and settings.
- Turn off notifications for external terminal tasks with a new opt-out setting.

### Improvements

- Remote connections over SSH and WSL are more reliable: "Open in…" and "Reveal" now work on the host machine, desktop notifications are restored for remote sessions, and failing connections re-provision and retry automatically.
- Windows restore more reliably after a restart, and remote windows are no longer silently downgraded to local when sign-in briefly fails at startup.
- Dismiss all notifications at once with a new pill, and each toast keeps its own close button.

### Fixes

- The app zoom level now persists reliably instead of being reset by per-site zoom state.
- Assistant messages no longer split into fragments when a tool runs mid-response, and streamed text renders as one continuous message.
- The model list in the launcher stays in sync with the session's model picker.
- In-app notification toasts now appear only in the focused window.
- The launcher now surfaces provider errors instead of silently dropping them.
- Clearing the log now closes the confirmation dialog.
- macOS no longer shows a false "malware" warning for bundled command-line tools on launch.

***

<a id="v0-7-9"></a>
## Version 0.7.9

<kbd>Tuesday, June 30th, 2026</kbd>

### Features

- Native desktop notifications on macOS, with an in-app toast fallback.
- Choose which Claude account to use when launching a task.
- Switch between multiple connected integrations of the same provider.
- Browse issues and pull requests from a secondary account without changing your primary one.
- Multi-select questions from the agent are now supported in local sessions.
- Tasks now remember the base branch they were launched from.

### Improvements

- Pull requests are matched to worktrees by their upstream branch, for more accurate correlations.

### Fixes

- Claude agent sessions now start correctly on Windows when Claude is installed via npm.
- Copilot agent sessions no longer fail to start on Windows when Copilot is installed as a global npm package.
- Bundled agent sessions no longer flash console windows on Windows.
- Pull requests where you're a reviewer no longer disappear when filtering by repository.
- Clicking "Chat about this" on an agent prompt now declines it cleanly instead of canceling the session.
- Bitbucket connection warnings are now handled gracefully.
- Issues now resolve to the correct repository.
- Long edges in the commit graph route around intermediate lanes for a cleaner layout.
- Modals now close only via Escape or the close button, not by clicking outside.
- The context-usage popover renders above the overflow menu instead of behind it.

***

<a id="v0-7-8"></a>
## Version 0.7.8

<kbd>Friday, June 26th, 2026</kbd>

### Features

- Right-click any worktree row in the sidebar for a context menu of actions.
- Kepler is now available as a Flatpak and on the Arch User Repository (AUR).

### Improvements

- The Task Launcher now surfaces transient fetch errors, such as rate limits and timeouts, instead of failing silently.

### Fixes

- Remote connections now recover automatically after a restart or sleep.
- Manually opened terminals receive focus; terminals spawned by a command no longer steal it.
- The Claude Code agent terminal no longer closes immediately when a managed MCP config is present.
- Long commands in the run-command menu now wrap instead of overflowing, and the menu width is capped.
- Picker menus in chat fit their contents, with clearer scrolling when the list overflows.
- Window state is now saved correctly when macOS restarts the app to apply an update.

***

<a id="v0-7-7"></a>
## Version 0.7.7

<kbd>Tuesday, June 23rd, 2026</kbd>

### Fixes

- Fixed a Windows installer issue where some application files were not extracted, which could prevent the app from launching.
- The sign-in screen logo now displays correctly.

***

<a id="v0-7-6"></a>
## Version 0.7.6

<kbd>Tuesday, June 23rd, 2026</kbd>

### Features

- Each window's title bar now reflects the remote connection it's attached to.

### Fixes

- Fixed launching the agent terminal when Kepler is installed through a symlink on Linux.
- The terminal launcher no longer drops the initial prompt when starting a session.

***

<a id="v0-7-5"></a>
## Version 0.7.5

<kbd>Monday, June 22nd, 2026</kbd>

### Features

- Sign in with multiple Claude Code accounts and switch between them.
- Agents can now ask you multiple-choice questions during local sessions.

### Improvements

- Smoother app startup with a unified loading spinner and faster task-list loading.
- Error messages now include the details returned by the server instead of just a status code.

### Fixes

- Agent sessions now recover automatically when an authentication token expires mid-session.
- Claude usage now reads from the correct account when more than one is signed in.
- Manually run commands can now be stopped even after running longer than five minutes.
- Pull request commits stay visible in the review commit graph.
- External CLI session status is now preserved across app restarts.
- Task launch failures are now shown to you instead of failing silently.
- Deleted worktrees no longer trigger repeated status-check errors.

***

<a id="v0-7-4"></a>
## Version 0.7.4

<kbd>Friday, June 19th, 2026</kbd>

### Features

- Manual commands now run in a visible terminal session, so you can watch live output and stop them from the terminal panel.
- The Task Launcher now hides issues and pull requests that already have tasks by default, with a Show tasked toggle when you need them.

### Fixes

- Launcher pickers now open with the selected item already visible and no jumpy scrolling on hover.
- Pull request status is clearer in the sidebar, and worktrees with open pull requests stay in Review instead of moving to Done because of older closed pull requests.
- Task launch now avoids branch-name conflicts with existing nested branch names.

***

<a id="v0-7-3"></a>
## Version 0.7.3

<kbd>Friday, June 19th, 2026</kbd>

### Fixes

- Launching a task from a remote-only branch now retries on transient network failures instead of immediately failing to create worktrees.
- Improved stability for certain unhandled errors.

***

<a id="v0-7-2"></a>
## Version 0.7.2

<kbd>Thursday, June 18th, 2026</kbd>

### Features

- Run a configured command directly from a Kanban card or the chat modal.
- Kanban cards move to the Done column automatically when their pull request merges or closes.
- Press Ctrl+Q to fully quit Kepler on Windows and Linux.

### Improvements

- The Task Launcher keeps a stable size per tab and now floats above fullscreen apps.
- Console layout is remembered as you navigate between views.
- The task setup toast now shows the worktree name and the commands it ran.
- Pull request links now appear on worktrees even when their branch can't be auto-matched.
- Settings feature toggles are realigned into consistent, unified checkbox rows.

### Fixes

- Signing out now fully signs you out of Claude Code.
- Model, mode, effort, and shared context are preserved when you switch a session's strategy.
- Agent sessions now start reliably on Windows.
- Kepler-locked worktrees are removed reliably on Windows.
- Signing in from WSL now opens the Windows browser.
- Terminal sessions open in the correct working directory, and the first agent turn starts faster.
- CLI sessions now start correctly in direct (non-git) worktrees.
- Terminals keep their width and no longer flash when switching views.
- Leftover agent and terminal processes are cleaned up reliably after a crash or when a session ends.
- The Console now sorts reliably, keeps keystrokes isolated to the focused column, and no longer shows duplicate notifications.
- Console input controls collapse cleanly in narrow columns.
- Horizontal trackpad scrolling now works across Console columns.
- Tasks reuse an existing worktree on a branch when its label can't be resolved.
- The onboarding setup button no longer flashes before setup finishes loading.
- The Claude strategy popover now uses a gear icon instead of a warning icon.

***

<a id="v0-7-1"></a>
## Version 0.7.1

<kbd>Tuesday, June 16th, 2026</kbd>

### Features

- Rich chat is now the default mode for Claude Code sessions.
- Remote development now works against Windows machines over SSH.

### Improvements

- Smoother trackpad scrolling in full-screen terminal apps, backed by a faster terminal renderer.
- Pull request lists now load every page, so large sets of PRs show up completely.

### Fixes

- Claude Code sessions started outside Kepler are now detected, scoped to the right repo, and recovered from their transcripts.
- macOS line-editing shortcuts (such as Ctrl+A and Ctrl+E) now reach the shell in the terminal.
- Restoring a session from the picker now selects and resumes it automatically.
- Your open windows are now kept when the app restarts to apply an update.
- Reconnecting to a session that errored now restores its model, mode, and reasoning effort.
- Remote installs are more reliable when a previous install was interrupted or two run at the same time.
- Diffs no longer show spurious changes caused by differing line endings.
- A task's commit list no longer includes unrelated commits when your local main branch is behind the remote.

***

<a id="v0-7-0"></a>
## Version 0.7.0

<kbd>Monday, June 15th, 2026</kbd>

### Features

- The worktree sidebar now draws a lane graph when your branch has diverged from its upstream, so you can see the split at a glance.

### Fixes

- Resuming an agent session that the backend no longer recognizes now starts a fresh session instead of failing.
- A terminal's initial prompt is now reliably delivered when its session starts.
- Terminal contents no longer flash garbled on open. Buffer replay now waits until the terminal is correctly sized.
- Kepler now returns you to the home view when a worktree is deleted outside the app, instead of leaving you on a broken page.
