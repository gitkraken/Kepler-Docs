---
title: Remote Access in Kepler
description: "Turn on Remote Access to open Kepler from your phone or another computer through your GitKraken account, while your work keeps running on this machine."
post_date: "2026-11-11 04:08:47"
post_excerpt: "Turn on Remote Access to open Kepler from your phone or another computer through your GitKraken account, while your work keeps running on this machine."
product: Kepler
feature: Remote Access
content_type: how-to
audience: developer
plan_required: all
os_support: [Windows, macOS, Linux]
git_hosts: [n/a]
integrations: []
hosted_variant: both
status: preview
last_verified: 2026-12
llms_include: true
tags: [remote-access, phone, pairing, qr-code, gitkraken-dev, relay]
taxonomy:
  category: kepler
custom_fields:
    nav_category: "kepler-configuration"
    nav_label: "Remote Access"
    nav_order: 30
    nav_parent: "kepler-configuration"
    page_type: "content"
    card_icon: "device-mobile"
    card_color: "amber"
    card_description: "Open this Kepler from another computer or your phone"
    rank_math_description: "Turn on Remote Access to open Kepler from your phone or another computer through your GitKraken account, while your work keeps running on this machine."
---
<kbd>Last updated: December 2026</kbd>

**Remote Access** in Kepler by GitKraken opens this window from another device, such as a second computer or a phone, through your GitKraken account. It works in the other direction from [remote environments](/kepler/remote-environments). Your work still runs here; the other device only sees the interface.

Configure it in **Settings → Remote Access**, or from the **Remote Access** button in the title bar. The button's icon is green while Remote Access is active, amber while it connects, and red on an error. Hover over it to open its popover, which acts on the machine the window is on:

- How many devices are paired and online.
- While active, a QR code and the link, with **Copy link**.
- **Turn on Remote Access** or **Turn off Remote Access**.
- **Manage Remote Access…**, which opens **Settings → Remote Access**.

<figure style="text-align:center">
  <a href="/wp-content/uploads/remote-access-popover-oct-2026-v2@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/remote-access-popover-oct-2026-v2@2x.png" class="help-center-img img-bordered" alt="The Remote Access popover open under the title bar's Remote Access button: Remote Access with an Active badge, Use this machine anywhere, No paired devices yet, a QR code captioned Scan with your phone's camera to open this machine, the gitkraken.dev/integrations?connect= link with Copy link, Works in any browser signed in to your GitKraken account, Turn off Remote Access, and Manage Remote Access….">
  </a>
  <figcaption style="text-align:center; color:#888">The Remote Access popover, with Remote Access on.</figcaption>
</figure>

<figure style="text-align:center">
  <a href="/wp-content/uploads/remote-access-oct-2026-v4@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/remote-access-oct-2026-v4@2x.png" class="help-center-img img-bordered" alt="Settings › Remote Access while it is off: the Inactive badge and Turn on Remote Access, Your agents, wherever you are, the three steps of How it works, a note that only you can connect, and Machines on your account with Manage machines on gitkraken.dev. The last line reads This machine stays awake while Remote Access is on, with a Change in Agents link.">
  </a>
  <figcaption style="text-align:center; color:#888">Settings → Remote Access, before you turn it on.</figcaption>
</figure>

## Before you start

You need a GitKraken account signed in to Kepler.

When you sign out of Kepler, each remote machine your windows are connected to learns that you signed out, and turns its Remote Access off. A sign-in that expires on its own does not turn Remote Access off.

If Kepler on the computer is not signed in, a paired device shows **Sign in**. Only the GitKraken account that turned on Remote Access can sign the computer in from there. To use another account, sign in to Kepler on the computer itself.

## Turning on Remote Access

1. Open **Settings → Remote Access**.
2. Click **Turn on Remote Access**.
3. In **Name this machine**, keep the name Kepler fills in, or enter a name you recognize. gitkraken.dev shows this name in your list of machines.

**Remote Access stays on until you turn it off.** Only you, a deliberate sign-out, or a different account signing in turns it off. When Kepler restarts, it turns Remote Access back on only for the account that turned it on. When the connection fails, Kepler keeps retrying, and the status reads **Waiting to reconnect** with the reason. **Retry now** tries at once. Paired devices stay paired through the wait. Remote Access also waits in these 2 cases:

- With no GitKraken sign-in, it connects as soon as you sign in.
- When your account has reached its limit of machines with Remote Access on, remove one you no longer use with **Manage machines on gitkraken.dev**, then retry.

This machine stays awake while Remote Access is on, except while it waits to reconnect.

To turn it off, click **Turn off Remote Access** in Settings or in the popover, and confirm. Every paired device is disconnected, and phones stop getting notifications.

## Pairing another device

When Remote Access is active, a QR code and a link appear in Settings and in the popover.

- To pair a phone, scan the QR code. Otherwise, copy the link.
- The link opens **gitkraken.dev/integrations**, where you approve the connection with your GitKraken account.

A pairing link works once and expires after 5 minutes. To pair after that, open a new link from the computer running Kepler.

You can bookmark the address a paired browser opens on. If that browser's connection has ended, opening the address again takes you to gitkraken.dev to sign in and pair it again.

<figure style="text-align:center">
  <a href="/wp-content/uploads/remote-access-phone-sep-2026-v5@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/remote-access-phone-sep-2026-v5@2x.png" class="help-center-img img-bordered" alt="Kepler's Dashboard in a phone's browser, on the Tasks view: one bar with Menu, the view picker showing Tasks with a chevron and an orange dot, the Search Kepler chip with an orange mark and 1, Ask Kepler and New task (+), over the task list grouped into Needs attention (Add product search, In Development, Approval needed), Unread (Fix the cart total, In Review with its pull request and issue chips and Changes requested; Update checkout copy, On Hold, and Upgrade the payment SDK, In Review, each with New reply) and a folded Not started (1).">
  </a>
  <figcaption style="text-align:center; color:#888">Once paired, a phone opens this Kepler in its browser, in the phone layout.</figcaption>
</figure>

## Using Kepler on a phone

When you open Kepler in a phone's browser, it uses a phone layout: one bar at the top of each screen in place of the desktop top bar and headers. The phone layout applies to any browser window as narrow as a phone. The desktop app never uses it, at any window width. On a touch screen, Kepler also keeps the phone awake while you watch a working agent or a terminal printing output, so the connection does not drop. When the on-screen keyboard is open, Kepler fits the screen above it. In the composer, **Enter** starts a new line. To send, tap **Send**.

A session's composer sits as one row until you tap into it. To show its footer, with attachments, agent settings, and the microphone, tap the chevron (**Show composer controls**). When you select text in a chat message, a bar offers **Quote**, **Copy**, and **More**, which opens the message's menu.

To open Kepler like an app, add it to your phone's home screen from the browser's menu, such as **Add to Home Screen**. The Kepler icon then opens Kepler full screen, without the browser's address bar and toolbars.

To get a notification on the phone when a session needs you and you are away from your computer, turn on **Notify this phone** in **Settings → Notifications** in Kepler on the phone. You can answer some requests from the notification itself. See [How to get notifications on your phone](/kepler/kepler-approve-agent-requests-from-your-phone#how-to-get-notifications-on-your-phone).

### The menu

**Menu**, the first button in the bar, opens the **Kepler** drawer:

- **Views**: your Dashboard views, each with its count. Tap a view to show it, or press and hold it for its menu
- **Recent tasks**: the 5 most recently active tasks, each with a dot when it is waiting on you
- **Feedback**, **Settings**, and **Help**
- Your account row, with your plan or the days left in a trial

<figure style="text-align:center">
  <a href="/wp-content/uploads/phone-drawer-oct-2026-v3@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/phone-drawer-oct-2026-v3@2x.png" class="help-center-img img-bordered" alt="The phone menu open over the Dashboard: Kepler with Close at the top, then Views listing Todo (type Todo, highlighted as the current view), Tasks (type Tasks) and Agent Graph (type Tasks), the last two with an orange needs-you mark on their icons. Recent tasks lists Fix the cart total, Add product search, Update checkout copy, Upgrade the payment SDK and Write the 2.4 release notes with their status dots, above the Feedback, Settings and Help buttons and Alex Lee (Enterprise).">
  </a>
  <figcaption style="text-align:center; color:#888">The phone menu, listing your Dashboard views.</figcaption>
</figure>

### The Dashboard

The Dashboard's bar holds **Menu**, a view picker, the **Search Kepler** chip, **Ask Kepler**, and **New task** (+). The view picker switches between your Dashboard views and has **New view** and **View options**, a sheet with the view's search box, **Refresh**, and the view's settings, such as its grouping, sort, and filters. The **Search Kepler** chip shows a count while something waits on you. Tap it to search your tasks, files, and chats, with what needs you listed first.

<figure style="text-align:center">
  <a href="/wp-content/uploads/phone-dashboard-oct-2026-v5@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/phone-dashboard-oct-2026-v5@2x.png" class="help-center-img img-bordered" alt="Kepler's Dashboard in a phone-width browser: one bar with Menu, the view picker showing Todo with a chevron and an orange dot, the Search Kepler chip with an orange mark and 1, Ask Kepler and New task (+), above the Todo list grouped into PR (two pull requests marked Changes requested, #51 with a Task badge) and Issue (three issues, #42 marked Mentioned and #38 with a Task badge) for acme-web.">
  </a>
  <figcaption style="text-align:center; color:#888">The Dashboard's one bar on a phone, over the Todo list.</figcaption>
</figure>

Tapping an item opens it full screen, with a **Back to list** arrow at the left of the bar. A pull request or issue shows its title as a chip in the bar, with its own actions beside it. Tap the title to open **Switch item**, a sheet that lists every pull request and issue in your Todo list, in the same groups and order, with the current one checked. Tap another to open it in place.

<figure style="text-align:center">
  <a href="/wp-content/uploads/phone-dashboard-switch-oct-2026-v2@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/phone-dashboard-switch-oct-2026-v2@2x.png" class="help-center-img img-bordered" alt="A pull request open in a phone's browser, dimmed behind a sheet of Todo items: two pull requests under PR, with #51 checked, and three issues under Issue.">
  </a>
  <figcaption style="text-align:center; color:#888">Switching to another Todo item without going back to the list.</figcaption>
</figure>

### A task

A task's bar has **Back**, the **Search Kepler** chip, the task's name, and one icon each for **Sessions**, **Changes**, and **Terminal**, plus **Resources** when the bar has room. The chip works as it does on the Dashboard.

- **Tap an icon** to go to what is waiting there first, or else the last thing you had open. Its list offers each row, an action to add one (**New session**, **New terminal**, or **Add resource**), and **Show everything in this task**.
- **Tap the task's name** to open **Switch task**, a sheet of every task in the Dashboard's order. Swipe sideways on the name to go back to the previous task.
- **Pull down on the bar** for a sheet of everything in the task: sessions, checkouts, terminals, and resources, with each row's actions.

Under the bar, a details row shows the task's stage and a summary. Expand it to see the checkout and the task's pull request and issue.

**Add resource** opens a sheet of resource kinds. Pick a kind to see what the task already holds. For repositories and folders, issues, and pull requests, select what to add or remove, then tap **Save changes**. Other kinds offer **Select** to archive or remove several at once.

**Changes** opens with one bar: **Close**, the file's name, and **Previous** and **Next**. Tap the name for the list of changed files. Everything else, from which changes to show to saving an edit, is in the bar's overflow menu.

### Terminals

On a touch phone, every live terminal has a key row under it with the keys a phone keyboard lacks: **Esc**, **Ctrl**, **Tab**, the arrows, **Enter**, **Keyboard**, which shows or hides the phone keyboard, and **Hide keys**. Swipe up on a key, or hold **Esc**, **Ctrl**, **Tab**, or **Enter**, for the second action printed above it:

| Key | Second action |
|---|---|
| **Esc** | **Ctrl + C** |
| **Ctrl** | **Shift** |
| **Tab** | **Shift + Tab** |
| **Enter** | **New line** |
| Left and Right arrows | **Home** and **End** |
| Up and Down arrows | **Page up** and **Page down** |

Tap **Ctrl** once to hold it for the next key only, or double-tap it to lock it until you tap it again. Shift works the same way: swipe up on or hold **Ctrl** once to hold Shift for the next key, or twice quickly to lock it. With Shift on, the letters you type are capitals. Holding an arrow repeats it. **Hide keys** replaces the row with a **Show keys** button, and this device remembers the choice. The phone keyboard opens only when you tap the terminal or **Keyboard**, not on every scroll.

<figure style="text-align:center">
  <a href="/wp-content/uploads/terminal-key-row-oct-2026-v3@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/terminal-key-row-oct-2026-v3@2x.png" class="help-center-img img-bordered" alt="A task terminal in a phone-width browser after git status, with the terminal key row under it: Esc (^C above it), Ctrl (the Shift arrow above it), Tab (a back-tab arrow above it), the Left and Right arrows (Home and End above), Up and Down (PgUp and PgDn above), Enter (a Shift arrow above it), Keyboard, and the Hide keys chevron.">
  </a>
  <figcaption style="text-align:center; color:#888">The key row under a terminal on a phone.</figcaption>
</figure>

To select text, long-press a word, and drag before you lift to extend the selection. A pill offers **Open** when you pressed a link or a file path, plus **Copy**, **Paste**, and **Select all**. In an agent's Terminal session, the pill also offers **Ask**, which quotes the selected text into the message box. A long press on blank space offers **Paste** and **Select all**. In a program that tracks the mouse, such as a menu in an agent's terminal app, a tap clicks.

<figure style="text-align:center">
  <a href="/wp-content/uploads/terminal-touch-select-oct-2026-v3@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/terminal-touch-select-oct-2026-v3@2x.png" class="help-center-img img-bordered" alt="A Terminal-mode agent session in a phone-width browser, with the word repository long-pressed: the word is highlighted and a pill under it offers Ask, Copy, Paste and Select all. The terminal key row and the session's status bar sit at the bottom.">
  </a>
  <figcaption style="text-align:center; color:#888">Text selected with a long press, and its actions.</figcaption>
</figure>

## Managing sessions from gitkraken.dev

Go to **gitkraken.dev → Integrations → Remote Access** to manage every machine with Remote Access turned on, across all your devices.

<figure style="text-align:center">
  <a href="/wp-content/uploads/remote-access-security-sep-2026.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/remote-access-security-sep-2026.png" class="help-center-img img-bordered" alt="gitkraken.dev Integrations page showing the Remote Access (Beta) section with this machine listed">
  </a>
  <figcaption style="text-align:center; color:#888">gitkraken.dev → Integrations → Remote Access, listing this machine.</figcaption>
</figure>

- Expand a machine to see its active connections.
- Revoke a single connection to sign out one paired device without affecting the others.
- Disable a machine to turn off its Remote Access entirely, from anywhere.

<figure style="text-align:center">
  <a href="/wp-content/uploads/remote-access-options-sep-2026.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/remote-access-options-sep-2026.png" class="help-center-img img-bordered" alt="Expanded machine card showing each connected device with a Revoke button, and a menu with Disable machine">
  </a>
  <figcaption style="text-align:center; color:#888">Expand a machine to revoke one connection or disable the whole machine.</figcaption>
</figure>

You can also manage the current machine's connections locally, in **Settings → Remote Access → Connected devices**. **Machines on your account**, on the same page even while Remote Access is off, opens the machine list on gitkraken.dev with **Manage machines on gitkraken.dev**, so you can remove machines you no longer use.

---
