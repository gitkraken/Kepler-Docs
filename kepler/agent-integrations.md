---
title: Agent Integrations in Kepler
description: "Kepler supports 9 coding agents, including Claude Code, Codex, GitHub Copilot, and Cursor, and you can add your own as a custom agent."
post_date: "2026-06-09 17:11:32"
post_excerpt: "Kepler supports 9 coding agents, including Claude Code, Codex, GitHub Copilot, and Cursor, and you can add your own as a custom agent."
product: Kepler
feature: Agent Integrations
content_type: how-to
audience: developer
plan_required: all
os_support: [Windows, macOS, Linux]
git_hosts: [generic]
integrations: [claude-code, codex-cli, copilot-cli, cursor, auggie, opencode, grok, pi, antigravity]
hosted_variant: both
status: preview
last_verified: 2026-12
llms_include: true
tags: [agent-integrations, claude-code, codex, copilot, cursor, auggie, opencode, grok, pi, antigravity, acp, terminal, custom-agents, setup, settings, mcp-servers]
taxonomy:
  category: kepler
custom_fields:
    nav_category: "kepler-integrations"
    nav_label: "Agent Integrations"
    nav_order: 10
    nav_parent: "kepler-integrations"
    page_type: "content"
    card_icon: "robot"
    card_color: "green"
    card_description: "Connect Claude Code, Codex, GitHub Copilot, Cursor, Auggie and more, or add a custom agent"
    rank_math_description: "Kepler supports 9 coding agents, including Claude Code, Codex, GitHub Copilot, and Cursor, and you can add your own as a custom agent."
---
<kbd>Last updated: December 2026</kbd>

Use **Settings → Agents** to install the coding agents you already use, sign in to them, and choose how they run in Kepler by GitKraken. You sign in with your own agent account, and Kepler adds no markup on the agents you bring.

Kepler supports 9 agents. You can also add any other agent that speaks the Agent Client Protocol (ACP), or whose command-line interface you want to run inside a task.

<figure style="text-align:center">
  <a href="/wp-content/uploads/agent-settings-oct-2026-v7@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/agent-settings-oct-2026-v7@2x.png" class="help-center-img img-bordered" alt="Your agents in Settings › Agents, with Update all and Rescan beside the heading and one row per agent: Claude Code (marked Default), Codex, GitHub Copilot, Auggie and Grok Build with 1 account and Add account; OpenCode, Antigravity and Cursor Not signed in with Sign in; and Pi. Each row shows the agent's version, an Enabled switch that is on and a chevron, and the line below the list says to open an agent for its accounts, how its sessions start and where its program lives.">
  </a>
  <figcaption style="text-align:center; color:#888">Your agents in Settings → Agents, one row per agent.</figcaption>
</figure>

***

## Supported agents

Each agent has a row under **Settings → Agents → Your agents**. Click a row to open the agent's own page:

| Agent | Name in Settings | How Kepler runs it | Run modes | Multiple accounts |
|---|---|---|---|---|
| **Claude Code** | Claude Code | Your installed `claude` CLI | Chat or Terminal | Yes |
| **Codex** | Codex | Your installed `codex` CLI | Chat or Terminal | Yes |
| **GitHub Copilot** | GitHub Copilot | Your installed `copilot` CLI | Chat or Terminal | Yes |
| **OpenCode** | OpenCode | Your installed `opencode` CLI, v2 | Chat or Terminal | No |
| **Pi** | Pi | Your installed `pi` CLI, in its own terminal interface | Terminal only | No |
| **Auggie** | Auggie | Your installed `auggie` CLI | Chat or Terminal | Yes |
| **Google Antigravity** | Antigravity | Your installed `agy` CLI | Chat or Terminal | No |
| **Cursor** | Cursor | Your installed `cursor-agent` CLI | Chat or Terminal | No |
| **Grok Build** | Grok Build | Your installed `grok` CLI | Chat or Terminal | Yes |

**Auggie** is Augment's coding agent. Like Claude Code and Codex, it reports plan usage back to Kepler, but only as a credit balance rather than usage windows. Google Antigravity reports a percentage used for the 5-hour and weekly limits of every model group, with Antigravity CLI 1.1.11 or newer. Grok Build reports its plan's usage too. To learn about the plan usage meter, see [Usage indicators](/kepler/kepler-agent-accounts#usage-indicators).

Kepler asks each agent's provider for plan usage, through the agent's own sign-in. If an account row on the agent's page shows **Turn on usage checks**, click it to turn these checks back on.

**Grok Build** is xAI's coding agent. Grok Build 2.x signs in with a Cursor account or an xAI account, through your browser.

**A Cursor CLI that now runs Grok Build counts as Grok Build.** If your `cursor-agent` has been switched to Grok Build, Cursor leaves the agent pickers, and its row in **Settings → Agents** reads **Runs as Grok Build** with the command to switch back. Saved defaults and Actions that name Cursor start Grok Build, and an existing Cursor session offers **Continue in Grok Build**.

**Google Antigravity runs the `agy` CLI in both modes.** Chat needs Antigravity CLI 1.5.0 or newer. With an older CLI, Kepler asks you to update it in **Settings → Agents**.

**Pi is terminal-only.** Kepler runs Pi's own interface in a terminal inside the task. Kepler does not check Pi's sign-in. Pi uses its own sign-in (`/login`, or the provider API-key environment variables it reads directly).

With Pi 1.x, a session gets the task's context and Kepler's workspace tools, and your own Pi configuration stays as it was. With other Pi versions, Kepler pastes the task's context into the session instead. A Pi session resumes where it left off.

**OpenCode needs version 2.** Kepler does not start a session on an OpenCode 1 binary. A conversation you started under OpenCode 1 resumes in OpenCode 2.

**Auggie 1.2.1 and the older 0.36 and 0.37 builds both run in Kepler.** A conversation continues only on the Auggie generation that started it. To continue a conversation from 0.36 or 0.37, which Kepler marks **Auggie legacy**, select an Auggie 0.37.0 program under **Which Auggie Kepler runs** on Auggie's page.

**Kepler's tools in Terminal mode.** If a **Terminal** session's status bar shows a crossed-out wrench (**No Kepler tools**) and its tip points to **Continue in Chat**, choose **Continue in Chat** from the session menu to give the agent Kepler's workspace tools. These agents get them in Terminal mode too, without any change to your own config:

- Claude Code
- Codex
- GitHub Copilot
- Auggie
- Pi 1.x
- OpenCode 2.1.1 or newer
- Google Antigravity 1.5.3 or newer

**Claude Code's background worker.** Claude Code can move a conversation out of its terminal to its background worker, which keeps the conversation running there. If you move a Claude Code **Terminal** session's conversation there, the session shows **Kepler tools offline**. The agent has no Kepler tools while the conversation runs there. To bring them back, restart the session with **Restart agent**. See [When a session drops](/kepler/agent-sessions#when-a-session-drops).

**Waking an idle Terminal session.** When a new report reaches an idle Claude Code, Codex, GitHub Copilot, OpenCode, Pi, or Auggie session in Terminal mode, Kepler wakes it to read the report. Kepler does not wake a session whose status bar shows the crossed-out wrench (**No Kepler tools**). To wake a session, Kepler can type a one-line note into the agent's input, but only when the input is empty. To turn this off, clear **Type a note to wake idle terminal agents for new reports** in **Settings → Agents → Idle agents**. Claude Code, Pi, and OpenCode wake on their own either way.

**Folder trust.** In a repository, worktree, or folder you marked **Trusted** in Kepler, these sessions skip the CLI's own trust question:

- In Terminal mode: Claude Code, Codex, Cursor, Grok Build, Pi, and Google Antigravity
- In Chat: Claude Code and Grok Build

A worktree also inherits the trust you already gave its repository. See [Trust a repository](/kepler/settings-repositories#trust-a-repository).

To choose between **Chat** and **Terminal** for an agent, see [Run modes](#run-modes).

These 2 agents need a recent build to run in **Chat**:

| Agent | Minimum |
|---|---|
| **GitHub Copilot** | CLI v1.0 or newer |
| **Cursor CLI** | A build from early 2026 or newer |

Kepler checks the build before it starts a session, and tells you to update if it is too old.

***

## Install an agent

When an agent is not installed, its row in **Settings → Agents** offers **Install**, which opens **Set up *agent***. Pick an install method, and Kepler runs the install command for you and shows its output. **Cancel** stops an install in progress. Once the install finishes, Kepler opens **Sign in to *agent*** if the agent needs a sign-in. Installs and updates run one at a time.

The install methods depend on the operating system of the machine you are on:

| Agent | macOS | Linux | Windows |
|---|---|---|---|
| **Claude Code** | Native installer, Homebrew, npm (global) | Native installer, Homebrew, npm (global) | Native installer, winget, npm (global) |
| **Codex** | Standalone installer, Homebrew, npm (global) | Standalone installer, npm (global) | Standalone installer, npm (global) |
| **GitHub Copilot** | Native installer, Homebrew, npm (global) | Native installer, Homebrew, npm (global) | winget, npm (global) |
| **Cursor CLI** | Native installer, Homebrew | Native installer | Native installer |
| **Auggie** | npm (global) | npm (global) | npm (global) |
| **OpenCode** | Native installer, Homebrew, npm (global) | Native installer, Homebrew, npm (global), pacman | npm (global) |
| **Grok Build** | Native installer | Native installer | Native installer |
| **Pi** | Native installer, npm (global) | Native installer, npm (global) | Native installer, npm (global) |
| **Google Antigravity** | Native installer | Native installer | Native installer |

Every OpenCode method installs OpenCode 2.

The dialog marks Claude Code's **npm (global)** method *Deprecated by Anthropic*.

Kepler offers a method only when the tool it runs is installed. For example, the Homebrew method needs Homebrew. A method that needs Node.js says so when Node.js is missing. If none of an agent's methods can run, Kepler says so and points you to the custom binary path instead.

**Kepler can run the copy that came with a desktop app.** When an agent's command-line tool is not installed but the vendor's desktop app is, such as Claude, ChatGPT, GitHub Copilot, or OpenCode Desktop, Kepler runs the app's copy of the agent. The agent's page marks it **Desktop app**, and that copy updates only when the app does. To get a copy that updates itself, click **Install CLI** on the agent's page. Kepler then runs the standalone CLI instead. If the desktop app keeps its sign-in to itself, sign in to the agent once in Kepler.

<figure style="text-align:center">
  <a href="/wp-content/uploads/agent-desktop-copy-nov-2026-v2@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/agent-desktop-copy-nov-2026-v2@2x.png" class="help-center-img img-bordered" alt="Claude Code's page in Settings › Agents running the Claude desktop app's copy: version 2.1.145 with a Desktop app badge, and Install CLI with its tooltip, Install the standalone CLI, which updates itself. Kepler then runs it instead of the desktop app's copy.">
  </a>
  <figcaption style="text-align:center; color:#888">Claude Code running from the Claude desktop app, with Install CLI.</figcaption>
</figure>

If you already installed the agent somewhere Kepler did not find it, tell Kepler where it is from the same dialog:

1. Under **Already installed?**, type the program's full path in the **Full path to *agent*** field, or click **Browse…** to pick it.
2. Click **Use this**, or press **Enter**.

Kepler saves the path under **Which *agent* Kepler runs** if the agent runs from it. If it does not, Kepler keeps the path you had before.

<figure style="text-align:center">
  <a href="/wp-content/uploads/agent-setup-dialog-nov-2026-v3@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/agent-setup-dialog-nov-2026-v3@2x.png" class="help-center-img img-bordered" alt="The Set up Claude Code dialog: under Install, the Native installer, Homebrew, and npm (global) methods, npm marked Deprecated by Anthropic, then Already installed? with a Full path to Claude Code field, Browse… and Use this.">
  </a>
  <figcaption style="text-align:center; color:#888">The Set up dialog, with its install methods and the Already installed? path field.</figcaption>
</figure>

The install output pane stays open after the install finishes. Read it before you dismiss it: errors such as a permissions failure appear only there.

***

## Binary detection

Kepler finds each agent's binary the way your shell does: the first match on your `PATH`, the same one `which` reports. It also finds an agent installed by nvm or Homebrew, even when you did not launch Kepler from a terminal. After you change your shell's startup files, click **Restart agent** or **Rescan**, and the agent picks up the change without a Kepler restart.

Each agent's page in **Settings → Agents** shows what Kepler resolved. Its version and **Install** sit beside the agent's name, and the program and its data folder have their own fields:

| Control | What it does |
|---|---|
| Version | The installed version, or **Not installed** |
| **Install** | Runs one of the install methods above. Shown when the agent is not installed |
| **Which *agent* Kepler runs** | The resolved absolute path, or **Not found**, with where it came from (**PATH**, **Shell**, **Common**, or **Desktop app**) and its version |
| **Rescan** | Re-detects this agent's binary. Use it after installing or removing one outside Kepler |
| **Custom path…** | Pins an absolute path of your own, which must be a file |
| **Clear custom** | Drops the pinned path and goes back to automatic resolution. Shown only while a custom path is set |
| **Installed versions** | A picker listing every install Kepler found, with an **Auto** row. Appears only when Kepler finds more than one |
| **Where *agent* keeps its data** | Overrides the agent's own data and config folder. Leave it empty for the agent's usual folder |
| The on/off switch | Whether Kepler offers this agent when you start a session. Also on the agent's row |

If Kepler cannot read an installed agent's version, its row shows a **Version unknown** badge, and features that depend on the version stay off, such as sending a new session's first message automatically. To fix it, reinstall or update the agent.

When an installed version has a known problem, the agent's page shows a warning under its name that says what to do. For example:

| Agent | What the warning tells you |
|---|---|
| **OpenCode** | OpenCode 1 is not supported, and its sessions do not start. Install OpenCode 2, or pick an OpenCode 2 binary |
| **Auggie** | **Auggie integration is unverified**: Kepler could not verify the selected build. Click **Rescan** or select a verified installation before you rely on MCP tools in Chat |
| **Codex** | This version can show approval prompts that need no answer. Update Codex to 0.163.0 or newer |

<figure style="text-align:center">
  <a href="/wp-content/uploads/agent-version-advisory-oct-2026-v3@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/agent-version-advisory-oct-2026-v3@2x.png" class="help-center-img img-bordered" alt="Codex's page in Settings › Agents, under the Agents › Codex breadcrumb: the title line with version 0.150.1, Update and the Enabled switch, then a warning note, Codex 0.150.1 can show approval prompts that need no answer, advising to update Codex to 0.163.0 or newer. Below the note is the New sessions start in row, set to Chat with Terminal beside it.">
  </a>
  <figcaption style="text-align:center; color:#888">A version warning on Codex's page.</figcaption>
</figure>

If a custom path later disappears, such as after an auto-update removes an old version, Kepler finds the agent itself again instead of reporting it missing.

Beside the **Your agents** heading in **Settings → Agents**, **Rescan** re-detects every agent at once, and **Update all** runs each installed agent's own updater. A row shows **Update available** when a newer version of that agent is out.

<figure style="text-align:center">
  <a href="/wp-content/uploads/agent-maintenance-oct-2026-v4@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/agent-maintenance-oct-2026-v4@2x.png" class="help-center-img img-bordered" alt="Update all and Rescan beside the Your agents heading in Settings › Agents, above the first row of the list: Claude Code 2.1.145, marked Default, with 1 account, Add account, its Enabled switch and a chevron.">
  </a>
  <figcaption style="text-align:center; color:#888">Update all and Rescan, above the list of agents.</figcaption>
</figure>

***

## Sign in to an agent

An installed agent shows **Sign in** until it has a credential, and **Sign out** once it does. **Sign in** opens a modal listing the methods that agent supports on this machine, plus any methods Kepler provides itself. If the agent refuses a credential, the account shows **Sign in** again, and the modal shows the agent's reason:

| Agent | How you sign in |
|---|---|
| **Claude Code** | Browser sign-in. Kepler runs the sign-in for you and your browser opens; you paste a code back only if the browser callback cannot reach Kepler. **More sign-in options** adds **Amazon Bedrock**, **Google Vertex AI**, **Microsoft Foundry**, and **LLM gateway** |
| **Codex** | Sign in with a ChatGPT account through your browser, or enter an API key. On a remote, **ChatGPT (device code)** |
| **GitHub Copilot** | **Sign in with GitHub**: open `github.com/login/device` and enter the one-time code Kepler shows |
| **Cursor CLI** | Cursor's own browser sign-in, driven from the modal, or **Paste an API key** from the Cursor dashboard. On a remote, only the API key works |
| **Auggie** | **Sign in with browser**, or **Paste session token** |
| **OpenCode** | **OpenCode account (Go or Console)**: sign in through your browser with a one-time code. OpenCode also resolves providers from its own config file and provider environment variables |
| **Grok Build** | Browser sign-in with a Cursor or xAI account. On a remote, **Sign in with Cursor** or **Sign in with Grok** |
| **Google Antigravity** | **Sign in in Terminal**: sign in, type `/exit` in the terminal, then confirm in the modal. The modal also lists the Google sign-in methods the CLI offers |
| **Pi** | Nothing to do in Kepler. Sign in inside the CLI itself, or set the provider environment variables it reads |

### Claude Code through a cloud provider or gateway

To run Claude Code through your cloud provider rather than a Claude account, click **More sign-in options** in the **Sign in to Claude Code** modal and pick a method:

| Method | What you enter |
|---|---|
| **Amazon Bedrock** | A Bedrock API key (`AWS_BEARER_TOKEN_BEDROCK`) and the AWS region (`AWS_REGION`) |
| **Google Vertex AI** | The project (`ANTHROPIC_VERTEX_PROJECT_ID`) and region (`CLOUD_ML_REGION`), and optionally a credentials file (`GOOGLE_APPLICATION_CREDENTIALS`). Leave the file empty to use application default credentials |
| **Microsoft Foundry** | The resource name only (`ANTHROPIC_FOUNDRY_RESOURCE`), and optionally an API key and your Opus, Sonnet, and Haiku deployment names. Without a key, it signs in with Microsoft Entra ID credentials on this machine |
| **LLM gateway** | The gateway's URL (`ANTHROPIC_BASE_URL`) and the token it issues (`ANTHROPIC_AUTH_TOKEN`), plus any other `NAME=value` variables your gateway needs |

<figure style="text-align:center">
  <a href="/wp-content/uploads/claude-provider-signin-oct-2026-v2@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/claude-provider-signin-oct-2026-v2@2x.png" class="help-center-img img-bordered" alt="The Sign in to Claude Code dialog with More sign-in options expanded: Sign in with Claude.ai and Sign in with token (advanced), then Amazon Bedrock, Google Vertex AI, Microsoft Foundry and LLM gateway, each with a line on how it runs Claude.">
  </a>
  <figcaption style="text-align:center; color:#888">Claude Code's sign-in methods, with More sign-in options expanded.</figcaption>
</figure>

The account then reads as the provider and its region, project, or resource, or as the gateway's host. Kepler shows no plan usage for it, because the plan belongs to your cloud provider. Saving one method clears the values stored for the others, and **Sign out** clears the provider. You can set a gateway's extra variables only on the computer running Kepler, not from a paired device.

### OpenCode account

**OpenCode account (Go or Console)** signs OpenCode in to your OpenCode account:

1. Click **Sign in** on OpenCode's row and pick **OpenCode account (Go or Console)**.
2. Click **Open sign-in in browser** and enter the **One-time code** the modal shows.
3. Choose the workspace with your Go subscription.
4. Select a Go model to use your plan.

OpenCode's row then shows it as signed in.

<figure style="text-align:center">
  <a href="/wp-content/uploads/opencode-account-signin-oct-2026-v2@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/opencode-account-signin-oct-2026-v2@2x.png" class="help-center-img img-bordered" alt="The Sign in to OpenCode dialog on the OpenCode account flow: Sign in to your OpenCode account in your browser, choosing the workspace with your Go subscription, then Open sign-in in browser, a One-time code box with KPLR-2468 and Copy code, Waiting for you to finish in the browser, and Back.">
  </a>
  <figcaption style="text-align:center; color:#888">Signing OpenCode in to an OpenCode account with a one-time code.</figcaption>
</figure>

### Browser sign-in, including on a remote

**Claude Code** and **Codex** both sign in through your browser, and neither needs a terminal to do it.

This also works on a [remote environment](/kepler/remote-environments):

- **Claude Code** on a remote offers **Sign in with Claude.ai**, which opens Claude's sign-in in your *local* browser and takes the code you paste back. Kepler saves the credential on the remote machine. **Sign in with token (advanced)** is for an account that cannot finish a browser sign-in.
- **Codex** on a remote offers **ChatGPT (device code)**. Kepler shows the sign-in link and a **One-time code**, and the credential is saved on the remote machine. Some ChatGPT workspaces turn device sign-in off, and Kepler then points you to the alternatives.
- **Cursor CLI** on a remote offers only **Paste an API key**, because its browser sign-in cannot complete there.
- **Grok Build** on a remote offers **Sign in with Cursor** and **Sign in with Grok**. Kepler shows the sign-in link to open in your browser.

Wherever Kepler opens a browser sign-in for Claude Code, Codex, or Antigravity, **Open sign-in in browser** appears beside a read-only **Sign-in link** field with **Copy link**. To open the link in another browser or profile, copy it.

When a sign-in runs in a terminal on a remote and the browser page does not load after you sign in, paste that page's address into the box under the terminal and click **Send**. Kepler opens the address on the remote machine, if the sign-in printed it. You then finish in the terminal.

**Import local Codex login** is the other remote route, in the desktop app: it copies this machine's `~/.codex/auth.json` to the remote target, and asks you to confirm on this machine before it reads the file. The import copies a credential: anyone with access to that remote machine can send Codex requests on your account until you sign out.

A Codex API key that you enter in the modal works both locally and on a remote. **Sign out** on Codex signs the CLI itself out, and Kepler follows a sign-in you do in the Codex CLI outside Kepler.

### Auggie's sign-in methods

Auggie supports 2 sign-in methods:

| Method | What it does | Where it works |
|---|---|---|
| **Sign in with browser** | Runs Auggie's sign-in and finishes it in your browser | Local, and over SSH: the remote variant opens the page in your local browser and takes a pasted JSON response |
| **Paste session token** | You paste the JSON from `auggie token print` into Kepler. Kepler stores it and supplies it on every session | Anywhere, including CI-style setups with no browser |

If you run Auggie's browser sign-in on this machine yourself, Kepler detects it and you can skip the token paste.

### Multiple accounts of one agent

**Claude Code**, **Codex**, **GitHub Copilot**, **Auggie**, and **Grok Build** support more than one signed-in account. To add one, click **Add account** on the agent's row in **Settings → Agents**, or under **Accounts** on the agent's page. Each account keeps its own credentials. Claude Code, Codex, and GitHub Copilot accounts can share their conversation history with the CLI, and a Copilot account shares it by default.

To give each added account its own color, pick one from the swatch at the left of its row. Kepler tints the agent icon with that color on session tabs, the task's context panel, and the terminal status bar, so you can tell sessions on different accounts apart. The default account stays uncolored.

For **Auggie**, you can only add a second account with **Paste session token**. Its browser sign-in would sign the second account in as the first.

***

## Run modes

Every agent except Pi runs in 2 modes. To pick the mode new sessions start in for every agent, set **New sessions start in** under **Settings → Agents → Defaults**. To give one agent its own mode, click its row and set **New sessions start in** on its page:

| Mode | What you get |
|---|---|
| **Chat** | Kepler shows the conversation itself, with replies, diffs, and plans you can read, review, and search. This is the default |
| **Terminal** | The agent's own command-line app, with its commands, shortcuts, and settings, in a terminal inside the task |

To start one session in the other mode without changing the default, use the Chat and Terminal switch at the composer's input before you send the first message. An agent that offers only one mode shows no switch at all. See [Agent Sessions](/kepler/agent-sessions#how-a-session-runs).

Chat sessions show up as Kepler in places such as your Anthropic dashboard.

### Detecting sessions started outside Kepler

**Settings → General → Sessions outside Kepler → Show them in Kepler** is a separate setting that applies to all agents, and it is **on by default**. It installs GitKraken hooks so sessions you start in your own terminal show up in Kepler. It covers every agent Kepler can track that way: **Claude Code**, **Codex**, **Cursor**, **GitHub Copilot**, **OpenCode**, **Auggie**, **Grok Build**, **Pi**, and **Google Antigravity**. See [Sessions Started Outside Kepler](/kepler/kepler-external-sessions).

Kepler also follows its own **Terminal** sessions this way. If a running Terminal session stops reporting to Kepler, Kepler warns that **Agent sessions aren't reporting to Kepler**. Click **Repair**, then restart any session that still does not report. To repair sessions running on another computer, use Kepler on that computer.

### Programs that report their own status

Some terminal programs report their own status to Kepler. When an agent's terminal program does this, Kepler shows the session as working, blocked, or done from what the program reports. See [Agent Sessions](/kepler/agent-sessions#whats-different-in-terminal).

***

## Your default agent

**New sessions start with**, in **Settings → Agents → Defaults**, sets the agent, account, model, mode, and options a new session starts with. You pick them in the same **Agent settings** pill as the composer, and you can start from an [agent preset](/kepler/settings-agents#agent-presets). **Start each session on the agent you used last** is on by default: your first session uses the pill's agent, and each later one starts on your last pick. To always start on the pill's agent, clear it. See [Defaults](/kepler/settings-agents#defaults).

Kepler saves agent options **per account**. Picking a different account of the same agent brings up that account's own saved model and options, so a larger model you chose on your work account does not carry over to your personal one.

Only agents that are installed and switched on appear in the picker. If your saved default is no longer installed, Kepler says so and asks you to pick another.

An Action can override all of this. See [Actions](/kepler/actions) for how an Action pins a provider, account, model, mode, and options together, and which choice wins when they disagree.

***

## Custom agents

If your agent is not one of the 9 supported agents, you can add it by its command. To add one, open **Settings → Agents → Custom agents**, click **New custom agent**, and fill in these fields:

| Field | What it holds |
|---|---|
| **Name** | What the agent is called in Kepler's pickers |
| **Runs in** | **Chat** (Kepler's chat, for a program that speaks ACP) or **Terminal** (the command's own app, in a terminal) |
| **Command** | The binary to run: an absolute path, or a name Kepler resolves on your `PATH` |
| **Args (one per line)** | Arguments for the command. For a Chat agent, the arguments that put it into ACP mode, for example `--acp` |
| **Environment variables (KEY=value, one per line)** | Variables merged into the agent's environment on every session |

Kepler treats environment values as secrets: it encrypts them at rest and hides them after you save. When you edit a custom agent, leaving a value empty (`KEY=`) keeps the stored secret, and typing a new value replaces it.

Custom agents appear alongside the built-in agents everywhere you can choose an agent. A custom agent that runs in **Terminal** works the same way as a built-in one, with one difference: after a restart or reboot, Kepler can resume it only if its program tells Kepler how to relaunch it. Otherwise the ended session offers **Start again**, which opens a new conversation.

***

## MCP servers

Kepler lists the MCP servers each agent loads. You can add, remove, sign in to, and turn off servers or single tools, for one session from the composer's **Agent settings** pill, per repository, or as defaults in **Settings → Agent tools → MCP servers**. See [MCP Servers](/kepler/mcp-servers).

***

## Sessions

After you connect an agent, you run it in a **session** inside a task. To learn how to start and resume sessions, queue prompts, and review what the agent produced, see [Agent Sessions](/kepler/agent-sessions).

A task holds resources and does not require a worktree, or even a repository. See [Tasks and Resources](/kepler/tasks-and-resources).

To follow conversations you started outside Kepler, see [Sessions started outside Kepler](/kepler/kepler-external-sessions).

---
