---
title: Repository Settings in Kepler
description: "Set where Kepler clones repositories and creates worktrees, trust and edit your repositories, and update or clean up worktrees and branches."
post_date: "2026-10-30 22:32:33"
post_excerpt: "Set where Kepler clones repositories and creates worktrees, trust and edit your repositories, and update or clean up worktrees and branches."
product: Kepler
feature: Settings
content_type: reference
audience: developer
plan_required: all
os_support: [Windows, macOS, Linux]
git_hosts: [github, github-enterprise, gitlab, gitlab-self-managed, bitbucket, bitbucket-data-center, azure-devops, azure-devops-server]
integrations: []
hosted_variant: both
status: preview
last_verified: 2026-12
llms_include: true
tags: [settings, repositories, worktrees, branches, branch-prefix, folder-locations, variables, per-repository-commands, projects, aliases]
taxonomy:
  category: kepler
custom_fields:
    nav_category: "kepler-configuration"
    nav_label: "Repository Settings"
    nav_order: 30
    nav_parent: "kepler-behavior-and-integration-settings"
    page_type: "content"
    card_icon: "git-branch"
    card_color: "amber"
    card_description: "Clone locations, per-repository commands, worktree cleanup and projects"
    rank_math_description: "Set where Kepler clones repositories and creates worktrees, trust and edit your repositories, and update or clean up worktrees and branches."
---
<kbd>Last updated: December 2026</kbd>

Use **Settings → Repositories** to set where Kepler by GitKraken clones repositories and creates worktrees, and how it names branches. Here you also add, trust, and edit the repositories and folders Kepler tracks, clean up worktrees and branches, and group repositories into projects.

<a id="repositories-folder"></a>

## Default locations

**Default locations** sets where Kepler puts repositories and worktrees, and how it names the branches it creates:

| Setting | What it controls | Default |
|---|---|---|
| **Repositories folder** | Where Kepler clones repositories, and where it looks for repositories to add | `~/kepler/repositories` |
| **Worktrees folder** | *Where Kepler creates worktrees, for new tasks and when an agent asks for one.* | `~/kepler/worktrees` |
| **Branch prefix** | *Starts the name of every branch Kepler creates. A repo can set its own in its settings.* | `kepler/` |

Type a path, or click **Choose a folder** beside a folder field to browse. An edit saves when you leave the field. If the **Repositories folder** does not exist yet, Kepler creates it when you clone.

### Scan the repositories folder

When you change the **Repositories folder**, Kepler scans the new folder and adds the repositories already in it. This scan skips any repository you removed; to bring one back, add it yourself with **Add repositories**. Repositories the scan adds start untrusted, and the message after the scan offers to trust them, or to trust the folder they are in. See [Trust a repository](#trust-a-repository).

After a scan that added repositories, **Undo** removes them again, except any you have used or changed since the scan. To scan, the setting needs a full folder path before any variable in it.

To choose which repositories to add instead, click **Scan for repositories** beside the field. It opens the **Add Repositories** dialog. See [Add a repository](#add-a-repository).

To trust every repository in this folder, including ones added there later, select **Trust everything in this folder** under the field. It does not show when the folder is a drive root, your home folder, or a folder that contains your home folder.

### Worktrees folder

If a **Worktrees folder** has text before `<REPOSITORY_PATH>`, Kepler adds each repository's full path after that text. The field suggests 2 patterns that work: worktrees next to each repository, or a subfolder per repository. On Windows, Kepler does not save a path like this, so use one of the 2 patterns.

### Branch prefix

The prefix applies to **automatic** names only. Kepler uses a branch name you type exactly as you typed it, so a repository with an enforced `feat/` or `fix/` push rule still works. If your prefix does not end in a separator, Kepler adds a `/`, so `team` becomes `team/`, while `ea-` stays as you typed it.

To override the prefix for one repository, use its [Edit repo](#edit-a-repository) page.

### The Variables menu

A folder field that takes variables has a **Variables** menu beside it. Pick a variable, such as **REPOSITORY PATH**, to insert it at the cursor. Kepler fills it in when it creates the folder, so one pattern works for every repository. Each field offers only the variables it can fill in:

| Field | Variables offered |
|---|---|
| **Worktrees folder** | `<REPOSITORY_PATH>` (*Main repo folder*), `<REPOSITORY_NAME>` (*Repo name*) |
| **Repositories folder** | `<REPOSITORY_NAME>` |

For example, `<REPOSITORY_PATH>/.worktrees/<REPOSITORY_NAME>` nests each worktree inside the repository it belongs to.

Per-repository commands have a **Variables** menu of their own, with 2 more variables. See [Per-repository commands](#per-repository-commands).

<figure style="text-align:center">
  <a href="/wp-content/uploads/folder-fields-oct-2026-v3@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/folder-fields-oct-2026-v3@2x.png" class="help-center-img img-bordered" alt="The Worktrees folder field in Settings › Tasks, set to /home/alex/kepler/worktrees, with its Variables menu open listing the REPOSITORY PATH tag (Main repo folder) and the REPOSITORY NAME tag (Repo name), each beside its raw token, and the Choose a folder button beside the field.">
  </a>
  <figcaption style="text-align:center; color:#888">The Worktrees folder field in Settings → Repositories, with the Variables menu open.</figcaption>
</figure>

## Your repos and folders

**Your repos and folders** lists every repository Kepler tracks and every folder you have attached to a task. Each row shows its name, its path on disk, how many commands it has, and a shield that shows whether you trust it. The section has these controls:

| Control | What it does |
|---|---|
| **Filter repos and folders** | Narrows the list by name |
| **Show** | Lists **All**, **Trusted**, or **Untrusted** repos and folders, each with a count |
| Shield | Trusts the row, or stops trusting it, in one click |
| A row | Click it to open the repository's **Edit repo** page, or the folder's page |
| **Add repositories** | Opens the **Add Repositories** page. See below |
| **Add folder…** | Adds a plain folder |
| Trash icon | Stops tracking the repository or folder, and leaves the folder on disk |

If a folder you added later becomes a Git repository, for example after `git init`, Kepler treats it as a repository from then on.

Removing a repository deletes its sessions, terminals, and configured commands, and ends any live agent and terminal sessions tied to it. Kepler asks you to confirm first.

### Add a repository

**Add Repositories** is where you add repositories to Kepler: pick from the repositories Kepler found, scan a folder, paste a URL to clone, or create a new repository. **Add repositories** in **Your repos and folders** opens it as a page. **Scan for repositories**, beside the **Repositories folder** field, opens it as a dialog.

<figure style="text-align:center">
  <a href="/wp-content/uploads/ade-add-repositories-dialog-dec-2026.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/ade-add-repositories-dialog-dec-2026.png" class="help-center-img img-bordered" alt="The Add Repositories dialog with an empty Folder or URL field and Found repositories listing acme-api, acme-docs, acme-mobile and design-tokens, with acme-api and acme-docs selected. Below are the cleared Trust the repos you’re adding box, Create a new repository, Cancel and Add 2 to Kepler.">
  </a>
  <figcaption style="text-align:center; color:#888">The Add Repositories dialog, with 2 found repositories selected.</figcaption>
</figure>

To add repositories that are already on disk, follow these steps:

1. Click **Add repositories**.
2. Under **Found repositories**, select the repositories you want. To look in another folder, type its path in **Folder or URL**, or click **Choose a folder to scan**. In a local window of the desktop app, you can also drop a folder onto the field.
3. To trust the repositories as you add them, select **Trust the repos you’re adding**. The box starts cleared, and repositories you add without it stay untrusted.
4. Click **Add {count} to Kepler**.

To clone a repository, follow these steps:

1. Paste the repository's URL in **Folder or URL**, and click **Continue**.
2. In **Clone into**, check where Kepler will clone it. Kepler also says if the repository is already in Kepler. Edit the name, description, and branch prefix if you need to.
3. Click **Clone**.

You can leave the page while a clone runs. The clone continues, and a notification tells you when it finishes or why it failed.

To start a repository from scratch, click **Create a new repository**.

### Edit a repository

Click a repository's row to open its **Edit repo** page. The page shows the repository's path, its remote, and its branches. When Kepler knows the remote's host, click the remote's provider line to open the repository there (**Open on {provider}**). The page has these parts:

| Part | What it holds |
|---|---|
| **Name** | How this repo is listed in Kepler. Leave it empty to use the folder name |
| **Aliases** | Short names for this repo when talking to agents, separated by commas, such as `api, backend` |
| **Description** | What this repo is for. Agents working in it read this |
| **Trusted** | A checkbox that lets Kepler run git in this repo. See [Trust a repository](#trust-a-repository) |
| **Branch prefix** | Overrides the prefix from [Default locations](#default-locations) for this repository only. See below |
| **Default base branch** | The branch new tasks in this repo create their branch from, unless you pick another. Left on **Remote's default branch**, it follows the remote |
| **Branch synchronization** | How this repo's branches update by default (**Rebase** or **Merge**), and whether to push after an update. See [Update worktrees](#update-worktrees) |
| **Commands** | Shell commands for this repository. See [Per-repository commands](#per-repository-commands) |
| **MCP servers** | Extra tools your agents get in this repo, on top of their own lists. See [MCP Servers](/kepler/mcp-servers) |

**Name**, **Aliases**, and **Description** are optional. The page has no **Save** button: each field saves on its own and shows its save status. Some fields have more rules:

- A repository you name keeps that name exactly.
- An alias cannot contain a colon, or repeat another repository's alias or name.
- Agents working in this repo read the description, so write a full sentence.

In a WSL window, a repository stored on a Windows drive shows a warning on its Edit repo page, because git and agents are slow from WSL there. For faster access, clone it into the Linux file system, such as your home folder.

<figure style="text-align:center">
  <a href="/wp-content/uploads/edit-repo-dialog-oct-2026-v6@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/edit-repo-dialog-oct-2026-v6@2x.png" class="help-center-img img-bordered" alt="The Edit repo page for acme-web in Settings › Repositories: its path and main · 2 branches; Name, Aliases (empty, placeholder api, backend) and Description, each with its help line; Trusted ticked; Branch prefix on Default (kepler/) with the example kepler/fix-login-form; and Branch synchronization, with How to update set to Rebase and Push after update unticked. Below come Commands, with Add command, Install deps (Runs on creation) and Dev server, and MCP servers, with Add server, Agent set to Claude Code CLI and acme-issues, docs-search and acme-analytics switched on.">
  </a>
  <figcaption style="text-align:center; color:#888">The Edit repo page.</figcaption>
</figure>

#### Branch prefix, per repository

The **Branch prefix** control has 3 options:

| Option | What it does |
|---|---|
| **Default ({value})** | Uses the prefix from [Default locations](#default-locations) |
| **None** | Creates task branches with no prefix |
| **Custom** | A prefix for this repository only |

**New task branches will look like** shows an example branch name for your choice.

Kepler does not save a prefix that the repository already uses as a local branch name. Rename that branch, or choose another prefix.

#### Trust a repository

Kepler runs no git in a repository or folder you have not trusted, because a repository's own settings can run programs. Until you trust it, its status, branches, and changes stay empty.

To trust a repository or folder, use one of these:

- Click the shield on its row in **Your repos and folders**, or select **Trusted** on its page. If a trusted folder covers the repository, **Trusted** is selected and dimmed, and its help names the folder to change it in.
- At the top of **Your repos and folders**, under **Trusted folders**, click **Trust a folder…** to trust everything inside a folder, including what you add there later. You cannot trust a whole drive or filesystem root. A repository trusted this way shows **via** and the folder. To stop trusting it, remove the folder from **Trusted folders**.
- Under **Repos and folders**, pick **Untrusted** to see untrusted repos and folders grouped by parent folder. Select rows and trust them together from the bar at the bottom, or trust a group's whole folder with **Trust *folder*** beside it, such as **Trust acme**.
- Click **Trust**, **Trust and retry**, or **Trust and start** where Kepler asks, such as in a task's Changes view or when you start a task in the **New task** composer.

While a repository is trusted, agent sessions in it also skip the agent's own trust question.

<figure style="text-align:center">
  <a href="/wp-content/uploads/repositories-trust-nov-2026-v2@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/repositories-trust-nov-2026-v2@2x.png" class="help-center-img img-bordered" alt="Your repos and folders, with one folder under Trusted folders and the Untrusted 2 view selected. Two repos grouped under /home/alex/code/acme, beside Trust acme, are ticked, and the bar at the bottom reads 2 selected with Trust 2.">
  </a>
  <figcaption style="text-align:center; color:#888">Untrusted repos grouped by folder, ready to trust together.</figcaption>
</figure>

### Per-repository commands

Use commands to run your dev server, tests, or build from a task's worktree in one click. A command can also run when Kepler creates a new worktree, for example to install dependencies. Commands are shell commands for one repository. An agent can also add, change, or delete a repository's commands, and asks for your approval first.

To add a command, click **Add command** in the **Commands** section of the Edit repo page. Each command row has these fields:

| Field | What it does |
|---|---|
| Name | A label, for example *Install deps*. You pick the command by this name from the **Run** menu |
| Command | The shell command, for example `pnpm install`. Its **Variables** menu inserts any of the variables below |
| **Run on worktree creation** | Runs the command each time Kepler creates a worktree for this repository. Off by default |
| **Agents can start this without asking** | Lets an agent start this command from its task without asking you first |

To save a row, click **Add command** (or **Save** on a stored command), or press **Ctrl/⌘ + Enter**. Each command saves on its own.

Commands accept 4 variables, which Kepler fills in when the command runs:

| Variable | Resolves to |
|---|---|
| `<REPOSITORY_PATH>` | Main repo folder |
| `<REPOSITORY_NAME>` | Repo name |
| `<SOURCE_PATH>` | Where files come from (the main repo, or the source worktree when forking) |
| `<WORKTREE_PATH>` | The new worktree folder |

To reorder commands, drag a row by its handle, or move it from the keyboard with **Alt/⌥ + ↑** and **Alt/⌥ + ↓**. A new order saves at once. The order sets the order of the **Run** menu, and the order in which commands set to run on worktree creation run.

A row needs both a name and a command before you can save it. A closed row that is not saved yet shows **Not saved**. **Remove command** deletes a saved command, and the notification that follows offers **Undo**.

Commands set to run on worktree creation run one at a time, in list order. If one fails, Kepler skips the rest. Each command runs in the new worktree's folder. On macOS and Linux, it runs through your login shell, so tools set up in your shell profile, such as `nvm`, are available. On Windows, it runs in Command Prompt (`cmd.exe`). Each command has a 10-minute timeout.

A failed command does not undo the worktree. The worktree exists but may not be usable. To fix it:

1. Read the command output in the task.
2. Correct the command here.
3. Run it again from the **Run** menu.

An agent can start a stored command in a terminal on its own task, but never a command you have not stored. It asks you first if the repository is not trusted or **Agents can start this without asking** is cleared. **Always allow** on its request selects that checkbox. See [Tasks and Resources](/kepler/tasks-and-resources).

To run a command from the task view:

1. Right-click a worktree row in the task's context panel.
2. Open the **Run** submenu, beside **Open in**. It lists that repository's commands.
3. Click a command. It runs in that worktree, in a terminal.

**Run** was called **Run command here** in earlier versions. **Create command…** at the foot of the submenu opens the Edit repo page with a new command. A repository with no commands yet shows **No commands yet** above it. To stop a running command, use the run button or its menu.

<figure style="text-align:center">
  <a href="/wp-content/uploads/repo-commands-oct-2026-v4@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/repo-commands-oct-2026-v4@2x.png" class="help-center-img img-bordered" alt="The Commands section of the Edit repo page for acme-web: Add command, Install deps (pnpm install) with the Runs on creation chip, and Dev server open for editing with its name, Run on worktree creation unticked, the command pnpm dev with Variables, Agents can start this without asking ticked, and Cancel and Save. Below them, a note says commands run in the worktree folder with your login shell and their order sets the Run menu order.">
  </a>
  <figcaption style="text-align:center; color:#888">A repository's Commands, with one row open for editing.</figcaption>
</figure>

### Copy ignored files into new worktrees

A new worktree starts without your repository's git-ignored files, such as `.env`. To copy some of them, list them in a `.worktreeinclude` file at the repository's root, in the same format as `.gitignore`. Kepler copies them before any command set to run on worktree creation starts. It copies only files that git also ignores in the new worktree, so a copied secret cannot be committed by mistake, and it never overwrites a file already there.

## Worktrees and branches

To update, clean up, or delete worktrees and local branches across your repositories, click **Manage worktrees and branches** on the Repositories page. The **Worktrees and branches** sub-page opens.

On the sub-page, you can see which worktrees and local branches are stale, update the ones that are behind, and delete what is done. It lists every worktree, and every local branch that no worktree holds, grouped by repository, and a summary says how many look safe to delete. Kepler deletes nothing until you ask, and never deletes the base branch, which has a **Base** badge.

The sub-page has these controls:

| Control | What it does |
|---|---|
| **Search branch, path or repo** | Narrows the list. Every word you type must match the branch, the path, or the repository name |
| **Show worktrees and branches** | Filters by status: **Safe to delete**, **Needs update**, **Conflicts**, **Stale**, or **All** |
| **Show worktrees, branches or both** | Shows **All**, **Worktrees only**, or **Branches only** |
| **Stale after** *n* **days** | Sets how many days without activity make a row stale. Defaults to 14 |
| **Re-check** | Fetches every repository's remotes and checks the list again |
| **Select all** | Selects the rows in the current view |
| Selection bar | Has **Clear**, **Create task**, **Update**, and **Delete**. **Update** and **Delete** act only on selected rows you can see |

**Create task** opens the **New task** composer with the selected worktrees and branches already added: each worktree as it is, and each branch without a worktree as a branch to work on. Kepler creates nothing until you start or prepare the task. See [Create a task](/kepler/create-task).

Each row shows the following:

- Where it stands with its upstream: commits to push (↑) and pull (↓), **No upstream**, or **Upstream gone**.
- How it compares with its base, such as **3 behind main**, and how many files are uncommitted.
- How long since it was last touched, and why it may be finished, such as being merged into its base.
- The tasks, sessions, and pull request tied to it. An **External** count shows sessions started outside Kepler.

With a Jira or Jira Server account connected, a row whose branch name references a Jira issue shows a chip for that issue. To open the issue in your browser, click the chip. See [Issue Tracker Integrations](/kepler/issue-tracker-integrations).

A row counts as one or more of the following:

- **Safe to delete**: its work has landed (merged into the base, or its pull request merged or closed with the upstream gone), and nothing is uncommitted, unpushed, or in use.
- **Needs update**: behind the base branch with no known conflict, so an update can bring it up to date.
- **Conflicts**: behind the base branch, and merging the base in would conflict, so you have to update it by hand.
- **Stale**: no activity for longer than the stale threshold, but nothing proves the work landed. Deleting it can lose uncommitted or unpushed work.

**Needs update** and **Conflicts** leave out rows that are safe to delete.

<figure style="text-align:center">
  <a href="/wp-content/uploads/ade-worktree-cleanup-01-v4@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/ade-worktree-cleanup-01-v4@2x.png" class="help-center-img img-bordered" alt="The Worktrees and branches page filtered to Safe to delete (3), listing three acme-web branches that are merged into main and 3 behind main. Two rows are ticked, and the bar reads 2 selected with Create task, Update, and Delete.">
  </a>
  <figcaption style="text-align:center; color:#888">The Worktrees and branches sub-page, filtered to what is safe to delete.</figcaption>
</figure>

### Delete worktrees and branches

Select rows, then click **Delete**. The confirmation says what is lost:

- For worktrees, their folders are removed from disk with anything the dialog lists. **Also delete the branches** deletes each worktree's branch too.
- For local branches, commits that exist only on them are lost. The dialog marks each branch that is not merged as **not merged**. **Force delete branches that are not merged** deletes those too, and **Also delete the branches on the remote** deletes the remote branches.

<figure style="text-align:center">
  <a href="/wp-content/uploads/worktree-branch-delete-oct-2026-v2@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/worktree-branch-delete-oct-2026-v2@2x.png" class="help-center-img img-bordered" alt="The Delete 2 items? dialog for two local branches: The local branches are deleted, with Force delete branches that are not merged and Also delete the branches on the remote unticked, kepler/size-guide marked not merged, and Cancel and Delete 2 items.">
  </a>
  <figcaption style="text-align:center; color:#888">Deleting two local branches, one of them not merged.</figcaption>
</figure>

Kepler keeps any branch it cannot delete safely and says why, for example when a worktree still has it checked out. A local branch with commits that are not merged is kept too, and the result offers **Force delete** for it, which deletes the branch with those commits.

Kepler never deletes a repository's main checkout. It keeps any worktree that still has uncommitted or unpushed work, other tasks, running agent sessions, or a lock from another tool, and says why for each one. Where forcing can help, the result offers **Force delete**, which discards the listed work and ends the agent sessions running there.

### Update worktrees

To bring several worktrees and local branches up to date with their base branch at once:

1. On the Worktrees and branches sub-page, select the worktrees and branches.
2. Click **Update**. The **Update worktrees** dialog opens. Nothing changes until you confirm.
3. Under **How to update**, keep **Default** to use each repository's own setting (see [Edit a repository](#edit-a-repository)), or choose **Rebase** or **Merge** for this update.
4. Under **Push after update**, keep **Default**, or choose **Don't push**, **Push**, or **Push + Publish**. **Push** pushes only branches that already have a remote branch; **Push + Publish** also publishes the ones that do not.
5. Review the plan. Each row says how the branch will update and where it will be pushed, or **Skipped** with the reason, such as uncommitted changes or a conflict.
6. Click **Update**.

A branch with no worktree is updated in place; it is skipped if a worktree holds it or the main checkout has uncommitted changes. If Kepler prepared an update but could not apply it automatically, Kepler keeps it for you to review instead of discarding it.

When the update finishes, you can undo one row with **Roll back**, or every row with **Roll back all**. If you did not push during the update, **Push** and **Push all** push the updated branches that have an upstream. Kepler does not push a branch that moved since the update. The finished report stays in every window until you click **Dismiss**.

<figure style="text-align:center">
  <a href="/wp-content/uploads/ade-worktree-batch-update-01-v4@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/ade-worktree-batch-update-01-v4@2x.png" class="help-center-img img-bordered" alt="The Update worktrees dialog with How to update on Default and Push after update on Push + Publish. kepler/old-banner reads 3 commits behind with Rebase · Will publish to origin/kepler/old-banner, kepler/summer-teaser 3 commits behind with Rebase · Will push to origin/kepler/summer-teaser, kepler/gift-card-ui Will publish to origin/kepler/gift-card-ui, and kepler/wishlist Skipped · uncommitted changes. The footer reads 2 updates · 1 push · 2 publications beside Cancel and Update.">
  </a>
  <figcaption style="text-align:center; color:#888">The Update worktrees plan, with Push after update on Push + Publish.</figcaption>
</figure>

<figure style="text-align:center">
  <a href="/wp-content/uploads/ade-worktree-batch-update-02-v3@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/ade-worktree-batch-update-02-v3@2x.png" class="help-center-img img-bordered" alt="The finished update on the Worktrees and branches page: Update finished, 2 updated · 1 pushed, with Roll back all and Dismiss; kepler/old-banner reads Not pushed: no upstream and Updated, kepler/summer-teaser Pushed and Updated, each with Roll back.">
  </a>
  <figcaption style="text-align:center; color:#888">The finished update, with Roll back on each row.</figcaption>
</figure>

## Projects

Use **Projects** to group repositories that belong together under one name, such as a frontend and a backend you change together. A project's repositories act as a unit. The section has these controls:

| Control | What it does |
|---|---|
| A row | Opens the project's page |
| **New project** | Opens a page where you name a project, pick its repositories, and choose a **Color** or **None**. **Add from folder** adds a repository without leaving the page |

A long list of repositories gets a **Filter repos** field. To create the project, give it a name and click **Create**. After that, its page has no **Save** button: its name and each repository you select or clear save as you change them. A folder's page saves its name and description the same way.

To delete a project, click **Delete project** on its page. Its repositories stay in your repository list.

***

---
