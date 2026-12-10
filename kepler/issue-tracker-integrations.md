---
title: Issue Tracker Integrations in Kepler
description: "Connect issue trackers to Kepler, cloud or self-hosted, so the issues you're working on appear in one list and reach your agent with their details attached."
post_date: "2026-06-09 17:11:52"
post_excerpt: "Connect issue trackers to Kepler, cloud or self-hosted, so the issues you're working on appear in one list and reach your agent with their details attached."
product: Kepler
feature: Issue Tracker Integrations
content_type: how-to
audience: developer
plan_required: all
os_support: [Windows, macOS, Linux]
git_hosts: [generic]
integrations: [jira, linear, trello, asana, github, github-enterprise, gitlab, gitlab-self-managed, azure-devops]
hosted_variant: both
status: preview
last_verified: 2026-12
llms_include: true
tags: [integrations, issue-trackers, jira, jira-data-center, linear, trello, asana, github, gitlab, azure-devops, self-hosted, accounts, settings]
taxonomy:
    category: kepler
custom_fields:
    nav_category: "kepler-integrations"
    nav_label: "Issue Tracker Integrations"
    nav_order: 30
    nav_parent: "kepler-integrations"
    page_type: "content"
    card_icon: "ticket"
    card_color: "green"
    card_description: "Bring issues from your trackers, cloud or self-hosted, into one list"
    rank_math_description: "Connect issue trackers to Kepler, cloud or self-hosted, so the issues you're working on appear in one list and reach your agent with their details attached."
---
<kbd>Last updated: December 2026</kbd>

Connect an issue tracker to Kepler by GitKraken to see the issues you are working on in [the Kepler interface](/kepler/kepler-interface), alongside your pull requests and the tasks you already have running. To start work on an issue, you pick its row instead of describing the work from scratch.

You manage providers in the **Issues and pull requests** section of **Settings → Integrations**.

<figure style="text-align:center">
  <a href="/wp-content/uploads/provider-integrations-oct-2026-v4@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/provider-integrations-oct-2026-v4@2x.png" class="help-center-img img-bordered" alt="The Issues and pull requests section of Settings › Integrations, with GitKraken MCP connection set to Use account defaults and the providers not yet connected offering Connect. Azure DevOps and GitHub read Connected, each with Read issues and PRs in this profile turned on, Everything visible, and a checkbox per account under Accounts: Alex Lee (Primary) and Alex Lee (Contoso) for Azure DevOps, and alex-lee for GitHub.">
  </a>
  <figcaption style="text-align:center; color:#888">Issues and pull requests, in Settings → Integrations.</figcaption>
</figure>

***

## Trackers Kepler can read issues from

Of Kepler's 13 providers, 11 return issues:

| Provider | Also returns pull requests |
|---|---|
| **GitHub** | Yes |
| **GitHub Enterprise** | Yes |
| **GitLab** | Yes |
| **GitLab Self-Hosted** | Yes |
| **Azure DevOps** | Yes |
| **Azure DevOps Server** | Yes |
| **Jira** | No |
| **Jira Server / Data Center** | No |
| **Linear** | No |
| **Trello** | No |
| **Asana** | No |

Jira, Linear, Trello, and Asana do not appear in pull-request filters.

The other 2 providers, **Bitbucket** and **Bitbucket Data Center**, return pull requests only. See [Pull Request Integrations](/kepler/pull-request-integrations).

Kepler supports self-hosted instances. **GitHub Enterprise**, **GitLab Self-Hosted**, **Azure DevOps Server**, and **Jira Server / Data Center** read issues the same way their cloud counterparts do. Which fields come back depends on your server's version, and your machine needs to be able to reach the server. You connect a self-hosted instance inside Kepler with its address and a personal access token. See [Connect a self-hosted tracker](#connect-a-self-hosted-tracker).

Kepler trusts the certificates installed in your operating system's certificate store, so a server signed by your company's own certificate authority, or a network that re-signs HTTPS traffic, works without extra setup.

***

## Connect a tracker

To connect a cloud tracker (**GitHub**, **GitLab**, **Azure DevOps**, **Jira**, **Linear**, **Trello**, or **Asana**), follow these steps:

1. Open **Settings → Integrations**.
2. Find the provider in **Issues and pull requests** and click **Connect**.
3. Authorize Kepler on GitKraken's website, which opens in your browser.
4. Return to Kepler, where the provider shows a **Connected** badge.

Integrations belong to your GitKraken account, not to this copy of Kepler, so a provider you connect here is also available to the `gk` command-line interface (CLI) and GitKraken Desktop. The exception is a self-hosted connection you keep on this device only. See [Connect a self-hosted tracker](#connect-a-self-hosted-tracker). To manage integrations, sign in to a GitKraken account. Kepler prompts you if you are not signed in.

If your browser did not open, copy the **Connection link** from the dialog Kepler shows while you authorize, and open it in a browser yourself. Each link works once, so **Try again** makes a new one. The dialog closes by itself once the connection appears.

### Connect a self-hosted tracker

**GitHub Enterprise**, **GitLab Self-Hosted**, **Azure DevOps Server**, and **Jira Server / Data Center** connect inside Kepler with a personal access token rather than through the browser:

1. Open **Settings → Integrations**.
2. Find the provider in **Issues and pull requests** and click **Connect**. The **Connect *provider*** dialog opens.
3. In **Server URL**, enter the server's address, including the port and installation path when your server uses them.
4. In **Personal access token**, paste a token with access to the issues you need.
5. To keep the server URL and the token on this device, select **Keep PAT on this device only**. Kepler then never sends them to GitKraken, and the connection is not available on your other devices or in other GitKraken products.
6. Click **Save connection**.

<figure style="text-align:center">
  <a href="/wp-content/uploads/self-hosted-connect-oct-2026-v3@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/self-hosted-connect-oct-2026-v3@2x.png" class="help-center-img img-bordered" alt="The Connect Jira Server / Data Center dialog: Server URL holds https://jira.acme.example and Personal access token a masked token, each with its hint, then Keep PAT on this device only, unticked, with a note that the URL and PAT then stay on this device and are never sent to GitKraken. Cancel and Save connection sit at the bottom.">
  </a>
  <figcaption style="text-align:center; color:#888">Connecting a Jira Server / Data Center instance with a personal access token.</figcaption>
</figure>

Kepler checks the token against the server from your machine and saves it on this device. Unless you kept it on this device only, Kepler also adds the connection to your GitKraken account. The dialog reports one of these results:

- The server accepted the token.
- Kepler saved the token without being able to reach the server or verify its certificate.
- The server refused the token. Check its value and permissions.

For every message the dialog shows, see [Pull Request Integrations](/kepler/pull-request-integrations#connect-a-self-hosted-instance). Until Kepler finishes syncing the connection to your account, the provider's row shows **Cloud sync pending**.

Once connected, a self-hosted provider lists each server on its own row, with a storage chip, **Set as primary**, **Replace PAT**, and **Disconnect**. Each server keeps its own repositories and issues:

- To connect another server, click **Add connection** on the provider's row.
- To renew an expired or rejected token, click **Replace PAT** on that server's row.
- To move a server's token between your GitKraken account and this device, click its storage chip (**GitKraken account** or **This device only**) and choose **Keep PAT on this device only** or **Store PAT in GitKraken account**. A connection kept on this device only cannot be set as primary.
- To make a server the provider's default connection, click **Set as primary**. With **Use account defaults**, agents' GitKraken MCP server acts through the primary connection. See [More than one account of the same provider](#more-than-one-account-of-the-same-provider).

<figure style="text-align:center">
  <a href="/wp-content/uploads/self-hosted-installations-nov-2026-v4@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/self-hosted-installations-nov-2026-v4@2x.png" class="help-center-img img-bordered" alt="GitHub Enterprise in Settings › Integrations with Add connection beside its name, Read issues and PRs in this profile turned on, and one card per server: github.acme.example and ghe.contoso.example, each signed in as alex-lee, marked Connected, with a GitKraken account storage chip, Replace PAT, Disconnect and a ticked Read issues and pull requests from this account; the first is marked Primary and the second offers Set as primary. Below them, Everything visible with Choose what's visible…, and a notice that with account defaults, agents' GitKraken MCP server uses alex-lee (https://github.acme.example), the primary connection.">
  </a>
  <figcaption style="text-align:center; color:#888">A self-hosted provider with 2 servers connected.</figcaption>
</figure>

Use these controls to manage connected providers:

| Control | What it does |
|---|---|
| **Reconnect** | Runs authorization again when a sign-in has expired. A cloud provider with several accounts offers **Add account** instead |
| **Disconnect** | Removes the provider, or one account of it. See [Disconnect a provider](#disconnect-a-provider) |
| **Read issues and PRs in this profile** | Pauses this provider's reads in the current [profile](/kepler/kepler-profiles). See [More than one account of the same provider](#more-than-one-account-of-the-same-provider) |
| **Refresh** | At the top of the section, checks every provider again |

A provider's row can also show a warning:

| Warning | What it means | What to do |
|---|---|---|
| **Sign-in expired** | The provider's sign-in has expired | Wait for Kepler to refresh it, or click **Reconnect** |
| **Cannot connect to server** | Kepler could not reach the server; the integration is still connected | Check that the server is reachable from your network or VPN; the warning clears on its own |
| **Unexpected response** | Kepler could not read the provider's answer, so some items may be missing | Reconnecting does not help; if it stays, check for a proxy or gateway between Kepler and the provider |
| An organization named under the row | That organization refuses Kepler's access, so only its items are left out | Follow the row's advice, such as **Request access on GitHub** |

Todo, the **Resources** screen's lists, and a link preview also name a failing provider, with the one fix that applies: **Reconnect**, **Reconnect in settings** for a self-hosted provider, **Review accounts** for a cloud provider with several accounts, **Open settings**, or **Retry**. See [Pull Request Integrations](/kepler/pull-request-integrations#where-your-pull-requests-turn-up) for each warning.

***

## Choose what Kepler brings in

Each connected integration except Trello and Asana has a visibility line under its row in **Settings → Integrations**. The line reads **Everything visible**, or how many items you have hidden.

To hide part of an integration:

1. Click **Choose what's visible…** on the provider's row. The **Choose what *provider* brings in** dialog opens.
2. Clear the checkbox of each item to hide. Type in **Filter…** to narrow a long list.
3. Click **Save**.

<figure style="text-align:center">
  <a href="/wp-content/uploads/provider-visibility-oct-2026-v2@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/provider-visibility-oct-2026-v2@2x.png" class="help-center-img img-bordered" alt="The Choose what GitHub brings in dialog, which says hidden items are left out of the dashboard, the launcher and pickers while linked tasks and branches keep resolving; under a Filter field, Organizations lists acme ticked and acme-labs unticked, and Repositories lists acme-labs/checkout-experiments unticked and grayed, marked Hidden with its organization, then acme/acme-api, acme/acme-web, acme/design-system and alex-lee/dotfiles ticked. Cancel and Save sit at the bottom.">
  </a>
  <figcaption style="text-align:center; color:#888">Hiding the acme-labs organization also hides its repositories.</figcaption>
</figure>

What the dialog lists depends on the provider:

| Provider | Lists |
|---|---|
| **GitHub**, **GitHub Enterprise**, **GitLab**, **GitLab Self-Hosted**, **Bitbucket**, **Bitbucket Data Center** | **Organizations** and **Repositories** |
| **Azure DevOps**, **Azure DevOps Server** | **Organizations**, **Repositories**, and **Projects** |
| **Jira**, **Jira Server / Data Center**, **Linear** | **Projects** |

A selected item is visible. Hiding an organization also hides its repositories, which show *Hidden with its organization* and cannot be selected on their own. A hidden project leaves the issue lists but stays in the project pickers. A project that has not returned any issues yet may be missing from the dialog's list.

Hidden items are left out of Todo, the issue and pull request lists, and the pickers. Tasks and branches already linked to a hidden item keep working. Kepler saves the choice on your GitKraken account, so it follows you to other machines where you sign in.

***

## More than one account of the same provider

You can connect several accounts of the same provider: two GitHub accounts, a work Jira site and a personal one. To connect another account of a cloud provider, click **Add account** on its row. Each connected provider lists its accounts under **Accounts**, and each account has two independent controls:

| Control | What it changes | How far it reaches |
|---|---|---|
| **Read issues and pull requests from this account** | Whether Kepler reads this provider's issues and pull requests from the account. Every account starts selected, and at least one must stay selected | Kepler only |
| **Set as primary** / **Primary** | The provider's primary account | Everywhere: other Kepler windows, the `gk` CLI, and GitKraken Desktop |

How Kepler reads and uses the accounts:

- Kepler reads from every selected account. Lists show the issues of all of them, and Kepler acts on each issue through the account that read it. Selecting or clearing an account leaves the primary as it is.
- To stop reading a provider in the current [profile](/kepler/kepler-profiles), turn off **Read issues and PRs in this profile** on its row. The row reads **Reads paused**, and the provider's items leave Todo and the pickers until you turn it back on.
- Agents use the primary account by default. For new Claude Code and Codex sessions, you can pick another connection in [GitKraken MCP connection](/kepler/settings-integrations#gitkraken-mcp-connection), at the top of the **Issues and pull requests** section. **Use account defaults** keeps the primary. Each profile keeps its own choice, and other agents use their own MCP configuration.
- An account that fails to sign in says what to do in its entry under **Accounts**: clear its checkbox to stop the failed reads, or disconnect it and connect it again with **Add account**. On Todo, the sign-in warning for such a provider offers **Review accounts**, which opens the provider's row in Settings.

The accounts Kepler reads from also authenticate Git. When you start work on an issue in a repository you have never cloned, Kepler clones that repository with the same connection it reads through. See [Pull Request Integrations](/kepler/pull-request-integrations) for which hosts this covers and what happens on the hosts it does not.

**Linear connections stay separate by workspace.** Each Linear account's entry shows the Linear workspace it was granted. Connections to different workspaces are separate accounts, each reading only its own workspace's issues.

***

## Disconnect a provider

Click **Disconnect** on the provider's row in **Settings → Integrations** and confirm.

Disconnecting affects more than Kepler: it removes the connection from your GitKraken account, so the `gk` CLI and GitKraken Desktop lose it too.

When a provider has several accounts, each account under **Accounts** has its own **Disconnect**, and the **Disconnect account?** confirmation names the account. Your other accounts of that provider stay connected. Disconnecting the last account disconnects the provider, with its saved filters and its rows in your lists.

Disconnecting a self-hosted server whose token is kept on this device only removes the token from this device alone. Your GitKraken account and your other devices are not affected.

You can reconnect at any time.

***

## What Kepler reads from an issue

When an issue becomes a task, Kepler attaches what it read, so the agent starts with that context instead of asking for it. Kepler reads these fields from the issue:

| Field | Notes |
|---|---|
| **Identifier** | The issue key or number: `GK-1234` for Jira, `DRE-2` for Linear, a number for GitHub, GitLab, and Azure DevOps |
| **Title** | |
| **Description** | The issue body, or an Azure DevOps field such as **Repro Steps** on a Bug, labeled with its name |
| **Issue type** | The provider's own type, such as a Jira issue type |
| **Author** | When the provider reports one |
| **Assignees** | |
| **Status** | The issue's current state, in the provider's own words, such as Jira's *To Verify* |
| **Last updated** | When the issue was last updated |
| **Labels** | The provider's own labels, shown as badges in issue previews |
| **Project or board** | Jira projects, Linear teams, Azure DevOps areas. Git hosts attach issues to a repository instead |
| **Iteration or sprint** | Azure DevOps iterations and Jira sprints. A Jira issue carried across sprints keeps them all |
| **Repository** | Name, owner, and host, for the git hosts |
| **URL** | Used by the open control, which names the provider: **Open on GitHub**, **Open on Jira**, and so on |

Kepler does not read an issue's priority field, due date, Trello checklist, or Linear cycle. An agent can still find these by opening the issue's URL itself, but Kepler does not deliver them as attached context.

Kepler reads an issue's milestone on GitHub, GitHub Enterprise, GitLab, GitLab Self-Hosted, and Linear, so Todo can group and filter by **Milestone**. See [Arranging Your Work](/kepler/arranging-your-work).

Todo's **Priority** grouping and filter come from labels instead: a label such as `P1`, `priority: high`, `blocker`, or `critical` sets the level, and the most urgent label wins. Jira and Linear keep priority in a field Kepler does not read, so their issues show as **Unprioritised** unless a label sets a priority. See [Arranging Your Work](/kepler/arranging-your-work).

Jira and Azure DevOps descriptions keep their headings, code blocks, and tables in Kepler's previews and in the agent's context.

Images embedded in an issue's description, including Jira and Azure DevOps attachments, display in Kepler's issue previews, from self-hosted servers too. The agent receives the description as text: Kepler does not pass the attachments or images themselves.

### Comments

When you open an issue in a reader, either the task panel's side pane or the issue's pane on the task page, a **Comments** section under the summary shows its discussion. Kepler reads comments for **GitHub**, **GitHub Enterprise**, **GitLab**, **GitLab Self-Hosted**, **Jira**, and **Jira Server / Data Center**. For other providers, the section says that comments for that provider are not available in Kepler yet.

Kepler shows up to the newest 100 comments, newest at the bottom. **Show earlier comments** shows older ones, and **Refresh comments** reads the discussion again. Comments are for you to read: Kepler does not attach them to the task or pass them to the agent.

### Which issues Kepler lists

Kepler lists open work. An issue that is finished or canceled in its tracker (a Linear issue in *Done* or *Canceled*, for example) leaves **Todo** and the issue pickers. An issue already attached to a task keeps showing on that task with its real state, finished or not.

A Todo view has 2 scopes, set in its **View** menu under **Scope**:

- **Mine**: the issues related to you, across every organization you belong to.
- **All**: also adds the open issues of the repositories added to Kepler on GitHub, GitHub Enterprise, GitLab, and GitLab Self-Hosted. On other providers, it lists the same issues as **Mine**.

Under **All**, **Repos** and **Updated** narrow the view by repository and by how recently each issue was updated. **All repos in Kepler** skips a very large repository and says so, with **Choose repos** to add it anyway.

Under **Mine**, each provider reports a different set of issues related to you:

| Provider | Issues Todo lists |
|---|---|
| **GitHub**, **GitHub Enterprise** | Yours, assigned to you, or mentioning you |
| **GitLab**, **GitLab Self-Hosted**, **Azure DevOps**, **Azure DevOps Server** | Yours or assigned to you |
| **Jira**, **Jira Server / Data Center**, **Linear**, **Trello**, **Asana** | Assigned to you |

An issue listed only because you were mentioned is marked **Mentioned**, so you can tell it apart from work that is yours. Under **All**, the **Your role** filter also offers **Not mine**.

<figure style="text-align:center">
  <a href="/wp-content/uploads/todo-scope-tooltip-oct-2026-v4@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/todo-scope-tooltip-oct-2026-v4@2x.png" class="help-center-img img-bordered" alt="The top of Todo's View menu, with List selected in its layout switch and All picked in the Mine or All scope. The line under it reads Kepler repos, last 90 days, followed by the Repos (All) and Updated (90 days) rows.">
  </a>
  <figcaption style="text-align:center; color:#888">A Todo view's scope, set in its View menu.</figcaption>
</figure>

To find issues to add to a task, the issue list on a task's **Resources** screen has its own scope menu: **Related to me**, **All in my repos** (the open issues in the repositories added to Kepler), or **All visible**.

For GitHub and Azure DevOps, **All visible** reads every issue across your organizations, including repositories you can read outside them, such as ones where you are an outside collaborator. It loads more slowly. Jira and Linear show only your issues there until you pick a project or a team:

- **Jira**: when the issue list shows Jira alone, a project picker appears, starting with **All projects**. Pick a project to see every open issue in it. Kepler remembers the pick for each Jira connection.
- **Linear**: when the issue list shows Linear alone, a team picker and a **Project** picker appear. Pick a team, a Linear project, or both, to see every open issue in them, whoever it is assigned to. The **Project** picker lists your Linear workspace's projects with their state, closed ones included.

<!-- TODO(screenshot): New — ade-linear-project-picker-01: the Add to this task dialog on its Issues tab with Linear selected and the Project picker open on All projects and the workspace's projects, each with its state. -->

**A Linear issue synced with GitHub shows once.** When Linear's GitHub Issues sync keeps a two-way copy of a Linear issue on GitHub, Kepler lists the pair as one row, the Linear issue. The pair shares one task history, so a task started from either copy is the issue's task. Pairing works for GitHub.com and GitHub Enterprise Cloud.

When you start work from the Linear issue, Kepler uses the repository of its GitHub copy if exactly one repository you have in Kepler matches it.

***

## Where your issues turn up

Your issues appear in 3 places:

| Surface | What it gives you |
|---|---|
| [The Kepler interface](/kepler/kepler-interface) | A **Todo** view lists your issues across every connected tracker, grouped and filtered how you like |
| [Actions](/kepler/actions) | The **Action** button on a row hands the issue to an agent with its context attached. Running an Action on an issue that has no task also turns it into a task |
| [Tasks and Resources](/kepler/tasks-and-resources) | An issue is a resource on a task, so you can attach one to work that already exists |

The **Issue type**, **Label**, **Project**, and **Status** filters use your provider's own terms, not Kepler's. Azure DevOps and Jira issues also filter by **Iteration** and **Sprint**, each named the way its tracker names it.

Kepler recognizes an issue from its URL when you paste or attach one, including these work item URLs:

- **GitLab** work items, at `/-/work_items/<number>` in a project. A group-level work item stays a plain link.
- **Azure DevOps** work items, at `/<organization>/<project>/_workitems/edit/<number>` or at the organization level, `/<organization>/_workitems/edit/<number>`.

**Search by key or link.** In the issue list of a task's **Resources** screen, type a Jira or Linear issue key, such as `OPS-42`, or paste a Jira Cloud, Jira Server / Data Center, Linear, or Azure DevOps work item link. Kepler finds that issue in its tracker, whatever its state, even when it is not in the list. A Jira Server / Data Center link resolves when it points at an installation you have connected.

**Jira keys in commits and branches.** With Jira or Jira Server / Data Center connected, Kepler links Jira issue keys in commit messages and branch names, so `OPS-42` in a commit message links to that issue. Right-click a commit in a worktree's commit list for **Open issue *key*** and **Copy issue URL for *key*** (see [Review What a Coding Agent Changed](/kepler/review-changes#the-changes-panel)), and the **Worktrees and branches** page shows the keys as chips on branch and worktree rows (see [Repository Settings](/kepler/settings-repositories#worktrees-and-branches)). Only Jira keys are linked this way.

**Jira issues Kepler can no longer find.** When Kepler refreshes a task's Jira or Jira Server / Data Center issue link, and the site the link points to answers that the issue is not there, the link shows a dimmed **Unavailable** on its chip and card. Its tip reads *It may have been deleted, or you may no longer have access to it.* The link keeps its last state until a later read finds the issue again. A read that gets no answer, such as one whose sign-in is rejected, does not mark the link. An issue already marked **Deleted** stays **Deleted**.

**Add from the list with the keyboard.** In the issue list on the **Resources** screen, the arrows move between rows, and **Space** or **Enter** selects the row. Selected issues go onto the task when you click **Save changes**. **Show preview** in the screen's header shows the focused row beside the list. See [Picking issues and pull requests](/kepler/tasks-and-resources#picking-issues-and-pull-requests).

**Paste a link on the Links tab.** An issue URL pasted on the **Links** tab of the **Resources** screen is looked up and added as that issue, with **Add as plain link** to keep it a plain link. See [Pasting an issue link](/kepler/tasks-and-resources#pasting-an-issue-link).

**Paste a link into a prompt.** Paste an issue or pull request URL into a session's or a new task's composer and it becomes a link chip, which Kepler attaches to the task when you send. See [Sending a prompt](/kepler/agent-sessions#sending-a-prompt).

### Close, reopen, or delete a GitHub issue

You can change a GitHub.com issue's state without leaving Kepler. Click **Manage GitHub issue**, the pencil after the issue's title in its panel header or side-pane reader, or open the menu on a linked issue's card:

- **Close issue** asks for a **Closing reason**: **Completed** or **Not planned**.
- **Reopen issue** opens a closed issue again.
- **Delete issue** removes the issue from GitHub for everyone, after you confirm. A deleted issue reads **Deleted** in Kepler.

Closing keeps the discussion and lets you reopen the issue later, so close an issue unless you need it gone.

<figure style="text-align:center">
  <a href="/wp-content/uploads/github-issue-manage-nov-2026-v2@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/github-issue-manage-nov-2026-v2@2x.png" class="help-center-img img-bordered" alt="The side panel header of GitHub issue #42, Gift card codes are case-sensitive at checkout, with its Manage GitHub issue button (a pencil after the title) open on a menu of Close issue and Delete issue.">
  </a>
  <figcaption style="text-align:center; color:#888">The Manage GitHub issue menu on an open issue.</figcaption>
</figure>

Agents can change issues too, as one of your connected accounts: they create, edit, and delete issues on GitHub, GitHub Enterprise, GitLab, Jira, Azure DevOps, and Linear, cards on Trello, and tasks on Asana. For Linear, Trello, and Asana, the account must be connected in **Settings → Integrations**. For Asana, **Read issues and PRs in this profile** must also be on.

Deleting an issue, card, or task always asks you first. Its approval card has only **Approve** and **Deny**, so you cannot approve a delete in advance.

Trello deletes a card permanently. Linear and Asana move the item to their trash, where it can be restored for 30 days. A deleted Linear, Trello, or Asana item reads **Deleted** on the task. See [What an agent can do with a task's resources](/kepler/tasks-and-resources#repositories-and-actions).

---
