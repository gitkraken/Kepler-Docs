---
title: MCP Servers in Kepler
description: "See and control the MCP servers each coding agent loads in Kepler, for one session, for one repository, or as a default for every repository."
post_date: "2026-10-08 17:52:21"
post_excerpt: "See and control the MCP servers each coding agent loads in Kepler, for one session, for one repository, or as a default for every repository."
product: Kepler
feature: MCP Servers
content_type: how-to
audience: developer
plan_required: all
os_support: [Windows, macOS, Linux]
git_hosts: [generic]
integrations: [claude-code, codex-cli, copilot-cli, cursor, opencode, auggie, grok]
hosted_variant: both
status: preview
last_verified: 2026-12
llms_include: true
tags: [mcp, mcp-servers, model-context-protocol, tools, agents, claude-code, codex, opencode, copilot, cursor, auggie, grok, settings, composer]
taxonomy:
  category: kepler
custom_fields:
    nav_category: "kepler-integrations"
    nav_label: "MCP Servers"
    nav_order: 20
    nav_parent: "kepler-integrations"
    page_type: "content"
    card_icon: "server"
    card_color: "green"
    card_description: "See and control the MCP servers and tools each agent loads"
    rank_math_description: "See and control the MCP servers each coding agent loads in Kepler, for one session, for one repository, or as a default for every repository."
---
<kbd>Last updated: December 2026</kbd>

Your coding agents load **Model Context Protocol** (**MCP**) servers from their own config files. Kepler by GitKraken reads those files and lists exactly the servers each agent loads. From Kepler, without editing the agent's config by hand, you can:

- See the servers each agent loads.
- Turn a server, or one of its tools, off where you do not want it.
- Add, edit, or remove a server.
- Sign in to a server that needs it.

You manage MCP servers for one session, per repository, or as global defaults. See [Where you manage them](#where-you-manage-them).

## Requirements and limits

- Works for **Claude Code**, **Codex**, **GitHub Copilot**, **Cursor**, **OpenCode**, **Auggie**, and **Grok Build**. Pi, Antigravity, and custom agents do not expose their MCP servers to Kepler.
- The agent must be installed. Settings lists only the agents that answer.
- Kepler shows the servers the agent's config files define. Kepler does not list servers that are not stored on disk, such as claude.ai connectors.

***

## Where you manage them

| Where | What a change applies to |
|---|---|
| The composer's **Agent settings** pill → **MCP servers** | That session, or the session the **New task** composer starts. For Cursor and Grok Build, this repository |
| **Settings → Repositories →** *repository* **→ MCP servers** | This repository, for the agent you pick |
| **Settings → Agent tools → MCP servers** | Every repository, as the default each one inherits |

The **MCP servers** dialog in the composer has **Repo settings** in its header, which opens the same list in **Settings → Repositories**.

Every place shows the same manager. It groups servers by where they apply:

| Group | Where the server comes from |
|---|---|
| **All repos** | Your own config for the agent, used in every repository |
| **This repo · Shared with your team** | Checked into this repository |
| **This repo · Only you** | This repository only, not shared |
| **From plugins** | Installed by a plugin |
| **From your organization** | Managed by your organization |

Each row is a server. The switch on a row turns the server on or off, and clicking the row opens the server's own page. A row can carry these badges:

- **Sign in needed**: the server needs authentication before the agent can use it.
- **Switch affects all repos**: turning the server on or off here changes it in every repository.
- **Locked**: Kepler cannot edit the server's entry in the agent's config file, such as a server your organization manages.

<figure style="text-align:center">
  <a href="/wp-content/uploads/mcp-servers-dialog-oct-2026-v4@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/mcp-servers-dialog-oct-2026-v4@2x.png" class="help-center-img img-bordered" alt="The MCP servers dialog, Tools Claude Code can use in acme-web, with Repo settings in its header and Add server at the bottom. All repos lists acme-issues and acme-analytics, and This repo · Shared with your team lists acme-design-system and storybook, each with its switch turned on.">
  </a>
  <figcaption style="text-align:center; color:#888">The MCP servers dialog, opened from the composer.</figcaption>
</figure>

***

<a id="per-session"></a>

## For one session

To switch servers for one session:

1. In a session or in the **New task** composer, click the **Agent settings** pill.
2. Open the **MCP servers** row, and select or clear a server in its list.

To add servers, sign in to them, or turn off single tools, click **Manage…** at the foot of the list. The **MCP servers** dialog opens. When you open a server's page, **All servers** takes you back to the list.

<figure style="text-align:center">
  <a href="/wp-content/uploads/mcp-agent-settings-oct-2026-v6@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/mcp-agent-settings-oct-2026-v6@2x.png" class="help-center-img img-bordered" alt="The Agent settings menu from the New task composer, with Agent (OpenCode), Model (Docs Model), Permission mode (Build), MCP servers reading 2 of 2 enabled, Save as preset… and Open agent settings. The MCP servers flyout beside it lists acme-issues and storybook, both ticked, above Manage….">
  </a>
  <figcaption style="text-align:center; color:#888">The MCP servers row in the Agent settings menu.</figcaption>
</figure>

For Claude Code, Codex, OpenCode, and GitHub Copilot, turning a server on or off here applies to that session only, or to the session the **New task** composer starts. Your repository and global defaults stay as they are. To reuse the choice, click **Save as preset…**: the [agent preset](/kepler/settings-agents#agent-presets) keeps it.

A Codex session can start with switches, from the composer or a preset, for servers that are not defined for its folder. Kepler skips those switches and still starts the session. An **MCP settings skipped** warning names the servers, with **Open session**.

A session cannot turn on a server that is off in the agent's own settings. To use it, turn it on in Settings first.

Turning off a single tool from the dialog still changes it for the repository. For Cursor and Grok Build, every switch in the dialog changes the repository.

***

## Per repository

To set the servers for every session in one repository, open **Settings → Repositories →** *repository* **→ MCP servers**, or click **Repo settings** in the composer's **MCP servers** dialog. A change here applies to that repository and all of its worktrees.

If a server is off in Settings and you have not turned it on for the repository, the server's row says so, with **Open Settings** to go to the global default. Turning it on here turns it on for this repository only.

### Turn off a single tool

A server's page lists its **Tools** under the **Let *agent* use this server** switch. If the server needs authentication, sign in to it to see its tools.

To keep the agent from calling one tool, open the server's page and turn off the tool's switch.

<figure style="text-align:center">
  <a href="/wp-content/uploads/ade-mcp-server-detail-01-v2@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/ade-mcp-server-detail-01-v2@2x.png" class="help-center-img img-bordered" alt="The acme-issues MCP server's page for Claude Code: Also add to… and Remove server, Runs as a command acme-issues-mcp, Let Claude Code use this server switched on (applies in every repo), and the Tools list with a switch on each of search_issues, get_issue, create_issue and add_comment.">
  </a>
  <figcaption style="text-align:center; color:#888">A server's page, with a switch for each of its tools.</figcaption>
</figure>

Turning off a single tool works for Claude Code, Codex, and Grok Build. For the other agents, turn the whole server off instead.

***

## Global defaults

**Settings → Agent tools → MCP servers** is the same manager with no repository. Use the **Agent** picker at the top to choose the agent, and the account when that agent has more than one.

**Keep the GitKraken MCP server installed in every agent**, on by default, gives every command-line agent Git tools and your issues and pull requests through GitKraken. Turn it off to manage that server yourself.

By default, the GitKraken MCP server reaches your issues and pull requests through the primary connection of each provider on your GitKraken account. To have new Claude Code and Codex sessions use another connection, pick it in **GitKraken MCP connection**, at the top of the **Issues and pull requests** section of **Settings → Integrations**. See [Integration Settings](/kepler/settings-integrations).

<figure style="text-align:center">
  <a href="/wp-content/uploads/mcp-global-defaults-oct-2026-v4@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/mcp-global-defaults-oct-2026-v4@2x.png" class="help-center-img img-bordered" alt="The MCP servers section of Settings › Agent tools for Claude Code CLI (alex.lee@example.com, Acme): Add server, the Agent picker, All repos with acme-issues, docs-search, acme-analytics and GitKraken (Kepler keeps this installed) each switched on, and Keep the GitKraken MCP server installed in every agent ticked.">
  </a>
  <figcaption style="text-align:center; color:#888">Global MCP server defaults, in Settings → Agent tools.</figcaption>
</figure>

The repository and global levels combine like this:

- A repository uses the global value until you change that server for it in **Settings → Repositories**, or, for Cursor and Grok Build, in the composer's dialog.
- A repository's choice wins over the global one, in either direction: a repository can turn off a server that's on globally, or turn on a server that's off globally.
- Switching a server back to match the global default makes it follow the default again.

You cannot change plugin servers or Cursor servers in Settings, although plugin servers are listed there. Cursor keeps its on and off state per project, so switch a Cursor server from a repository's dialog instead.

***

## Add and remove servers

To add a server, click **Add server**: beside the section's heading in Settings, or at the foot of the list in the MCP servers dialog. The **Add MCP server (*agent*)** page opens with these fields:

| Field | What it takes |
|---|---|
| **Name** | Letters, numbers, `.`, `_`, or `-`, up to 64 characters, unique where it is saved |
| **Applies to** | **All repos**, **This repo · Only you**, or **This repo · Shared with your team**. The choices depend on the agent and on whether you are in a repository, and the field shows only when there is more than 1 choice, as in a repository's **MCP servers** section |
| **Runs as** | **Command** for a local server, or **URL** or **URL (SSE)** for a remote one |
| **Command** and **Arguments** | For a command server, for example `npx -y @some/server` |
| **URL** | For a remote server, an `http://` or `https://` address |
| **Environment variables** / **Headers** | Key and value pairs. Values stay hidden until you choose **Show value** |

<figure style="text-align:center">
  <a href="/wp-content/uploads/mcp-add-server-oct-2026-v3@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/mcp-add-server-oct-2026-v3@2x.png" class="help-center-img img-bordered" alt="The MCP servers section of a repository's settings with the Add MCP server (Claude Code) page open: Name, Runs as set to Command (beside URL and URL (SSE)), Command, Arguments, Environment variables with Add, Applies to set to This repo · Only you, and Cancel and Save.">
  </a>
  <figcaption style="text-align:center; color:#888">Adding a command server from a repository's settings.</figcaption>
</figure>

Kepler writes the new server into the agent's own config file, in the format that agent uses, so the agent's CLI sees it too. A server saved to **This repo · Shared with your team** goes to a file in this checkout. Other worktrees get it only after you commit the file and it reaches their branch.

To change how a server runs, open the server's page and click **Edit**. The **Edit *server* (*agent*)** page has the same fields as the add page, except that **Name** and **Applies to** stay as they are. Saved secret values stay hidden: leave a field empty to keep its saved value. When the agent does not apply changes to running sessions, the page says that running sessions use the new settings after they restart. Kepler does not edit a Codex server that is defined in more than one Codex config file.

To remove a server, open the server's page and click **Remove server**. Kepler deletes the server from the agent's config, and drops its switch from that agent's presets. You cannot undo this.

You cannot edit or remove these servers from Kepler:

- Plugin servers.
- Managed servers.
- GitHub Copilot servers defined in a repository. You can edit or remove only the Copilot servers in your own config.

***

## Copy a server to other agents

To use a server you already set up with another agent or account, copy it instead of adding it again. Kepler copies the server's full definition, including its environment variables and headers.

1. Open the server's page.
2. Click **Also add to…**.
3. Select each agent, or each account of an agent, that should get the server.
4. Click **Add to *N* destinations**.

If one copy fails, the others still go ahead, and the failed destination stays selected with its error.

You cannot copy servers from plugins, so their page does not show **Also add to…**.

***

## Sign in to a server

For a server that needs authentication, its page has a **Sign-in** section. It offers **Sign in**, or **Re-authenticate** once you are signed in, and **Clear authentication** to sign the server out. Kepler signs in under the same account the session uses, and the agent uses that sign-in outside Kepler too. Sign-in is available for Claude Code, Codex, OpenCode, and Cursor servers.

In a local window, **Open sign-in page** opens your browser, and Kepler finishes when you are done. In a window connected to a remote environment, sign in on that page, then paste the URL you land on into **Redirect URL**.

If your organization manages the agent's settings, sign-in first lists them for your approval. Click **Approve and continue** to sign in, or **Decline** if you do not recognize them. Kepler saves your approval for this account.

***

## When changes apply

| Where the change lands | When it takes effect |
|---|---|
| A Claude Code **Chat** session | Right away. The session keeps its conversation, model, and mode |
| A terminal session, or any other agent's session | On restart. The **Agent settings** pill and the dialog show how many MCP changes are waiting, with **Restart agent** |
| The **New task** composer | The session you start comes up with that state |

Whether an on or off choice also reaches the agent's own CLI depends on the agent:

- **Claude Code, Codex, OpenCode, and GitHub Copilot**: Kepler does not edit the agent's config, so the same agent run from your own terminal is not affected. The one exception is turning on a Claude Code server that Claude's own config lists as disabled: Kepler can do this only by editing that list.
- **Cursor and Grok Build**: Kepler writes the change into the agent's own files, which their CLIs also read.
- **Auggie**: Kepler lists the servers without a switch, because Auggie has no way to turn a server off. To stop using a server, edit Auggie's config.

Adding and removing a server always edits the config file.

Each agent account keeps its own MCP setup. Other Claude Code accounts start with the default account's servers.

***

## Related

- [Agent Tool Settings](/kepler/settings-agent-tools#mcp-servers): **Settings → Agent tools**, including the **MCP servers** section.
- [Agent Integrations](/kepler/agent-integrations): the agents Kepler runs and how to set them up.
- [Agent Sessions](/kepler/agent-sessions): the composer's **Agent settings** pill, and restarting a session.

---
