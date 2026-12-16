---
title: Update and Help Settings in Kepler
description: "Kepler's Updates page shows your version and installs new releases and agent updates, and its Help page opens the docs and saves logs to report a problem."
post_date: "2026-10-30 22:32:33"
post_excerpt: "Kepler's Updates page shows your version and installs new releases and agent updates, and its Help page opens the docs and saves logs to report a problem."
product: Kepler
feature: Settings
content_type: reference
audience: developer
plan_required: all
os_support: [Windows, macOS, Linux]
git_hosts: [generic]
integrations: []
hosted_variant: both
status: preview
last_verified: 2026-12
llms_include: true
tags: [settings, updates, agent-updates, help, release-notes, onboarding, logs]
taxonomy:
  category: kepler
custom_fields:
    nav_category: "kepler-configuration"
    nav_label: "Update and Help Settings"
    nav_order: 50
    nav_parent: "settings"
    page_type: "content"
    rank_math_description: "Kepler's Updates page shows your version and installs new releases and agent updates, and its Help page opens the docs and saves logs to report a problem."
---
<kbd>Last updated: December 2026</kbd>

Use **Updates** to see which version of Kepler by GitKraken you have, to install a new one, and to keep your agents up to date. Use **Help** to open the docs and release notes, see dismissed tips again, and save Kepler's logs when you need to report a problem.

## Updates

The **Updates** page has these rows:

| Row | What it does |
|---|---|
| **Current version** | The installed version, with **Release notes** beside it to open what's new in that release |
| **Check for updates** | Checks for a newer release and downloads it in the background. Reads **Up to date** when there is nothing newer, and becomes **Check again** |
| Download progress | While a release downloads, shows its progress and the time left |
| **New version** | Appears once a release is ready, with **Restart to update** beside it, and how many running agents a restart would stop |

On a Snap or Flatpak install, Kepler cannot update itself, and **Check for updates** does not appear. **Current version** says to update Kepler with Snap or Flatpak. When Kepler knows the package's name, it also shows the command, with **Copy command**, unless Flatpak has already installed an update.

On a Flatpak install, **Current version** instead says when Flatpak has an update available, and when Flatpak has already installed one. After Flatpak installs an update, quit and reopen Kepler to use it. To quit, you can click **Quit Kepler** in the row. The top bar shows the same as an **Update available** or **Update installed** chip.

When an update is ready, a chip also appears in the top bar on every screen. Its popover reads **Update ready to install** and says what a restart does to running work. If agents are in the middle of a tool call when you restart, Kepler waits up to 30 seconds for them to finish. To skip the wait, click **Restart now**, which may interrupt tool calls that are still running. While an update is ready, **About Kepler** also shows **Update ready: v{version}** with **Restart to update**, or **Update and restart** where installing needs admin rights.

Where Kepler can update itself, **Check for Updates…** in the app menu shows its result where you are, without opening Settings. The top bar shows **Checking…**, then **Up to date** or the download. On those installs, you can also check from the welcome screen by clicking the version in the corner. If that check fails, it reads **Unable to check for updates** with **Try again**.

After an update, Kepler opens the release notes on its own. If the [guided start](/kepler/kepler-getting-started#set-up-your-agents-repos-and-preferences), the setup steps Kepler shows after you first sign in, is still open, the release notes wait until it ends. A release that has feature spotlights shows a short spotlight of its new features instead, with **See all release notes** to read on. To see the spotlight again, run **Open release spotlight** from the command palette.

The update controls appear only in the desktop app. In a browser window connected to Kepler, the **Updates** page has nothing to update.

### Agent updates

Kepler checks the agent CLIs you have installed for newer versions. **Agent updates** reads **All agents are up to date**, or lists the updates available with **Update all**. When an update is available, a button also appears in the title bar, with **Update all** and **Skip these versions**. These settings choose how Kepler tells you:

| Setting | What it controls | Default |
|---|---|---|
| **Show agent updates in the title bar** | *A button appears in the title bar when an installed agent has a newer version. Settings still marks each agent either way.* | On |
| **Show a restart notice on outdated sessions** | *After an agent or Kepler updates, a notice above each open chat or terminal session still on the old version offers to restart it.* | On |

<figure style="text-align:center">
  <a href="/wp-content/uploads/settings-agent-updates-nov-2026-v2@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/settings-agent-updates-nov-2026-v2@2x.png" class="help-center-img img-bordered" alt="The Agent updates section of Settings › Updates: All agents are up to date, then Show agent updates in the title bar and Show a restart notice on outdated sessions, both ticked, each with its help line.">
  </a>
  <figcaption style="text-align:center; color:#888">Agent updates, with every agent up to date.</figcaption>
</figure>

***

## Help

Use **Help** to find the docs and release notes, see tips again, and save logs when something goes wrong.

### Help

The **Help** section links to the docs and release notes, and shows again any tip you dismissed:

| Control | What it does |
|---|---|
| **Kepler documentation** | *Guides, keyboard shortcuts, and agent setup.* **Open docs** opens the Kepler docs site in your browser |
| **Release notes** | *See what changed in each version.* **Show release notes** opens them in Kepler, starting with the release's highlights when it has them, as does **Open release notes** in the command palette. See [Updates](#updates) |
| **Show tips and guides again** | A disclosure, closed by default: *Kepler points out a few controls the first time they matter. Show any of those tips again here.* |

Inside the disclosure, each tip has a row with its own **Show again** button. The tips are the following:

- **Actions callout**
- **Todo pointer**
- **Task page callout**
- **Panel layout callout**

To show every tip again at once, instead of 1 row at a time, click **Reset all onboarding and show everything again** at the bottom of the disclosure.

### Logs

To report a problem, save the logs and attach the file. The **Logs** section has these controls:

| Control | What it does |
|---|---|
| **Copy path** | Copies the current log's path to your clipboard |
| **Show in Finder** | Opens the log's folder in your file manager (**Show in Explorer** on Windows, **Show in file manager** on Linux). Hidden where the machine cannot open a file manager |
| **Save logs…** | Saves Kepler's logs as a single zip file |
| **Clear log…** | Deletes the current and rotated log files, after a confirmation |

In a window connected to a remote environment, the section shows the remote machine's logs. Saving them from there includes this machine's logs too. To open your local logs, click **Show this machine's logs**.

To find this computer's log without opening Settings, use **Help → Show Logs in Finder** (**Show Logs in Explorer**, **Show Logs in File Manager**) in the app menu.

---
