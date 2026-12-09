---
title: Setup and Account Settings in Kepler
description: Reopen Kepler's setup checklist, see who you are signed in as, switch organizations, track your GitKraken AI credits, and manage your profiles.
post_date: "2026-10-30 22:32:33"
post_excerpt: "Reopen Kepler's setup checklist, see who you are signed in as, switch organizations, track your GitKraken AI credits, and manage your profiles."
product: Kepler
feature: Settings
content_type: reference
audience: developer
plan_required: all
os_support: [Windows, macOS, Linux]
git_hosts: [generic]
integrations: []
hosted_variant: both
status: GA
last_verified: 2026-12
llms_include: true
tags: [settings, setup, account, organization, ai-credits, gitkraken-dev, profiles]
taxonomy:
  category: kepler
custom_fields:
    nav_category: "kepler-configuration"
    nav_label: "Setup and Account Settings"
    nav_order: 10
    nav_parent: "settings"
    page_type: "content"
    rank_math_description: "Reopen Kepler's setup checklist, see who you are signed in as, switch organizations, track your GitKraken AI credits, and manage your profiles."
---
<kbd>Last updated: December 2026</kbd>

Use **Setup** to get back to the first-run checklist in Kepler by GitKraken. Use **Account** to see who you are signed in as, which organization you are acting as, and how you are using your GitKraken AI credits. Use **Profiles** to keep separate sets of work on this computer.

## Setup

To reopen the first-run checklist, click **Setup** at the top of the Settings sidebar, under **Search settings**. Its progress ring shows how much of the checklist is done. For what the checklist asks you to do, and how to hide it from the toolbar, see [Getting Started → Finish the setup checklist](/kepler/kepler-getting-started#finish-the-setup-checklist).

***

## Account

The **Account** page has these controls:

| Control | What it does |
|---|---|
| **Account** | Who you are signed in as, with your name and email |
| Organization | Your active organization and its plan. If your GitKraken account belongs to more than 1 organization, this line is a switcher |
| **Refresh account status** | Reads your plan again. Kepler also picks up a purchase or plan change you make outside the app by itself, without a restart |
| **Manage account** / **Manage subscription** | Opens your GitKraken account or subscription on gitkraken.dev |
| **GitKraken AI credits** | Your credit balance, with **Buy credits**, and **Your usage by feature**. Shown only when there is a balance to show |

The organization you are acting as decides what a feature costs.

**Your usage by feature** shows where your AI credits went. It appears once you have used an AI feature. A stacked bar splits your use between your 3 most-used AI features and everything else, shown as **Other**. Below the bar, each feature has a row with its share of your use as a percentage, such as **Commit Message**, **Conflict Resolution**, **Compose Changes**, or **Task & branch names**. To see what a feature does, hover its help icon.

<figure style="text-align:center">
  <a href="/wp-content/uploads/ai-usage-breakdown-oct-2026-v2@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/ai-usage-breakdown-oct-2026-v2@2x.png" class="help-center-img img-bordered" alt="The GitKraken AI credits section of Settings › Account: Your weekly usage 412,500 / 3.2M (13%, resets Sun, Mar 8), Shared weekly credits 18.4M / 80M, and Your usage by feature, a stacked bar over Commit Message 38.3%, Conflict Resolution 27.2%, Compose Changes 18.5%, Task & branch names 9.9% and Pull Request 6.1%, each with a help icon, above Buy credits.">
  </a>
  <figcaption style="text-align:center; color:#888">GitKraken AI credits, with your usage by feature.</figcaption>
</figure>

***

## Profiles

**Profiles**, right under **Account** in the desktop app, lists the profiles on this computer. Each profile has its own tasks, repositories, settings, and sign-ins, and runs side by side with the others. Click **Add profile** to add one, or use a profile's row menu to edit, open, or delete it. **When Kepler opens** chooses whether Kepler reopens the profiles that had windows when it last quit, or always opens one profile.

Under a profile, **Servers** lists its servers on the SSH or WSL machines you have connected to. From there, you can switch the profile to another server, open a server as a new profile, or remove a server from its machine. A profile on a machine whose name matches none of yours is listed under **Only on *machine***. See [Use Profiles in Kepler](/kepler/kepler-profiles).

<figure style="text-align:center">
  <a href="/wp-content/uploads/profiles-settings-nov-2026-v3@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/profiles-settings-nov-2026-v3@2x.png" class="help-center-img img-bordered" alt="The Profiles settings page under its description: This computer's profiles, with Add profile beside the title, lists Default, marked This profile, and Client work, each with a row menu; below them, When Kepler opens is set to Continue where you left off, which reopens the profiles that had windows when Kepler last quit.">
  </a>
  <figcaption style="text-align:center; color:#888">Settings → Profiles.</figcaption>
</figure>

---
