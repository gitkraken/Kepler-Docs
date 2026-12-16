---
title: Pull Request Integrations in Kepler
description: "Kepler lists the pull requests you authored and the ones waiting on your review, from cloud or self-hosted Git hosts, matched to your worktrees."
post_date: "2026-06-09 17:11:42"
post_excerpt: "Kepler lists the pull requests you authored and the ones waiting on your review, from cloud or self-hosted Git hosts, matched to your worktrees."
product: Kepler
feature: Pull Request Integrations
content_type: how-to
audience: developer
plan_required: all
os_support: [Windows, macOS, Linux]
git_hosts: [github, github-enterprise, gitlab, gitlab-self-managed, bitbucket, bitbucket-data-center, azure-devops, azure-devops-server]
integrations: [github, github-enterprise, gitlab, gitlab-self-managed, bitbucket, bitbucket-data-center, azure-devops, azure-devops-server]
hosted_variant: both
status: preview
last_verified: 2026-12
llms_include: true
tags: [integrations, pull-requests, github, gitlab, bitbucket, bitbucket-data-center, azure-devops, self-hosted, worktrees, accounts, settings]
taxonomy:
  category: kepler
custom_fields:
    nav_category: "kepler-integrations"
    nav_label: "Pull Request Integrations"
    nav_order: 40
    nav_parent: "kepler-integrations"
    page_type: "content"
    card_icon: "git-pull-request"
    card_color: "green"
    card_description: "Bring pull requests from your Git hosts, cloud or self-hosted, into one list"
    rank_math_description: "Kepler lists the pull requests you authored and the ones waiting on your review, from cloud or self-hosted Git hosts, matched to your worktrees."
---
<kbd>Last updated: December 2026</kbd>

Connect a Git host to Kepler by GitKraken to see the pull requests you authored, and the ones waiting on your review, in [the Kepler interface](/kepler/kepler-interface). Kepler also matches each pull request to your existing worktrees, so a branch you are working on shows its pull request wherever the branch appears.

You manage providers in the **Issues and pull requests** section of **Settings → Integrations**.

<figure style="text-align:center">
  <a href="/wp-content/uploads/provider-integrations-oct-2026-v4@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/provider-integrations-oct-2026-v4@2x.png" class="help-center-img img-bordered" alt="The Issues and pull requests section of Settings › Integrations, with GitKraken MCP connection set to Use account defaults and the providers not yet connected offering Connect. Azure DevOps and GitHub read Connected, each with Read issues and PRs in this profile turned on, Everything visible, and a checkbox per account under Accounts: Alex Lee (Primary) and Alex Lee (Contoso) for Azure DevOps, and alex-lee for GitHub.">
  </a>
  <figcaption style="text-align:center; color:#888">Issues and pull requests, in Settings → Integrations.</figcaption>
</figure>

Each connected Git host has a visibility line under its row. The line reads **Everything visible**, or shows how many items you have hidden. To leave organizations or repositories out of Todo, the lists, and the pickers, click **Choose what's visible…**. See [Choose what Kepler brings in](/kepler/issue-tracker-integrations#choose-what-kepler-brings-in).

***

## Hosts Kepler can read pull requests from

Of Kepler's 13 providers, 8 return pull requests:

| Provider | Also returns issues |
|---|---|
| **GitHub** | Yes |
| **GitHub Enterprise** | Yes |
| **GitLab** | Yes |
| **GitLab Self-Hosted** | Yes |
| **Azure DevOps** | Yes |
| **Azure DevOps Server** | Yes |
| **Bitbucket** | No |
| **Bitbucket Data Center** | No |

Bitbucket and Bitbucket Data Center do not appear in issue filters.

The other 5 providers (Jira, Jira Server / Data Center, Linear, Trello, and Asana) return issues only. See [Issue Tracker Integrations](/kepler/issue-tracker-integrations).

Kepler supports self-hosted instances. **GitHub Enterprise**, **GitLab Self-Hosted**, **Azure DevOps Server**, and **Bitbucket Data Center** read pull requests and merge requests the same way their cloud counterparts do. Which fields come back depends on your server's version.

You connect a self-hosted instance inside Kepler with its address and a personal access token. See [Connect a self-hosted instance](#connect-a-self-hosted-instance). Your machine needs to be able to reach the server. Kepler trusts the certificates in your operating system's certificate store, so a server signed by your company's own certificate authority works without extra setup.

Kepler shows GitLab merge requests as pull requests, in the same list.

***

## Connect a Git host

To connect a cloud Git host (**GitHub**, **GitLab**, **Bitbucket**, or **Azure DevOps**), follow these steps:

1. Open **Settings → Integrations**.
2. Find the provider in **Issues and pull requests** and click **Connect**.
3. Authorize Kepler on GitKraken's website, which opens in your browser.
4. Return to Kepler, where the provider shows a **Connected** badge.

Integrations belong to your GitKraken account, not to this copy of Kepler, so a provider you connect here is also available to the `gk` command-line interface (CLI) and GitKraken Desktop. To manage integrations, sign in to a GitKraken account.

If your browser did not open, copy the **Connection link** from the dialog Kepler shows while you authorize, and open it in a browser yourself. Each link works once, so **Try again** makes a new one. The dialog closes by itself once the connection appears. **Reconnect** uses the same dialog.

<!-- TODO(verify): the browser-side steps and the scopes each cloud provider asks for live on GitKraken's website (see help.gitkraken.com/gk-dev/gk-dev-integrations), outside the Kepler repo. Confirm the live browser connect steps and provider scopes for GitHub, GitLab, Bitbucket, and Azure DevOps with the web team. -->

### Connect a self-hosted instance

**GitHub Enterprise**, **GitLab Self-Hosted**, **Azure DevOps Server**, and **Bitbucket Data Center** connect inside Kepler with a personal access token rather than through the browser:

1. Open **Settings → Integrations**.
2. Find the provider in **Issues and pull requests** and click **Connect**. The **Connect *provider*** dialog opens.
3. In **Server URL**, enter the server's address, including the port and installation path when your server uses them.
4. In **Personal access token**, paste a token with access to the repositories you need.
5. To keep the server URL and the token on this device, select **Keep PAT on this device only**. Kepler then never sends them to GitKraken, and the connection is not available on your other devices or in other GitKraken products.
6. Click **Save connection**.

The address must be `http` or `https`, without credentials, a query, or a fragment. Kepler checks the token against the server from your machine and saves it on this device. Unless you kept it on this device only, Kepler also adds the connection to your GitKraken account. The dialog reports how the check went:

| Message | What it means |
|---|---|
| *Credentials verified with the server.* | The server accepted the token |
| *Credentials saved. Unable to verify the server certificate. Check its TLS configuration.* | Kepler saved the token but could not verify the server's certificate |
| *Credentials saved without verification. Unable to reach the server.* | Kepler saved the token without checking it |
| *The server refused this token. Check its value and permissions.* | Fix the token and save again |

Until Kepler finishes syncing the connection to your account, the provider's row shows **Cloud sync pending**, and you cannot make that connection the primary. If Kepler cannot reach GitKraken, it retries when you refresh your providers.

Once connected, a self-hosted provider lists each server on its own row, with a storage chip, **Set as primary**, **Replace PAT**, and **Disconnect**. Each server keeps its own repositories and pull requests:

- To connect another server, click **Add connection** on the provider's row.
- To renew an expired or rejected token, click **Replace PAT** on that server's row.
- To move a server's token between your GitKraken account and this device, click its storage chip (**GitKraken account** or **This device only**) and choose **Keep PAT on this device only** or **Store PAT in GitKraken account**. A connection kept on this device only cannot be set as primary.
- To make a server the provider's default connection, click **Set as primary**.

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

A provider's row can show a warning:

- **Sign-in expired**: the token needs refreshing. Kepler tries to refresh it by itself; **Reconnect** refreshes it by hand.
- **Cannot connect to server**: the integration is still connected, but Kepler could not reach the server. Instead of reconnecting, check that the server is up and reachable from your network or VPN.
- An organization named under the row: that organization refuses Kepler's access, such as a GitHub organization that restricts OAuth apps. Kepler leaves out only that organization's items.

See [Issue Tracker Integrations](/kepler/issue-tracker-integrations) for the warnings in full.

***

## Cloning a repository for a pull request

When you start work on a pull request from a repository you have never cloned, Kepler first clones the repository into your **Repositories folder** (**Settings → Repositories**). How the clone signs in depends on the host:

| Host | How the clone authenticates |
|---|---|
| **GitHub**, **GitHub Enterprise** | Your connected account's token |
| **GitLab**, **GitLab Self-Hosted** | Your connected account's token |
| **Bitbucket**, **Bitbucket Data Center**, **Azure DevOps**, **Azure DevOps Server** | Your own Git credentials |

A self-hosted repository clones through the account connected to that server. When a provider has more than one account, the clone uses one of the accounts Kepler reads from.

Kepler does not write the token into the clone's `.git/config` or the remote's URL.

If Kepler has no usable token for the host, the clone uses your own Git credential helper. Kepler cannot prompt you for Git credentials, so with no credential helper the clone fails. To fix it, sign in with a Git credential helper (for example, `gh auth login`) or use an SSH URL, then try again.

***

## More than one account of the same provider

You can connect several accounts of the same provider. To connect another account of a cloud provider, click **Add account** on its row. Each connected provider lists its accounts under **Accounts**, and each account has two independent controls:

| Control | What it changes | How far it reaches |
|---|---|---|
| **Read issues and pull requests from this account** | Whether Kepler reads this provider's pull requests and issues from the account. Every account starts selected, and at least one must stay selected | Kepler only |
| **Set as primary** / **Primary** | The provider's primary account | Everywhere: other Kepler windows, the `gk` CLI, and GitKraken Desktop |

How Kepler reads and uses the accounts:

- Kepler reads from every selected account. Lists show the pull requests of all of them, and Kepler acts on each pull request through the account that read it. Selecting or clearing an account leaves the primary as it is.
- To stop reading a provider in the current [profile](/kepler/kepler-profiles), turn off **Read issues and PRs in this profile** on its row. The row reads **Reads paused**, and the provider's items leave Todo and the pickers until you turn it back on.
- Agents use the primary account by default. For new Claude Code and Codex sessions, you can pick another connection in [GitKraken MCP connection](/kepler/settings-integrations#gitkraken-mcp-connection), at the top of the **Issues and pull requests** section. **Use account defaults** keeps the primary, and other agents use their own MCP configuration.
- An account that fails to sign in says what to do in its entry under **Accounts**: clear its checkbox to stop the failed reads, or disconnect it and connect it again with **Add account**.

***

## Disconnect a provider

Click **Disconnect** on the provider's row in **Settings → Integrations** and confirm.

<figure style="text-align:center">
  <a href="/wp-content/uploads/disconnect-provider-aug-2026-v2@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/disconnect-provider-aug-2026-v2@2x.png" class="help-center-img img-bordered" alt="GitHub's row in Settings › Integrations, with its Connected badge, Disconnect and Reconnect.">
  </a>
  <figcaption style="text-align:center; color:#888">A connected provider's row.</figcaption>
</figure>

Disconnecting affects more than Kepler: it removes the connection from your GitKraken account, so the `gk` CLI and GitKraken Desktop lose it too.

When a provider has several accounts, each account under **Accounts** has its own **Disconnect**, and the **Disconnect account?** confirmation names the account. Your other accounts of that provider stay connected. Disconnecting the last account disconnects the provider, with its saved filters and its rows in your lists.

Disconnecting a self-hosted server whose token is kept on this device only removes the token from this device alone. Your GitKraken account and your other devices are not affected.

You can reconnect at any time.

***

## How pull requests attach to worktrees

Kepler matches a pull request to a worktree by its branch, so a branch shows its pull request, even after the pull request merges.

### Auto-attaching a matched pull request

When you open a pull request outside Kepler (with `gh` in a terminal, from GitKraken Desktop, or on the web), Kepler attaches it to the task for you. The pull request then behaves like one you attached yourself: it appears in the task's resources, and the agent receives it as context. See [Tasks and Resources](/kepler/tasks-and-resources).

Kepler attaches only an open pull request that is yours, from a branch that matches a worktree's branch on an active task in the same repository. To link a teammate's pull request, attach it yourself.

Kepler never removes or replaces a link. Several active tasks can share one pull request.

***

## What Kepler reads from a pull request

Kepler reads these fields from a pull request:

| Field | Notes |
|---|---|
| **Number and title** | |
| **Description** | The pull request body |
| **State** | **Open**, **Draft**, **Merged**, or **Closed**. A GitHub.com pull request in the merge queue reads **Queued**, in amber |
| **Repository** | Name, owner, and host |
| **Author** | When the provider reports one. A row shows **Yours** for a pull request you authored, and **Review** for someone else's |
| **Head and base branch** | When the provider reports them |
| **Fork** | Whether the head branch lives on a fork, and where |
| **Created at** | |
| **Checks and review** | Shown on an open or draft pull request's chip in a task panel: failing, pending, or passing checks, and an approved review |
| **URL** | Used by the open control, which names the provider: **Open on GitHub**, **Open on Bitbucket**, and so on |

<!-- TODO(verify): at v0.16.0 Kepler's pull request data also carries reviewers, assignees, mergeability, and when it was last updated, which the table above does not list (checks and the review decision are answered by v0.19.0). Confirm which of these Kepler shows or hands to the agent before adding them. Also confirm with engineering what supplies review comments and the diff to a Review or Address Feedback run before documenting them. -->

A merged pull request keeps its description and author for as long as a task, archived or not, still links it.

Images embedded in a pull request's description display in Kepler's previews, including on GitHub Enterprise, GitLab Self-Hosted, and Azure DevOps Server.

***

## Where your pull requests turn up

Your pull requests appear in 4 places:

| Surface | What it gives you |
|---|---|
| [The Kepler interface](/kepler/kepler-interface) | A **Todo** view lists the pull requests related to you on each connected host, or every open one in the repositories added to Kepler |
| [Actions](/kepler/actions) | The **Action** button hands the pull request to an agent. **Review** and **Address Feedback** are the 2 built-in Actions for pull requests, and Kepler picks one based on who authored the pull request |
| [Review What a Coding Agent Changed](/kepler/review-changes) | Reading the diff and the commits behind a pull request |
| [Tasks and Resources](/kepler/tasks-and-resources) | A pull request is a resource on a task, so you can attach one to work that already exists |

**Todo's scope.** A Todo view's **View** menu sets its **Scope**: **Mine**, the work related to you, or **All**, which adds the open pull requests of the repositories added to Kepler on every Git host. See [Which issues Kepler lists](/kepler/issue-tracker-integrations#which-issues-kepler-lists).

Under **Mine**, each provider reports a different set of pull requests related to you, so Todo lists these from each:

| Host | Pull requests Todo lists |
|---|---|
| **GitHub**, **GitHub Enterprise** | Yours, assigned to you, or ones you review |
| **GitLab**, **GitLab Self-Hosted**, **Azure DevOps**, **Azure DevOps Server**, **Bitbucket Data Center** | Yours or awaiting your review |
| **Bitbucket** | Yours, or awaiting your review in your workspaces and repositories added to Kepler |

The pull request list on a task's **Resources** screen has its own scope menu: **Related to me** or **All in my repos**.

**Review requests come from every host.** Pull requests waiting on your review show up from every Git host. On a large Bitbucket workspace, review requests can take a while to appear.

**Lists stay current while you look at them.** Pull request and issue lists refresh while they are on screen, and again when you come back to the window. When one provider fails to load, the others keep loading, and the failed provider's last loaded pull requests stay in the list.

**A failing provider is named, with its fix.** When a connected provider's read fails, Todo, the **Resources** screen's lists, and a link preview show a warning that names the provider and the fix, such as *Sign in to GitHub again to load its work.* Each warning offers one fix:

| What went wrong | The fix offered |
|---|---|
| The sign-in needs renewing | **Reconnect**, or **Reconnect in settings** for a self-hosted provider, which needs a new token. For a cloud provider with several accounts, **Review accounts** opens the provider's row in **Settings → Integrations** |
| The provider refused part of the request, so some organizations or repositories are missing | **Open settings** |
| Rate limiting, an unreachable server, an unreadable answer, or a temporary problem | **Retry** |

On Todo, each warning also has **Filter out *provider***, which hides that provider from the Todo view so it stops reporting the failure. To show the provider again, clear it in the view's **Provider** filter.

Rows kept from the last good load show a cloud mark on their provider chip.

<figure style="text-align:center">
  <a href="/wp-content/uploads/todo-provider-failure-oct-2026-v4@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/todo-provider-failure-oct-2026-v4@2x.png" class="help-center-img img-bordered" alt="Todo when GitHub refuses its sign-in: Unable to load your work, over a warning that reads Sign in to GitHub again to load its work, with a Reconnect button and, beside it, a crossed-out eye button, Filter out GitHub.">
  </a>
  <figcaption style="text-align:center; color:#888">Todo names a provider whose sign-in failed and offers Reconnect, or Filter out.</figcaption>
</figure>

**The pull request picker says why its list is empty.** When you add a pull request from the **Resources** screen, the picker explains an empty list:

- If the **Linked work** filter hides pull requests, the picker says how many it hides and which filter hides them, and offers **Show all**.
- If no connected provider can list pull requests, the picker reads **Connect your code host** and lists the providers that can fill the tab, each with **Connect**.

The **Linked work** filter defaults to **No active task**, which shows pull requests with no task or with archived tasks only. A task counts as active until you archive it, so Done and on-hold tasks count. To see every pull request, choose **Any**.

A row with task history carries a badge that says how many tasks it belongs to, and whether they are archived.

When nothing you have connected can list issues or pull requests, **Add issue** and **Add PR** in the **New task** composer open on a connect view, **Connect where your work lives**. Connect each provider you use, then click **Continue**. On the **Resources** screen, an empty list offers **Connect your code host** or **Connect your issue tracker** instead.

You can also start work on a pull request from GitLens or GitKraken Desktop. See [Create a task](/kepler/create-task).

### Create and manage pull requests

Kepler opens your Git host's page for a new pull request, and on GitLab, Bitbucket, and Azure DevOps it can also create the pull request itself. Once a pull request exists, you can merge or close it from Kepler on every Git host.

**Open a pull request from a task panel.** Push the branch, then click **Create** on the **Pull request** step of a Dashboard task panel's [ship line](/kepler/review-changes#the-ship-line). Kepler opens your host's new pull request page in your browser. If the branch is not on the remote yet, click **Publish** first. An agent can also open the pull request for you. See [Opening a pull request](/kepler/review-changes#opening-a-pull-request).

**Create one in Kepler on GitLab, Bitbucket, or Azure DevOps.** On GitLab, GitLab Self-Hosted, Bitbucket, Bitbucket Data Center, Azure DevOps, and Azure DevOps Server, follow these steps:

1. Open the task's **Resources** screen on its **Pull requests** tab.
2. Pick the provider in the provider filter, then click **Create pull request** beside it (**Create merge request** on GitLab).
3. Pick the repository (the **Project** on GitLab), and click **Next**. Each entry names the account Kepler creates the pull request with.
4. Choose the source and target branches, and add a title and a description.
5. In **Link to task**, pick the task Kepler attaches the new pull request to. It starts on the task whose **Resources** screen you opened. To leave the pull request out of a task, choose **None**. On Bitbucket Data Center, this field is at the top of the dialog.
6. On GitLab, Bitbucket Data Center, and Azure DevOps, select **Create as a draft** to open it as a draft. The option shows only when the host lets the selected account open a draft. On Azure DevOps, the dialog says why when it doesn't.
7. Create the pull request.

On Azure DevOps, creating and changing pull requests needs an account connected with **Connect**, not a personal access token.

<figure style="text-align:center">
  <a href="/wp-content/uploads/ade-gitlab-create-mr-dec-2026-v2@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/ade-gitlab-create-mr-dec-2026-v2@2x.png" class="help-center-img img-bordered" alt="The Resources screen on its Pull requests tab with GitLab picked, beside Create merge request, Related to me, Any state and No active task. The Create merge request dialog is open over it, with Project set to acme/acme-web · alex-lee and the Next button enabled.">
  </a>
  <figcaption style="text-align:center; color:#888">Creating a GitLab merge request from the Pull requests tab.</figcaption>
</figure>

To change a pull request, open its **Pull request actions** (**⋮**) menu: in the pull request's panel header or link preview, on its row on the **Resources** screen, or by right-clicking its chip or its link in a conversation. The menu lists only what the host allows now, and Kepler asks you to confirm the one you pick:

| Host | Actions |
|---|---|
| **GitHub**, **GitHub Enterprise** | **Mark ready for review** (on a draft), **Merge pull request** (or **Add to merge queue**), **Convert to draft**, **Close pull request**, **Reopen pull request**, **Reviews and threads**, **Manage review requests** |
| **GitLab**, **GitLab Self-Hosted** | **Merge** (or **Add to merge train**), **Close merge request**, **Reopen merge request**, **Delete merge request**. GitLab Self-Hosted also offers **Edit merge request** |
| **Bitbucket** | **Merge pull request**, **Decline pull request**. A declined pull request cannot be reopened |
| **Bitbucket Data Center** | **Merge pull request**, **Decline pull request**, **Reopen pull request**, **Delete pull request** |
| **Azure DevOps**, **Azure DevOps Server** | **Complete pull request**, **Publish for review** (on a draft) or **Convert to draft**, **Abandon pull request**, **Reactivate pull request**. Converting to draft clears the reviewer votes |

A merge that is not possible yet shows as a locked row that says why, such as **Draft** or **Blocked**. On a GitHub draft that you can mark ready, the locked row points you to **Mark ready for review**. To change a GitHub pull request's title or description, use GitHub.

<figure style="text-align:center">
  <a href="/wp-content/uploads/github-pr-manage-nov-2026-v5@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/github-pr-manage-nov-2026-v5@2x.png" class="help-center-img img-bordered" alt="The panel of pull request #51, Apply discounts before tax in the cart total, with its Pull request actions (⋮) menu open on Merge pull request, Convert to draft, Close pull request, Reviews and threads and Manage review requests.">
  </a>
  <figcaption style="text-align:center; color:#888">The actions GitHub allows on an open pull request.</figcaption>
</figure>

**Review a GitHub pull request in Kepler.** On GitHub and GitHub Enterprise, two items in the **Pull request actions** menu open dialogs. Kepler asks you to confirm each change in them before it sends it:

- **Reviews and threads** submits a **Comment**, **Approve**, or **Request changes** review. In the same dialog, **Dismiss review** dismisses an approving or changes-requested review, and **Reply**, **Resolve**, and **Reopen** act on review threads. If you authored the pull request, you can only comment. On a closed pull request, you can still answer threads, but not submit or dismiss a review. If you have a pending review on GitHub, submit or discard it there first.
- **Manage review requests**, on an open pull request, lists the pending requests with **Remove request** and **Re-request review**. To ask someone new, search under **Find reviewers** and click **Request review**. Teams are available only on organization repositories.

<figure style="text-align:center">
  <a href="/wp-content/uploads/ade-github-pr-reviews-dialog-dec-2026-v2@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/ade-github-pr-reviews-dialog-dec-2026-v2@2x.png" class="help-center-img img-bordered" alt="The Reviews and threads dialog for acme/acme-web #53, with Comment, Approve and Request changes above Review summary and Submit review. Submitted reviews lists jo-park Approved with Dismiss review, and Review threads shows an open thread on src/products/WishlistButton.tsx:18 with Reply and Resolve.">
  </a>
  <figcaption style="text-align:center; color:#888">Reviews and threads on a GitHub pull request.</figcaption>
</figure>

---
