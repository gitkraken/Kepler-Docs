---
title: Approval Settings in Kepler
description: Manage the rules that approve your Kepler agents' actions for you, and remove a rule so that kind of action asks again.
post_date: "2026-11-23 20:27:41"
post_excerpt: "Manage the rules that approve your Kepler agents' actions for you, and remove a rule so that kind of action asks again."
product: Kepler
feature: Settings
content_type: reference
audience: developer
plan_required: all
os_support: [Windows, macOS, Linux]
git_hosts: [generic]
integrations: [claude-code, codex, copilot, cursor, antigravity, opencode, pi, auggie, grok]
hosted_variant: both
status: preview
last_verified: 2026-12
llms_include: true
tags: [settings, approvals]
taxonomy:
  category: kepler
custom_fields:
    nav_category: "kepler-configuration"
    nav_label: "Approval Settings"
    nav_order: 70
    nav_parent: "kepler-behavior-and-integration-settings"
    page_type: "content"
    card_icon: "shield-check"
    card_color: "amber"
    card_description: "Review and remove the rules that approve agent actions for you"
    rank_math_description: "Manage the rules that approve your Kepler agents' actions for you, and remove a rule so that kind of action asks again."
---
<kbd>Last updated: December 2026</kbd>

Use **Settings → Approvals** in Kepler by GitKraken to manage the rules that approve your agents' actions for you. Some actions your agents take wait for your approval, and an action that no rule covers still asks.

When an agent uses Kepler's workspace tools to do something that needs your approval, such as deleting a worktree, sending a prompt to another session, or rewriting a branch, Kepler pins an approval card above that session's message box. To create a rule for that kind of action, choose **Always approve** from the card's **Approve** menu. The same menu also offers **Approve all *actions* from this session**, which approves that kind of action for that session only. For an action that can lose work, such as deleting a worktree, Kepler names what is at risk and asks you to confirm first.

Some actions always ask, so their menu has no **Always approve**. For example:

- Adopting a task into another agent's work
- Adding a Run command to a repository, or replacing one
- Deleting an issue, a work item, a Trello card, an Asana task, or a pull request
- Declining a Bitbucket Cloud pull request, and merging a GitLab Self-Hosted merge request
- Merging a GitHub Enterprise Server pull request, or adding it to a merge queue
- Replacing an issue's parent on GitHub.com
- Changing a task's budget, raising its priority, or replacing a priority someone else set
- A setting change that Ask Kepler asks to make
- Starting a session in a more permissive mode

See [Answering Your Agent](/kepler/kepler-agent-requests#approval-requests).

## Always approved

**Always approved** lists each rule you create this way, with when and where you added it and how often it has run. **Remove** deletes the rule, so that kind of action asks again.

***

---
