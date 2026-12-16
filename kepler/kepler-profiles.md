---
title: Use Profiles in Kepler
description: Keep work, personal, and client work apart in Kepler with profiles, each with its own tasks, repositories, settings, and sign-ins, and switch between them.
post_date: "2026-11-18 22:58:40"
post_excerpt: "Keep work, personal, and client work apart in Kepler with profiles, each with its own tasks, repositories, settings, and sign-ins, and switch between them."
product: Kepler
feature: Settings
content_type: how-to
audience: developer
plan_required: all
os_support: [Windows, macOS, Linux]
git_hosts: [generic]
integrations: []
hosted_variant: both
status: GA
last_verified: 2026-12
llms_include: true
tags: [profiles, settings, account, sign-in, workspace, client-work]
taxonomy:
  category: kepler
custom_fields:
    nav_category: "kepler-configuration"
    nav_label: "Profiles"
    nav_order: 15
    nav_parent: "settings"
    page_type: "content"
    card_icon: "user-circle"
    card_color: "amber"
    card_description: "Keep work, personal and client work apart, each with its own tasks, settings and sign-ins"
    rank_math_description: "Keep work, personal, and client work apart in Kepler with profiles, each with its own tasks, repositories, settings, and sign-ins, and switch between them."
---
<kbd>Last updated: December 2026</kbd>

A profile in Kepler by GitKraken is a separate Kepler setup on the same computer. Each profile has its own tasks, repositories, folders, settings, and themes, and its own GitKraken sign-in and agent logins. Profiles run side by side, so you can keep work, personal, and client work apart and still have them all open at once.

## Requirements and limits

- Profiles are in the Kepler desktop app only.
- To add or open a profile, sign in to your GitKraken account.
- Every install starts with 1 profile, the default profile, named **Default**. It always stays first in the list, and you cannot delete it.

***

## Manage your profiles

To see and manage your profiles, open **Settings → Profiles**, right under **Account**. You can also choose **Manage profiles…** from the account menu. **This computer's profiles** shows each profile with its color, and marks the one this window belongs to as **Current profile**. Each row has a menu with **Edit**, **Open**, **Copy launch command**, **Move profile up**, **Move profile down**, and **Delete…**. The current profile's menu has no **Open**, the **Default** profile's has no **Delete…**, a move item shows only where the profile can move that way, and a window connected to another machine has no **Copy launch command**. **Copy launch command** copies a command that starts Kepler in that profile.

**When Kepler opens** chooses which profiles Kepler opens at launch:

- **Continue where you left off**, the default, reopens every profile that had a window when Kepler last quit.
- **Open *profile*** opens only that profile, even if others were open when Kepler quit.

Each profile can also stop reading a provider's issues and pull requests: turn off **Read issues and PRs in this profile** on the provider's row in [Settings → Integrations](/kepler/settings-integrations#issues-and-pull-requests).

<figure style="text-align:center">
  <a href="/wp-content/uploads/profiles-settings-nov-2026-v4@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/profiles-settings-nov-2026-v4@2x.png" class="help-center-img img-bordered" alt="The Profiles settings page: This computer's profiles, with Add profile beside the title, lists Default, marked Current profile, and Client work, each with a row menu. Below them, When Kepler opens is set to Continue where you left off.">
  </a>
  <figcaption style="text-align:center; color:#888">Settings → Profiles, with a second profile added.</figcaption>
</figure>

### Profiles on your other machines

Each profile that connects to a [remote machine](/kepler/remote-environments) gets its own server there, and other computers can share it. In **Settings → Profiles**, **Servers** under a profile other than **Default** lists its servers on the SSH or WSL machines you have connected to, and any profile with the same name on those machines. Each server row names its machine and the GitKraken account it is signed in to, or reads **Not signed in**. The row also shows the server's number of tasks and when it was last used. The server the profile uses reads **In use**. Every other row has these controls:

- **Switch** moves the profile to that server, after you confirm. On a machine that server is not on, the profile keeps its current server. Nothing is merged. A running profile closes and reopens. If the profile was using another server, click **Switch back** in the notification that follows to undo the switch.
- **Open as a new profile**, in the row's menu, opens that server here as a profile of its own, when your plan allows another profile.
- **Remove from *machine*…**, in the row's menu, deletes the server on that machine, with its tasks, conversations, and settings there, for every computer that uses it. Task folders on the machine stay.

A profile on a machine whose name matches none of your profiles is listed under **Only on *machine***, with the same menu.

In a window connected to another machine, these actions ask for your confirmation on this computer. Where that is not possible, they are unavailable and read **Available in a window on this machine**.

<figure style="text-align:center">
  <a href="/wp-content/uploads/profiles-host-profiles-nov-2026-v3@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/profiles-host-profiles-nov-2026-v3@2x.png" class="help-center-img img-bordered" alt="Settings › Profiles: Default, marked Current profile, then Work with its Servers on dev-server, one In use as alex.lee@example.com and one with Switch as alex.lee@acme.example, whose menu is open on Open as a new profile and Remove from dev-server…. Below, Only on dev-server lists Experiments.">
  </a>
  <figcaption style="text-align:center; color:#888">A profile's servers on another machine, one in use and one to switch to, and below them a profile that is only on that machine.</figcaption>
</figure>

If a machine's server is signed in to a different GitKraken account than this computer, Kepler asks which account to keep when you connect. See [When the server uses another GitKraken account](/kepler/remote-environments#when-the-server-uses-another-gitkraken-account).

## Add a profile

1. In **Settings → Profiles**, click **Add profile**. You can also run **Add profile** from the command palette, or choose **Add profile…** from the account menu before you have a second profile.
2. Enter a **Name** and pick a **Profile color**.
3. Under **Start from**, choose one of these:
   - **Blank profile** starts like a clean install. You sign in and set it up the first time it opens.
   - **Copy of** a profile keeps that profile's settings, repositories, themes, and GitKraken sign-in. Its tasks and agent logins stay behind, and you can sign in to another GitKraken account after it opens.
4. Click **Add** to add the profile, or **Add and open** to also open it in a new window.

If a machine you connect to already has profiles from another computer, the dialog lists them too, so you can open one here instead of adding a new profile.

<figure style="text-align:center">
  <a href="/wp-content/uploads/profiles-add-nov-2026-v2@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/profiles-add-nov-2026-v2@2x.png" class="help-center-img img-bordered" alt="The Add profile dialog: Name reads Client work, Profile color has the purple swatch picked among twelve colors, and the Start from list is open with Blank profile and Copy of Default (selected). Cancel, Add and Add and open sit at the bottom.">
  </a>
  <figcaption style="text-align:center; color:#888">Adding a profile as a copy of the Default profile.</figcaption>
</figure>

Each agent keeps a separate sign-in in each profile, unless its page in **Settings → Agents** says it uses your own sign-in in every profile. Signing in or out of such an agent changes it everywhere.

## Switch between profiles

Each profile opens in its own windows. To open another profile, or bring its windows forward, use one of these:

- The account menu in the top bar shows this window's profile, marked **This window**. Under **Other profiles**, click a profile to open it. Profiles from your other computers are listed under **On *machine***.
- The tray icon's menu lists each profile with its windows and **New Window**. A profile that is running shows **(Running)** after its name.
- The command palette has **Open profile:** and the name of each profile.
- In **Settings → Profiles**, choose **Open** from a profile's row menu.

Once you have more than 1 profile, each window's title names its profile.

<figure style="text-align:center">
  <a href="/wp-content/uploads/profiles-account-menu-nov-2026-v2@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/profiles-account-menu-nov-2026-v2@2x.png" class="help-center-img img-bordered" alt="The account menu open under the title bar's AL avatar: Default (gray D badge), marked This window, over Alex Lee, alex.lee@example.com and the GitKraken Enterprise organization; Account settings; Other profiles with Client work (purple C badge); Manage profiles…; and Sign out.">
  </a>
  <figcaption style="text-align:center; color:#888">Other profiles and Manage profiles…, in the account menu.</figcaption>
</figure>

## Rename, recolor, or reorder a profile

To rename a profile or change its color, choose **Edit** from its row menu. To color the top of every window in that profile, turn on **Tint this profile's windows**. A window connected to a remote machine shows that machine's color instead, when the machine has a **Color**.

To reorder your profiles, drag a row by its handle, use **Move profile up** and **Move profile down** in its menu, or press **Alt/⌥ + ↑** or **Alt/⌥ + ↓**.

## Quit with several profiles open

Which profiles quit depends on where you choose **Quit**:

- **Quit** in the default profile's window quits every profile.
- In the window of another profile, the app menu offers **Quit *profile*** (Ctrl/⌘ + Q), which quits only that profile. **Quit All**, below it, quits every profile.
- While another profile is running, the tray's **Quit** reads **Quit All**. The tray's **Quit *profile*** quits one profile other than the default.

While **Keep agents and terminals running after Kepler quits or restarts** is on, **Quit & End Sessions** also ends the sessions in every profile. When you quit every profile, Kepler asks once, and any profile with agent sessions still working asks before it quits. While an update is waiting to install, the other profiles quit without asking, so the update can install. When Kepler installs an update, it closes and reopens every profile that was running.

## Delete a profile

1. Quit the profile if it is running.
2. In **Settings → Profiles**, choose **Delete…** from its row menu.
3. To also delete the profile's folder, select **Also delete its folder, *path***, which names the folder. That folder holds the repositories the profile cloned, its worktrees, and its task folders. Work there may exist nowhere else and cannot be recovered. While the folder exists, you can look in it first with **Open in Finder**, **Open in Explorer**, or **Open in file manager**, depending on your system. A profile whose folder was never created has no checkbox.
4. Click **Delete *profile*** to confirm.

Deleting a profile removes its tasks, conversations, settings, and repository list from this computer, and signs it out of GitKraken and its agents. Its servers on remote machines stay, with their tasks, so other computers using the profile keep working. To remove one, use **Remove from *machine*…** in [Profiles on your other machines](#profiles-on-your-other-machines). Your accounts, your other profiles, and repositories added from elsewhere are not affected.

***

---
