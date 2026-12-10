---
title: Integration Settings in Kepler
description: Connect issue trackers and Git hosts to Kepler, keep a self-hosted server's personal access token on this device only, and choose what each provider brings in.
post_date: "2026-10-30 22:32:33"
post_excerpt: "Connect issue trackers and Git hosts to Kepler, keep a self-hosted server's personal access token on this device only, and choose what each provider brings in."
product: Kepler
feature: Settings
content_type: reference
audience: developer
plan_required: all
os_support: [Windows, macOS, Linux]
git_hosts: [github, github-enterprise, gitlab, gitlab-self-managed, bitbucket, bitbucket-data-center, azure-devops, azure-devops-server]
integrations: [github, gitlab, bitbucket, azure-devops, jira, jira-data-center, linear, trello, asana]
hosted_variant: both
status: preview
last_verified: 2026-12
llms_include: true
tags: [settings, integrations, issue-trackers, git-hosts, self-hosted, personal-access-token]
taxonomy:
  category: kepler
custom_fields:
    nav_category: "kepler-configuration"
    nav_label: "Integration Settings"
    nav_order: 40
    nav_parent: "kepler-behavior-and-integration-settings"
    page_type: "content"
    card_icon: "plug-connected"
    card_color: "amber"
    card_description: "Connect issue trackers and Git hosts, and choose what each brings in"
    rank_math_description: "Connect issue trackers and Git hosts to Kepler, keep a self-hosted server's personal access token on this device only, and choose what each provider brings in."
---
<kbd>Last updated: December 2026</kbd>

Use **Settings → Integrations** in Kepler by GitKraken to connect the issue trackers and Git hosts you start tasks from, to choose what each one brings in, and to pick the connection your agents' GitKraken MCP tools use.

## Issues and pull requests

Connect your issue and pull request providers to see their issues and pull requests in the **New task** composer and in [the Kepler interface](/kepler/kepler-interface). Kepler lists every supported provider, with the connected ones first: Azure DevOps, Azure DevOps Server, Bitbucket, Bitbucket Data Center, GitHub, GitHub Enterprise, GitLab, GitLab Self-Hosted, Jira, Jira Server / Data Center, Linear, Trello, and Asana.

Each provider row shows these controls and states:

| Control | What it does |
|---|---|
| **Connect** | Connects a provider you have not connected |
| **Connected** | Marks a working connection |
| **Reconnect** | Refreshes a token on a row marked **Sign-in expired**. A provider with several accounts offers **Add account** instead |
| **Read issues and PRs in this profile** | On by default. Off pauses reads of that provider in the current profile: the row reads **Reads paused**, and its items leave Todo, the pickers, and the add dialog until you turn it back on |
| **Cannot connect to server** | The server did not answer; the integration stays connected and the state clears on its own |
| **Unexpected response** | Kepler could not read the provider's answer, so some items may be missing; reconnecting does not fix it |
| **Disconnect** | Disconnects the account from every GitKraken product that uses it. With several accounts, each has its own **Disconnect**, and the others stay connected |
| **Refresh** | Checks every provider's connection again, from the section header |

If a row shows **Cannot connect to server**, check that the server is reachable from your network or VPN. If **Unexpected response** stays, check for a proxy or gateway between Kepler and the provider.

Providers connect through your GitKraken account, so you sign in to GitKraken before you can manage them.

### GitKraken MCP connection

**GitKraken MCP connection**, at the top of the **Issues and pull requests** section, chooses which provider connection new Claude Code and Codex launches use for the GitKraken MCP server's issue and pull request tools. **Use account defaults** uses each provider's primary connection. Other agents use their own MCP configuration. Each [profile](/kepler/kepler-profiles) keeps its own choice. See [MCP servers](/kepler/settings-agent-tools#mcp-servers).

### Self-hosted providers

A self-hosted provider, such as GitHub Enterprise, Azure DevOps Server, Bitbucket Data Center, or Jira Server / Data Center, connects with a personal access token. Click **Connect**, enter the **Server URL** and **Personal access token**, then click **Save connection**. Kepler checks the token against your server and adds the connection to your GitKraken account. Until it finishes, the row shows **Cloud sync pending**.

To keep the token off your GitKraken account, select **Keep PAT on this device only** before you save. The server URL and token then stay on this device, the token in its secure storage, such as the system keychain, and the connection is not available on your other devices or in other GitKraken products.

A connected self-hosted provider lists each server on its own row. Each server keeps its own repositories and issues:

- To connect another server, click **Add connection** on the provider's row.
- To renew an expired or rejected token, click **Replace PAT** on that server's row.
- To move a token between your GitKraken account and this device, open the server row's storage chip (**GitKraken account** or **This device only**) and choose **Keep PAT on this device only** or **Store PAT in GitKraken account**. Kepler asks you to confirm first.
- To make a server the provider's default connection, click **Set as primary**.

### Choose what's visible

To hide organizations, repositories, or tracker projects you do not want in Kepler, click **Choose what's visible…** under the provider's row, then clear the items to hide. Every connected provider except Trello and Asana has it. A connection kept on this device only does not. Hidden items leave the dashboard, the launcher, and pickers, and tasks and branches already linked to them keep working. The choice is saved on your GitKraken account.

### Accounts and organizations

When a provider has more than 1 account, an **Accounts** block lists them. Kepler reads issues and pull requests from every account with **Read issues and pull requests from this account** selected, all of them by default, and at least one must stay selected. Kepler acts on each item through the account that read it. **Set as primary** chooses the provider's default account, which agents' GitKraken MCP server uses unless you pick another under [GitKraken MCP connection](#gitkraken-mcp-connection). A self-hosted connection kept on this device only cannot be set as primary.

If one account fails to sign in, the **Accounts** block names it and suggests clearing its checkbox or reconnecting it. In Todo, the sign-in warning for such a provider offers **Review accounts**, which opens its row here.

When an organization refuses a working connection, because it blocks third-party OAuth apps or has not approved GitKraken, the row names the organization and says that its items are not shown. The row links to a fix, such as **Request access on GitHub**.

For per-provider setup, see [Issue Tracker Integrations](/kepler/issue-tracker-integrations) and [Pull Request Integrations](/kepler/pull-request-integrations).

## Your terminal

To follow agent sessions you start in your own terminal, use **Show them in Kepler** in **Settings → General → Sessions outside Kepler**. It is on by default. See [Sessions outside Kepler](/kepler/settings-app#sessions-outside-kepler).

***

---
