---
title: Set Up Every New Agent Worktree Automatically in Kepler
description: In Kepler, copy .env files into each new agent worktree with .worktreeinclude and run installs on worktree creation, for Claude Code, Codex, and more.
post_date: "2026-11-17 20:12:38"
post_excerpt: "In Kepler, copy .env files into each new agent worktree with .worktreeinclude and run installs on worktree creation, for Claude Code, Codex, and more."
product: Kepler
feature: Worktree Setup
content_type: how-to
audience: developer
plan_required: all
os_support: [Windows, macOS, Linux]
git_hosts: [generic]
integrations: [claude-code, codex-cli, copilot-cli, cursor, auggie, opencode, grok, pi, antigravity]
hosted_variant: both
status: GA
last_verified: 2026-12
llms_include: true
tags: [worktrees, worktree-setup, worktreeinclude, env-files, dependencies, install, setup-commands, run-on-worktree-creation, parallel-agents, coding-agents, ports, databases, automation]
taxonomy:
  category: kepler
custom_fields:
    nav_category: "kepler-agent-workflows"
    nav_label: "Set Up Agent Worktrees Automatically"
    nav_order: 30
    nav_parent: "kepler-agent-workflows"
    page_type: "content"
    card_icon: "folder-cog"
    card_color: "red"
    card_description: "Copy .env files and run installs in every new agent worktree"
    rank_math_description: "In Kepler, copy .env files into each new agent worktree with .worktreeinclude and run installs on worktree creation, for Claude Code, Codex, and more."
---
<kbd>Last updated: December 2026</kbd>

Kepler by GitKraken repeats your worktree setup every time it creates a worktree for an agent. You set it up once per repository: a `.worktreeinclude` file copies Git-ignored files such as `.env` into each new worktree, and repository commands set to **Run on worktree creation** install dependencies in the background, for Claude Code, Codex, or any other agent.

## Requirements and limits

- Scope: Preparing every new worktree that Kepler creates for a task: ignored files, dependency installs, and per-worktree settings such as a port or a database name
- Prerequisite: The repository is added to Kepler, in **Settings → Repositories**
- Limits: Kepler copies only files that Git ignores in the new worktree, and never overwrites a file that is already there
- Limits: Setup commands run one at a time, in list order. If one fails, Kepler skips the rest. Each command has a 10-minute timeout
- Limits: A worktree separates files only. Ports, databases, and caches stay shared unless your setup gives each worktree its own
- Limits: Worktrees that Claude Code makes for its subagents join the task, but commands set to **Run on worktree creation** do not run in them

***

## Quick Start

1. At the root of your repository, create a file named `.worktreeinclude` and list the Git-ignored files each worktree needs, such as `.env`, in `.gitignore` syntax.
2. In Kepler, open **Settings → Repositories** and open the repository's page.
3. Under **Commands**, click **Add command**. Name it, such as *Install deps*, and enter the install command, such as `pnpm install`.
4. Select **Run on worktree creation** and click **Add command** to save it.
5. Start a task with Claude Code or Codex. Kepler creates the worktree, copies the files from `.worktreeinclude`, and runs your setup commands in it.

***

## How to copy .env and other ignored files into each worktree

A new worktree is a clean checkout. It has none of the Git-ignored files in your own checkout, such as `.env`, local config files, or certificates.

To copy them into every new worktree:

1. Create a file named `.worktreeinclude` at the root of the repository.
2. List the files and folders to copy, in the same format as `.gitignore`.

For example:

```text
.env
.env.development
config/local.json
certs/
```

When Kepler creates a worktree, it copies the matching files from your checkout into it, before any setup command runs and before the agent receives your prompt.

Kepler copies a file only when Git also ignores it in the new worktree, so an agent cannot commit a copied secret by mistake. Kepler never overwrites a file that is already in the worktree. You can commit `.worktreeinclude`, so teammates who use Kepler get the same list. See [Copy ignored files into new worktrees](/kepler/settings-repositories#copy-ignored-files-into-new-worktrees).

***

## How to install dependencies in each new worktree

A new worktree has no `node_modules`, virtual environment, or build output. Save the setup steps once as repository commands:

1. Open **Settings → Repositories** and open the repository's page.
2. Under **Commands**, click **Add command**.
3. Enter a name, such as *Install deps*, and the command, such as `pnpm install`.
4. Select **Run on worktree creation**.
5. Click **Add command**, or press **Ctrl/⌘ + Enter**. The command shows a **Runs on creation** chip.

Add one command for each step, and drag the rows into the order they need to run. Each time Kepler creates a worktree for the repository, it runs these commands one at a time, in list order, in the new worktree's folder.

The task's agent starts once these commands finish, so its first build has its dependencies. While it waits, the task reads **Once your worktree’s setup commands finish.** Commands you run later from **Run** do not hold the agent back. If a command fails, the agent starts anyway. Kepler shows **Worktree setup failed** with the command's name and its error, and skips the commands after it. The worktree stays. To fix it:

1. Correct the command.
2. In the task's context panel, right-click the worktree.
3. Point to **Run** and choose the command.

On Windows, a command you choose from **Run** runs in a PowerShell terminal. Setup commands run in Command Prompt.

<figure style="text-align:center">
  <a href="/wp-content/uploads/repo-commands-oct-2026-v4@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/repo-commands-oct-2026-v4@2x.png" class="help-center-img img-bordered" alt="The Commands section of the Edit repo page for acme-web: Add command, Install deps (pnpm install) with the Runs on creation chip, and Dev server open for editing with its name, Run on worktree creation unticked, the command pnpm dev with Variables, Agents can start this without asking ticked, and Cancel and Save. Below them, a note says commands run in the worktree folder with your login shell and their order sets the Run menu order.">
  </a>
  <figcaption style="text-align:center; color:#888">A repository's Commands, with Install deps set to run on creation.</figcaption>
</figure>

**Which shell runs the commands.** On macOS and Linux, each command runs through your login shell, so tools set up in your shell profile, such as `nvm`, are available. On Windows, each command runs in Command Prompt (`cmd.exe`). Write the command for the shell of the computer, or of the remote environment, where the worktree is created.

**Variables.** A command's **Variables** menu inserts `<WORKTREE_PATH>` (the new worktree's folder), `<REPOSITORY_PATH>` (your main repository folder), `<REPOSITORY_NAME>` and `<SOURCE_PATH>`. Kepler fills them in when the command runs. See [Per-repository commands](/kepler/settings-repositories#per-repository-commands).

***

## How to give each worktree its own port or database

Worktrees separate files, and nothing else. When agents in 2 worktrees start the same dev server on the same port, the second server can fail to start. When they point at the same database, they read and write the same data.

To keep them apart, add a setup command that writes per-worktree settings into a Git-ignored file in the new worktree, such as `.env.local`. Your app then reads its port and database name from that file.

This command works in both shells. It runs Node.js, picks a port between 3000 and 3999, and names the database after the worktree's folder:

```bash
node -e "const p=require('path');require('fs').appendFileSync('.env.local','PORT='+(3000+Math.floor(Math.random()*1000))+'\nDATABASE_NAME=app_'+p.basename(process.cwd())+'\n')"
```

Make sure `.env.local` is in `.gitignore`. Then add a later command that creates the database, using your own tool, such as `pnpm db:create`.

> **Tip:** A random port can still match a port another worktree picked. If your dev server can choose a free port by itself, prefer that.

***

## Example setup to copy

This setup prepares a Node.js repository for parallel agents. Adjust the file names and commands to your project.

`.worktreeinclude` at the repository's root:

```text
.env
config/local.json
```

Commands in **Settings → Repositories**, each with **Run on worktree creation** selected, in this order:

| Name | Command |
|---|---|
| Install deps | `pnpm install` |
| Worktree settings | `node -e "const p=require('path');require('fs').appendFileSync('.env.local','PORT='+(3000+Math.floor(Math.random()*1000))+'\nDATABASE_NAME=app_'+p.basename(process.cwd())+'\n')"` |
| Create database | `pnpm db:create` |

For a command such as `pnpm dev` that you want to run by hand, leave **Run on worktree creation** cleared. Run it from the worktree's **Run** menu when you need it.

***

## What a worktree does not separate

A worktree gives each task its own copy of the repository's files. Tasks still share everything outside the worktree's folder:

| Shared | What happens | What to do |
|---|---|---|
| **Ports** | Two dev servers on the same port collide | Write a port per worktree in a setup command |
| **Databases and other local services** | Agents read and write the same data | Write a database name per worktree, and create it in a setup command |
| **Caches and files outside the repository** | A global package cache or a file in your home folder is the same for every worktree | Keep per-task files inside the repository, in Git-ignored paths |

See [What a worktree does not separate](/kepler/tasks-and-resources#what-a-worktree-does-not-separate).

***

## Common questions

Short answers about setting up agent worktrees automatically in Kepler.

### How do I copy my .env file into every new worktree?

List `.env` in a `.worktreeinclude` file at the repository's root. Kepler copies it from your checkout into each new worktree before the agent receives your prompt. Kepler copies it only while Git ignores it.

### Can Kepler run npm install or pnpm install when it creates a worktree?

Yes. Add the install as a repository command in **Settings → Repositories**, and select **Run on worktree creation**.

### Does the agent wait for the install to finish?

Yes. When a task starts its agent in a new worktree, the agent waits until the **Run on worktree creation** commands finish, in Chat and in Terminal sessions. A session another agent starts in that worktree waits the same way. If a command fails, the agent still starts. The files from `.worktreeinclude` are in place before the agent receives your prompt.

### What happens when a setup command fails?

Kepler shows **Worktree setup failed** with the command and its error, and skips the commands after it. The worktree stays. Fix the command, then run it again from the worktree's **Run** menu. On Windows, that runs it in PowerShell.

### Does this work for Claude Code, Codex, and other agents?

Yes. The setup belongs to the repository, so it runs for every new worktree, whichever agent the task uses. The one exception is a worktree that Claude Code makes for a subagent, where setup commands do not run.

### Does this work on Windows?

Yes. On Windows, setup commands run in Command Prompt, so write them for `cmd.exe`, or use a command that works in both shells, such as the `node -e` example above.

***

## Related pages

- [Tasks and Resources: Make a new worktree ready to build](/kepler/tasks-and-resources#make-a-new-worktree-ready-to-build)
- [Settings: Per-repository commands](/kepler/settings-repositories#per-repository-commands)
- [Settings: Copy ignored files into new worktrees](/kepler/settings-repositories#copy-ignored-files-into-new-worktrees)
- [Run Multiple Coding Agents in Parallel on Windows](/kepler/kepler-run-coding-agents-in-parallel-on-windows)
- [Kepler Quick Answers: Running Coding Agents](/kepler/quick-answers)
