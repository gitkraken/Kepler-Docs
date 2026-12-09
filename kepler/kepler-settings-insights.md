---
title: Insights Settings in Kepler
description: "Choose how long Kepler keeps the history of your agent sessions behind Insights, or clear it, in Settings."
post_date: "2026-12-09 12:00:00"
post_excerpt: "Choose how long Kepler keeps the history of your agent sessions behind Insights, or clear it, in Settings."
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
tags: [settings, insights, history, privacy]
taxonomy:
  category: kepler
custom_fields:
    nav_category: "kepler-configuration"
    nav_label: "Insights Settings"
    nav_order: 55
    nav_parent: "kepler-behavior-and-integration-settings"
    page_type: "content"
    card_icon: "chart-bar"
    card_color: "amber"
    card_description: "Choose how long Kepler keeps your Insights history, or clear it"
    rank_math_description: "Choose how long Kepler keeps the history of your agent sessions behind Insights, or clear it, in Settings."
---
<kbd>Last updated: December 2026</kbd>

Use **Settings → Insights** in Kepler by GitKraken to choose how long Kepler keeps the history behind the [Insights](/kepler/kepler-insights) view, or to clear it. In the Settings sidebar, **Insights** is marked **Experimental** and comes after **Actions**.

## Insights history

**Insights history** is the record of your agent sessions behind Insights. Kepler keeps it on this computer and does not send it to GitKraken. There is no setting to stop collecting it.

| Setting | What it controls | Default |
|---|---|---|
| **Keep history for** | How long Kepler keeps the history: **30 days**, **90 days**, **6 months**, or **1 year**. A shorter time deletes older history right away, and some of it, such as AI calls, limits, and pull request activity, cannot be rebuilt later | 1 year |
| **Clear all** | Deletes the history collected so far, after you confirm. Kepler keeps collecting from that moment, and does not collect anything from before it again | None |

<figure style="text-align:center">
  <img src="/wp-content/uploads/ade-settings-insights-dec-2026-v2@2x.png" class="help-center-img img-bordered" alt="Settings › Insights, marked Experimental: Insights history explains that Kepler keeps a record of your agent sessions on this computer and doesn't send it to GitKraken. Keep history for is set to 1 year, with a note that a shorter time deletes older history right away, and the space used is shown beside Clear all.">
</figure>
