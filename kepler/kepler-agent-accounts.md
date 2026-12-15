---
title: Agent Accounts and Usage in Kepler
description: "Claude Code, Codex, GitHub Copilot, Auggie, and Grok Build can each hold several accounts in Kepler, and a session can move between them at a usage limit."
post_date: "2026-11-11 04:08:47"
post_excerpt: "Claude Code, Codex, GitHub Copilot, Auggie, and Grok Build can each hold several accounts in Kepler, and a session can move between them at a usage limit."
product: Kepler
feature: Agent Sessions
content_type: how-to
audience: developer
plan_required: all
os_support: [Windows, macOS, Linux]
git_hosts: [generic]
integrations: [claude-code, codex, copilot, auggie, grok, antigravity]
hosted_variant: both
status: preview
last_verified: 2026-12
llms_include: true
tags: [accounts, multiple-accounts, sign-in, usage-limits, context-window, account-colors]
taxonomy:
  category: kepler
custom_fields:
    nav_category: "kepler-working-in-kepler"
    nav_label: "Agent Accounts and Usage"
    nav_order: 40
    nav_parent: "kepler-working-in-kepler"
    page_type: "content"
    card_icon: "users"
    card_color: "blue"
    card_description: "Several accounts of one agent, browser sign-in, and usage indicators"
    rank_math_description: "Claude Code, Codex, GitHub Copilot, Auggie, and Grok Build can each hold several accounts in Kepler, and a session can move between them at a usage limit."
---
<kbd>Last updated: December 2026</kbd>

In Kepler by GitKraken, sign in to your agents, run more than one account of the same agent, and track how much of each account's context window and plan you have used.

## Several accounts for one agent

Claude Code, Codex, GitHub Copilot, Auggie, and Grok Build can each have more than one signed-in account. To manage an agent's accounts, open **Settings → Agents → Your agents**, click the agent to open its own page, and find **Accounts**:

<figure style="text-align:center">
  <a href="/wp-content/uploads/agent-accounts-oct-2026-v5@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/agent-accounts-oct-2026-v5@2x.png" class="help-center-img img-bordered" alt="Claude Code's page in Settings › Agents: the title line with 2.1.145, Update and the Enabled switch, New sessions start in set to Chat, then Accounts with Add account and its priority-order help text. Two accounts are listed in order, Claude Code CLI and Personal, each with a drag handle and Turn on usage checks, and Personal reads New sessions only.">
  </a>
  <figcaption style="text-align:center; color:#888">The Accounts section, on an agent's own page in Settings → Agents.</figcaption>
</figure>

Each account keeps its own credentials but shares your skills, agents, commands, and settings. An account keeps its own conversation history unless it shares history with the CLI, which Claude Code, Codex, and GitHub Copilot accounts can do. A Copilot account shares history unless you choose otherwise.

| Control | What it does |
|---|---|
| First row, badged **Default** | The agent's own login, in its normal config directory |
| **Add account** | Adds an account with its own credentials. For Claude Code, Codex, and GitHub Copilot, you choose **Keep separate** or **Share with the CLI** for its history |
| **Account name** | Rename any row in place, the first row included. A named account shows its name without its login everywhere you pick it, and its own row here keeps the login under the name |
| **Sign in** / **Sign out** | Authenticates or clears that account alone |
| **Check usage** | Reads that account's plan usage. If usage checks are off, the row offers **Turn on usage checks** instead |
| **Switch account…** | On a signed-in Claude Code account's row menu. Signs that account in with a different Claude login, after a confirmation that counts the running sessions using it |
| **Remove account** | Signs the account out and deletes its local data, but leaves your shared skills, agents, and settings alone. Sessions whose conversations are stored only in that account are deleted with it; see below |
| Color swatch | At the left of each added account's row: pick a color, or **No color**. The default account's ⊘ **No color** mark means it stays uncolored, not that it is off |

**The order of the accounts decides which one Kepler uses.** With 2 or more accounts, drag a row by its handle, or choose **Move to top**, **Move up**, or **Move down** on its row menu. A new session that you start without picking an account starts on the first account with usage left. When a session hits its usage limit, Kepler also turns to the first account with usage left; see [When you hit a usage limit](#when-you-hit-a-usage-limit).

- To keep an account out of that choice, clear **Use at a usage limit** on its row menu. The row then reads **Skipped at a usage limit**.
- An account that keeps its own history reads **New sessions only**, because a conversation cannot move to it.

An account's color tints the agent icon on session tabs, in the context panel, and on the terminal status bar. You can tell sessions on different accounts apart by their color.

**Switch account…** opens the same sign-in as **Add account**. If your browser is already signed in, choose a different account on the sign-in page. On the default row, the switch also changes the account the `claude` command uses in your own terminals, and the confirmation says so.

**An added account can stop sharing your configuration.** An added account links to your own configuration instead of copying it. That configuration includes your settings, instructions, skills, agents, commands, plugins, rules, and hooks. If the agent saves a change to one of these while signed in to that account, the account gets its own copy and stops following yours. Kepler then shows **This account stopped sharing your {items}** under the account's row.

Expand the warning to see which file the account copied, with the paths of **This account's copy** and **Your {item}**. Then choose one of the following:

- **Ask Kepler to resolve**: opens a new Ask Kepler chat with a prompt that asks the agent to compare the 2 copies and copy what matters into your shared copy. Nothing is sent until you send it. See [Ask Kepler](/kepler/ask-kepler).
- **Share your {item} again**: links the account back to your file, after a confirmation. Kepler saves the account's own copy as a backup next to it, so nothing is lost.
- **Keep its own {item}**: keeps the account's copy. **Share your {item} again** then moves to the account's row menu.

<figure style="text-align:center">
  <a href="/wp-content/uploads/account-config-drift-oct-2026-v3@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/account-config-drift-oct-2026-v3@2x.png" class="help-center-img img-bordered" alt="The Claude Code card in Settings › Agents with two accounts. Under the second account, Personal, an open warning reads This account stopped sharing your settings, names its own copy of settings.json and your /home/alex/.claude/settings.json, and offers Ask Kepler to resolve, Share your settings again and Keep its own settings.">
  </a>
  <figcaption style="text-align:center; color:#888">An added account that stopped sharing your settings.</figcaption>
</figure>

**Removing an account tells you what it will remove.** The **Remove {name}?** dialog counts the running sessions it will stop and the sessions it will permanently delete, because their conversations are stored only in this account. For a Claude Code or Codex account, you can keep those sessions: stop the account's running sessions, then click **Move to CLI account** under **Keep these conversations**. The sessions stay in their tasks, and removing the account then deletes nothing. If you do not move them, **Continue to remove** asks you to confirm the deletion once more.

### Choosing an account for a session

If 2 or more accounts are signed in, the **Agent** list shows one row per account, labeled with the account name. Open it from the **Agent** row of the composer's **Agent settings** menu. You pick the agent and the account in one click, in the **New task** composer or in a draft session tab.

<figure style="text-align:center">
  <a href="/wp-content/uploads/account-multiple-selector-oct-2026-v7@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/account-multiple-selector-oct-2026-v7@2x.png" class="help-center-img img-bordered" alt="The Agent list, the Agent row's flyout in the New task composer's Agent settings, with Search agents… at the top. Under a Claude Code heading sit two account rows, CLI with the login alex.lee@example.com and an Acme badge (checked) and Personal, then Codex CLI, GitHub Copilot CLI, OpenCode, Pi and Auggie CLI, three of them Not signed in, with more agents further down, above Add another account and Install another agent.">
  </a>
  <figcaption style="text-align:center; color:#888">The Agent list, with one row per account and Add another account.</figcaption>
</figure>

With one account, the agent keeps a single row, with that account shown beside its name.

Where the list offers to add an account, the row for it sits above **Install another agent** at the foot of the list. It covers the agents that take several accounts and are installed, turned on, and not managed by your organization. With one such agent, the row reads **Add another *agent* account**, such as **Add another Claude Code account**, and opens that agent's add-account dialog in Settings. With 2 or more, it reads **Add another account** and opens a list of those agents, the selected agent first. Pick one to open its add-account dialog.

A session starts on the account you picked, or, if you did not pick one, on the first account in your order with usage left. Later, you can move it to another signed-in account of the same agent and keep the conversation. When more than one account exists, session tabs name the account. If a tab's account has since been removed, the tab reads **(account missing)**.

#### Moving a session to another account

To move a session to another account, use any of these:

- **Switch account** on the session's row menu.
- The **Agent** list in the composer's **Agent settings**: **Restart conversation as** on a live session, or **Resume on** on a stopped one.
- The account row at the top of the plan usage card, which opens the account list.
- **Continue on {account}** on the usage-limit bar. See [When you hit a usage limit](#when-you-hit-a-usage-limit).
- The menu beside **Resume** on a stopped session, when another account could take the conversation.

Each list shows the agent's accounts with their name or login, color, and usage, and checks the current one. When you pick another account of the same agent, Kepler restarts the agent with this conversation as that account and confirms **Switched to {login}**. When you pick another agent in the **Agent** list, Kepler opens a new session in this task that reads this conversation first. Nothing starts until you send.

Some accounts look different in the list:

- An account that keeps its own history is marked **Separate history**, because it cannot read this conversation. In the **Agent** list, picking it opens a new session as that account that reads this conversation first. To change that, open **Settings → Agents**.
- A signed-out account offers **Sign in…**.
- An account signed in with an API key or a token has no login name. It shows its account name or, without one, the agent's name, such as **Claude Code**, and you can pick it like any other.

If the session is busy, with a turn running or work still going in the background, Kepler asks first: **Stop this session and switch to {login}?** **Stop and switch** stops the session and resumes the conversation on the new account.

<!-- TODO(screenshot): New: a live session's Agent list open in Agent settings, showing Restart conversation as on the agent's other signed-in account (needs two signed-in accounts of one agent). -->

***

## Signing in through your browser

Claude Code and Codex both sign in through your browser, without a terminal. To sign in, open **Settings → Agents**, click **Sign in**, and pick a method under **Choose how you want to authenticate.**

| Connection | Claude Code | Codex |
|---|---|---|
| Local | Kepler runs the sign-in, your browser opens, and Kepler shows a status line instead of a terminal | Browser sign-in with your ChatGPT account |
| Remote or SSH | **Sign in with Claude.ai**: sign in in your local browser, then paste the code it returns | **ChatGPT (device code)**: sign in with a one-time code in your browser |

A local sign-in offers these controls:

- **Open sign-in in browser**: opens the sign-in page if the browser did not open on its own.
- **Sign-in link**, with **Copy link**: the same address, so you can open it in another browser or profile.
- **Paste the code from your browser**, with **Paste from clipboard** and **Submit code**: appears if the callback cannot complete. If Kepler rejects the code, copy the full code and try again.

On a remote, the same button and **Sign-in link** field sit above the code. Codex shows a **One-time code** to enter there, and Claude Code shows a field for the code your browser returns. If your ChatGPT workspace turns off device sign-in, use **Import local Codex login** or an API key instead.

Auggie signs in the same way locally. On a remote target, Auggie asks you to paste the JSON it returns. GitHub Copilot uses a device code: click **Sign in with GitHub**, then enter a one-time code at `github.com/login/device`.

On a remote Codex target you can also **Import local Codex login** to copy your local Codex sign-in to that target. See [Remote Environments](/kepler/remote-environments).

Before a login expires, Kepler warns you how many days are left. To renew it, sign in again.

***

## Usage indicators

Kepler shows 2 usage readouts, and they measure different things.

<figure style="text-align:center">
  <a href="/wp-content/uploads/usage-indicators-oct-2026-v4@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/usage-indicators-oct-2026-v4@2x.png" class="help-center-img img-bordered" alt="The session composer, from Type a message... with its attach and microphone buttons to the Agent settings pill (Docs Model, Build), the context ring and Send, with the Context window card open above the ring. The card reads 68%, 136K tokens Used, 64K Available and 200K Total, and the Estimated cost at API rates, <$1.">
  </a>
  <figcaption style="text-align:center; color:#888">The Context window card, from the context ring.</figcaption>
</figure>

| Readout | What it shows | Availability |
|---|---|---|
| **Context window** | How much of *this session's* context window is used, as a ring. Click it to see tokens used, available, and total, the **Estimated cost at API rates**, and the **Prompt cache**: when the context the provider keeps ready between messages expires, and how much of the session's input came from it (*{percent}% cached*) | Whenever the agent reports it |
| **Plan usage** | Your provider plan's windows (**5h** and **7d**), each with how much is used and when it resets, plus whatever else the provider reports about the plan | Claude Code and Codex sessions report their own 5-hour and 7-day limits. The full readout, Auggie, GitHub Copilot, Grok Build, and Google Antigravity need Kepler's usage checks, which are on by default |

For Claude Code, a mark on the context ring shows where Claude compacts the conversation on its own, and its card shows **Compacts at {tokens}**. While a session is idle, the context ring warns about the prompt cache on its own. It shows an hourglass with the time the cache has left, or **Expiring** or **Expired**. The context card then warns that the next message re-reads most of the context. If there is no context reading, the ring is a dashed circle, and its card still shows the cost when the agent reports one.

Kepler checks plan usage with each agent's provider, which adds per-model limits and extra usage to the readout. It asks with the agent's own sign-in, which goes nowhere else and is never changed. If usage checks are off, Kepler makes no request to any provider, and a Claude Code or Codex session shows only its own **5h** and **7d** readings, marked **Reported by the agent**. To see the full readout, click **Turn on usage checks** in that note, or on the account's row in **Settings → Agents**.

The meter shows the shortest window. If the provider reports a balance that cannot be shown as a percentage, the meter shows the remaining plan balance instead. A spent window reads **Out until {time}** on the meter. Hover the meter for a short tip, and click it to open the detail, where each window shows its percentage used and **Resets in {duration}**, or **Limit reached** once it is spent. Every reading says how old it is (**Updated {when}**), with **Refresh** to fetch it again.

The detail opens on the session's account. Click that row to move the session to another account or agent; see [Moving a session to another account](#moving-a-session-to-another-account).

Kepler judges a usage bar by pace: the share of the window you have used, compared with the share of the window that has passed. The detail says whether the window lasts until the reset at this rate. If it may run out first, the detail estimates when. The bar turns amber, then red, as you get ahead of pace or near the limit.

| Provider | What its popover shows |
|---|---|
| **Claude Code** | The **5h** and **7d** windows, an **Extra usage** pool with credits used against any monthly limit, and any earned limit resets |
| **Codex** | The same 2 windows, or a monthly window on an account with a monthly limit, plus any earned limit resets, which clear an active limit early |
| **Auggie** | No windows, only the plan's name and the credits left on it |
| **GitHub Copilot** | The plan's monthly **Premium**, **Chat**, and **Completions** quotas, each with when it resets, and the credits used on token-based billing. A spent premium quota reads **Premium quota exhausted** |
| **Grok Build** | The plan's usage for its billing period, or for the week on a weekly plan |
| **Google Antigravity** | The 5-hour and weekly limits of every model group, as a percentage used, with Antigravity CLI 1.1.11 or newer. It reports no token counts |

**You can spend an earned usage reset from Kepler.** For a Claude Code or Codex account, the plan usage popover says how many earned resets are left and warns when one expires within a day. To use one, click **Redeem…** and confirm. Kepler warns you first when redeeming now may waste usage. Redeeming uses up the reset and cannot be undone. A reset that works only once you reach the limit it refills cannot be redeemed before then.

<figure style="text-align:center">
  <a href="/wp-content/uploads/usage-reset-redeem-nov-2026-v5@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/usage-reset-redeem-nov-2026-v5@2x.png" class="help-center-img img-bordered" alt="The Plan usage card open under the Codex usage chip, which reads Out until Mar 5, 02:30 PM: the account row Codex CLI alex.lee@example.com (Plus) with the same reset time, then Plan usage, Updated just now and a refresh button, the 5h window at 41% with Resets in 2h 0m and the 7d window at 100% with Limit reached and Resets in 3d 0h. At the foot, 1 limit reset available has a Redeem… button.">
  </a>
  <figcaption style="text-align:center; color:#888">An earned limit reset, with Redeem…, in the Codex plan usage popover.</figcaption>
</figure>

An account on a third-party Claude provider shows no usage. If Kepler cannot fetch the figures, the meter says which problem it hit instead of showing an old number, such as an agent you need to sign in to. Kepler shows GitHub Copilot usage only for github.com accounts. If Copilot is signed in somewhere Kepler cannot read, such as the macOS keychain, set `COPILOT_GITHUB_TOKEN` to see its usage.

### When you hit a usage limit

When a usage limit is spent, Kepler holds the prompts you queue until the limit resets. It starts holding them as soon as the account's usage reading or the agent's own report shows the limit is spent. The queue banner reads **Held until the usage limit resets at {time}.**, and a session that Kepler continues at the reset reads **Waits until {time}**.

The prompts go out on their own shortly after the reset, even with no Kepler window open and across a restart. To release one session's queue early, click **Send now**. For an agent that reports no reset time, such as Grok Build, Cursor, OpenCode, or Pi, Kepler holds the queue and tries one message again later, and the banner says when.

While an account-wide limit is spent, and in Terminal sessions, Kepler holds prompts for the whole account. In Chat sessions, these limits hold only some of the account's sessions:

- A spent Claude Code limit for one model, such as the weekly Opus limit, holds only the sessions on that model. Sessions on the account's other models keep sending.
- A spent limit on one of OpenCode's providers holds only the Chat sessions on that provider.

<!-- TODO(screenshot): New: The queue banner holding a prompt until the usage limit resets (*Held until the usage limit resets at {time}.*) with **Send now**. -->

If a turn hits the limit before the agent produced anything, the turn is not lost: Kepler sends the same prompt again after the reset.

When a usage limit cuts off a turn, a limit bar docks on the composer. In a Terminal session with the composer hidden, the bar sits on the status bar. It names the limit the account reached, such as **{account} reached its weekly limit**, and when it resets. Then it offers what can keep the work going:

- **Continue on {account}**: moves this conversation to another of the agent's accounts, which picks up where it stopped. Kepler suggests the first account in your order with usage left; see [Several accounts for one agent](#several-accounts-for-one-agent).
- **New session as {account}** or **Continue in {agent}**: opens a draft for a new session, on an account that keeps its own history or on another agent, that reads this conversation first. Nothing starts until you send it.
- **Wait**: continues this session when the limit resets.
- **Add account**: opens the agent's add-account dialog in Settings.
- **Manage accounts…**, in the bar's account menu, and **Dismiss**.

<figure style="text-align:center">
  <a href="/wp-content/uploads/usage-limit-bar-nov-2026-v2@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/usage-limit-bar-nov-2026-v2@2x.png" class="help-center-img img-bordered" alt="A session whose turn was cut off, with the limit bar docked on the composer reading OpenCode reached its usage limit. The bar offers Continue in Claude Code and Dismiss.">
  </a>
  <figcaption style="text-align:center; color:#888">The limit bar, offering to continue in another agent.</figcaption>
</figure>

Kepler also notifies you when an agent reaches an account's usage limit, and says what happens next. See [Notifications](/kepler/kepler-agent-requests#notifications).

To choose what Kepler does on its own when a limit is reached, open **Settings → Agents → Usage limits → When a usage limit is reached**. The choice applies to every agent in both Chat and Terminal sessions.

<figure style="text-align:center">
  <a href="/wp-content/uploads/show-token-usage-aug-2026-v7@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/show-token-usage-aug-2026-v7@2x.png" class="help-center-img img-bordered" alt="The Usage limits section of Settings › Agents, with When a usage limit is reached set to Wait for the reset and Usage Saver selected. Below them, the line Alerts for tasks that spend fast are in Tasks has a Change in Tasks link.">
  </a>
  <figcaption style="text-align:center; color:#888">The Usage limits section of Settings → Agents.</figcaption>
</figure>

| Choice | What happens |
|---|---|
| **Ask me** | The session stops, and the limit bar offers to switch accounts or wait for the reset |
| **Wait for the reset** (the default) | The session continues on its own when the limit resets |
| **Switch accounts** | The session continues on the agent's next account with usage left, or after the reset if none has any |

With **Wait for the reset**, a session that another session started as its delegate or reviewer does not continue on its own while the starting session is live. The bar says that the starting session decides, and Kepler tells that session it can send a prompt to continue.

While a session waits for the reset, the bar still names the limit, and it says when the session continues, with **Stop waiting**. When Kepler moves the conversation for you, the bar reads **Switched to {account} automatically**.

If background work is still running, Kepler switches accounts once the work ends. To stop that work and switch at once, click **Switch now** on the bar, or click **Wait for the reset instead**.

A Claude Code account can read 100% while the agent still answers, for example on extra usage. Until a turn is refused, the bar only warns, such as **{account} is at its weekly limit**.

#### Usage Saver

**Usage Saver** is in the same section and on by default. In earlier versions, it was called **Pause low-priority tasks when a usage limit runs low**. When an account's usage is on pace to run out before its limit resets, Usage Saver puts only as many lower-priority tasks on standby as the account needs to last until the reset. It brings them back as room returns. A running task finishes its step before it goes on standby. Usage Saver acts only on an account that reports plan usage, and only while that account's running tasks have different priorities. With **Switch accounts** chosen above, if another account of the agent has room, the work moves there instead.

Usage Saver never puts these on standby:

- A chat that belongs to no task
- A task set to **High priority**
- A task or session you resumed with **Resume now** or **Resume standby sessions**, until the next reset
- A task you sent a message to in the last 15 minutes

A session on standby reads **Usage Saver put this on standby until ~{time}.**, or **until {limit} resets.** when Kepler has no time for the reset, and **Sending a message resumes it.** A message resumes the session only when you send it from the session's own message box. The notice offers **Continue on {account}** when another signed-in account of the agent has usage left, **Resume now**, and **More standby options** with **Never put on standby**.

While a task is on standby, a gauge button in the top bar, **Usage Saver is active**, shows each account with how many tasks are on standby and when they come back, with **Resume all**. **Show tasks on standby** lists the tasks. **Resume all** keeps Usage Saver off for that account until its limit resets.

To set a task's **Priority** (**High priority**, **Automatic**, or **Low priority**), use the **Usage** submenu of its task actions. **Automatic** puts starred tasks and the tasks you are working in first.

---
