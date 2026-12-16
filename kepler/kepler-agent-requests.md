---
title: Answering Your Agent in Kepler
description: "When a coding agent needs a decision, Kepler asks you with a permission request, a question, a plan review, or an approval card, and can notify you."
post_date: "2026-11-11 04:08:47"
post_excerpt: "When a coding agent needs a decision, Kepler asks you with a permission request, a question, a plan review, or an approval card, and can notify you."
product: Kepler
feature: Agent Sessions
content_type: how-to
audience: developer
plan_required: all
os_support: [Windows, macOS, Linux]
git_hosts: [generic]
integrations: [claude-code, codex, copilot, cursor, auggie, opencode]
hosted_variant: both
status: preview
last_verified: 2026-12
llms_include: true
tags: [permissions, approvals, questions, plan-review, agent-reports, notifications, hooks]
taxonomy:
  category: kepler
custom_fields:
    nav_category: "kepler-working-in-kepler"
    nav_label: "Answering Your Agent"
    nav_order: 30
    nav_parent: "kepler-working-in-kepler"
    page_type: "content"
    card_icon: "bell"
    card_color: "blue"
    card_description: "Answer permission requests, questions, plan reviews and approvals, and get notified"
    rank_math_description: "When a coding agent needs a decision, Kepler asks you with a permission request, a question, a plan review, or an approval card, and can notify you."
---
<kbd>Last updated: December 2026</kbd>

When an agent needs a decision it cannot make on its own, Kepler by GitKraken pauses and asks you in one of these ways:

- A permission request before a risky tool call.
- A structured question when the agent wants your input mid-task.
- A plan review when the agent proposes a plan before it starts.
- An approval card when the agent asks Kepler itself to do something that needs your approval, such as deleting a worktree.

Reports from other agents arrive in a session's inbox and do not ask you anything; see [Reports from other agents](#reports-from-other-agents). An agent can also offer to show you something; see [Offers to show you something](#offers-to-show-you-something).

You can answer a request from any window that shows it, or from its notification. If another window answered it first, Kepler says **Already answered**.

<figure style="text-align:center">
  <a href="/wp-content/uploads/agent-permission-request-oct-2026-v2@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/agent-permission-request-oct-2026-v2@2x.png" class="help-center-img img-bordered" alt="A permission request for a shell command, marked Needs approval and headed Run the search tests, the agent's description of the command, with the command itself, npm test -- --run search, in a box beneath it, above the Allow, Allow for this session, Allow always and Reject buttons.">
  </a>
  <figcaption style="text-align:center; color:#888">A permission request for a shell command, headed by what the command does.</figcaption>
</figure>

## Permission requests

A permission request pins to the top of the session. It shows an amber shield, the tool being asked about as the heading, and the call's input beneath it. For a shell command, the heading is the agent's description of what the command does, with the command in a box beneath it. If the agent says why it is asking, the reason appears just above the buttons. For example, a Claude Code session in auto mode can still hit a safety check. A request to reach outside the agent's network sandbox says so in Kepler's own words, *Reaches outside the network sandbox.*, with the agent's reason when it gives one.

The buttons read the same whichever agent raised the request:

| Button | What it does |
|---|---|
| **Allow** | Approves this one call |
| **Allow for this session** | Approves this call, and approves matching follow-up calls automatically for the rest of the session. The agent saves no permanent rule |
| **Allow always** | Gives the agent a permanent approval, which the agent stores in its own settings |
| **Reject** | Refuses this call |
| **Reject always** | Refuses it permanently |

You see only the tiers the agent offers. **Allow for this session** is Kepler's own middle tier and appears only next to an **Allow**. If an agent offers several permanent choices, Kepler keeps the agent's labels instead of a single **Allow always**. A **RULE** line beneath the buttons spells out any `Tool(...)` pattern a rule would cover.

Kepler combines repeated requests. A command that fires many identical requests, such as an install that reaches the network again and again, asks once, and your answer settles the whole group.

Answered requests stay in the transcript, showing the tier you picked: **Allowed for this session** for the middle one, otherwise the button's own label, falling back to **Approved** or **Denied**.

### Requests that arrive through hooks

A session in **Terminal** mode asks through the agent's own hooks. You still answer in Kepler, without switching to the CLI's own prompt. A session that Kepler **detected outside itself** asks in its own CLI, so you answer it there. Kepler shows the session as waiting and tells you to answer it where it's running.

In a **Terminal** session, a waiting permission request, plan, or question floats as a card over the bottom of the terminal. A permission card names what the agent wants to do, such as **{agent} wants to run a command**. Below that, it shows the command or the diff of a file edit. Its buttons are **Reject**, **Allow always** when the hook suggests a rule, and **Allow**, each with a number you can press to answer. **Allow always** takes the narrowest scope the hook suggests. When the hook suggests more than one, **More always-allow options** beside it lists the wider ones. The scopes, narrowest first:

| Scope | Meaning |
|---|---|
| **this session** | Until this session ends |
| **this project (local)** | This project, your machine only |
| **this project (shared)** | This project, committed for your team |
| **all projects** | Everywhere |

When the hook suggests a change instead of a rule, the button names the change, such as **Allow and switch to {mode} mode** or **Allow and add {folders}**.

Each card folds to a one-line bar, **Permission needed**, **Plan waiting for review**, or **Question waiting**, so the terminal stays in view. Click **Hide permission request** to fold the card and **Show permission request** to open it again. While a card waits and focus is in that session, **Ctrl/⌘ + Shift + H** (**Go to the waiting question, plan or permission request**) opens and focuses it. To have every card arrive folded, clear **Show questions, plans and permission requests expanded over terminal sessions** in [Settings → Chat and terminal → Terminal](/kepler/settings-app#terminal). It is on by default, and Kepler saves it on this machine.

A Claude Code Terminal session's plan also comes to Kepler for review; see [Reviewing a plan](#reviewing-a-plan).

Beside the buttons, Kepler shows the rule **Allow always** would write, and each wider option in **More always-allow options** shows its own. A rule with no command pattern is marked **(this tool)**, which means it covers every call to that tool, not one command.

Kepler never approves a hook request for you, with one exception: a Claude Code Terminal session can read a file attached or linked to its task without asking. If Kepler stops holding a request before you answer, because the turn ended or the conversation moved elsewhere, the CLI asks in its own dialog. Quitting or restarting Kepler does the same, except for Claude Code: a Claude Code request waits, and shows in Kepler again when Kepler is back. You can also answer a Claude Code request in its terminal, and the card in Kepler closes.

A Codex question asked through its hooks shows in Kepler as a question you can answer, with its options and their descriptions. In a Claude Code Terminal session, a question shows as a card over the terminal with **Chat about this** and **Cancel**. Click **Hide question** to fold it into a **Question waiting** bar, and **Show question** to bring it back. Cursor has no permission or notification hook, so a Cursor Terminal or outside session cannot tell Kepler that it is waiting on you. The session reads **Running** until it stops, and you answer in the terminal.

## Multiple-choice and multi-select questions

Agents can ask you structured questions instead of guessing. The form renders in the conversation at the point where the agent asked. In Chat, Claude Code, Codex, Cursor, and Grok Build questions all arrive in this form. A Cursor question that takes several answers works as a multi-select.

<figure style="text-align:center">
  <a href="/wp-content/uploads/agent-session-multiple-choice-aug-2026.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/agent-session-multiple-choice-aug-2026.png" class="help-center-img img-bordered" alt="A multiple-choice question form in the conversation, with numbered options, Chat about this, Cancel, and Submit">
  </a>
  <figcaption style="text-align:center; color:#888">A structured question, rendered in the conversation.</figcaption>
</figure>

| Kind | How it behaves |
|---|---|
| Multiple choice | Radio-style. One option is the answer |
| Multi-select | Checkbox-style, hinted **Select all that apply**. Every selected option is sent |

Both kinds work the same way otherwise:

- When the agent writes its own introduction to the question, Kepler shows it above the form.
- Options show a label and, when the agent supplied one, a description.
- A new question takes focus, so you can press **1** to **9** to pick an option by the number shown on it. Double-click an option to pick it and move on.
- **Other...** opens a free-text field (*Type your answer...*). For a single-choice question, your text is the whole answer. On a multi-select, it joins the selected options. For Codex, this field replaces Codex's own **None of the above** option.
- Several questions arrive as steps, with a **{current}/{total}** counter and a tab strip. You can submit only once every question has an answer. Until then, you see **{count} questions still unanswered**. A question marked **Optional** can stay unanswered.
- **Chat about this** declines the form so you can answer in your own words in the chat.
- **Cancel** declines the form and ends the agent's turn. **Escape** does the same.
- If the agent set a deadline, the form counts down (**{count} seconds remaining**). A form that was never answered is recorded as **Left unanswered** instead of staying on screen as if you had submitted it.

In a Chat session, an unanswered question that has scrolled out of view shows a **Needs answer** chip above the message box, with the question's text. Click the chip to jump back to the question.

A restored session shows the question and the answers you gave as a read-only record.

## Reviewing a plan

When an agent in plan mode proposes a plan, Kepler opens it for review in a **Plan** panel beside the chat, with **Preview** and **Edit** tabs. The transcript shows the plan with **Open plan**. Claude Code, Codex, GitHub Copilot, Cursor, OpenCode, and Grok Build Chat sessions offer plan review. Cursor holds its plan request open while you review it, so the session waits with the reason **Plan review**.

A Claude Code **Terminal** session's plan shows as a **Plan ready for review** card over the terminal. Click **Review plan** to open the same **Plan** panel, or click **Approve & implement**, whose chevron picks the mode the agent continues in.

<figure style="text-align:center">
  <a href="/wp-content/uploads/plan-review-oct-2026-v2@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/plan-review-oct-2026-v2@2x.png" class="help-center-img img-bordered" alt="A Chat session with its Plan panel open beside the transcript for the plan Fix the discount order in the cart total. Step 2, Round once, at the end, to two decimal places, is highlighted and carries a comment under Comments (1), with Request changes (1) and a grayed-out Approve & implement at the foot.">
  </a>
  <figcaption style="text-align:center; color:#888">A plan under review, with a comment on one step.</figcaption>
</figure>

To review the plan, use these controls:

| Control | What it does |
|---|---|
| A comment on a passage | Select text in the plan and say what should change (*What should change?*). Comments collect under **Comments ({count})** |
| **Request changes ({count})** | Sends your comments back so the agent revises the plan. Kepler keeps each revision, so you can go back to an earlier one |
| **Approve** or **Approve & implement** | Accepts the plan, and the agent leaves plan mode to carry it out. The chevron lists any other ways the agent offers to approve |

While comments are pending, you cannot approve the plan: *Submit or delete your comments before approving.*

Auggie shows its plan as a task checklist instead. **Hide these tasks** clears the checklist.

## Approval requests

Some actions that an agent asks Kepler itself to do, through Kepler's workspace tools, wait for your approval. For example:

- Sending a prompt or a message to another session, or stopping, renaming, or archiving one.
- Editing or deleting a task note, or detaching files.
- Changing another task or its links.
- Archiving or restoring another task's resources, or archiving a task.
- Adopting another task into a session's work, or dropping it.
- Deleting a worktree.
- Merging a pull request, deleting a pull request or an issue, or declining a Bitbucket Cloud pull request.
- Submitting, replying to, resolving, reopening, or dismissing a GitHub pull request review, or changing its review requests.
- Converting an Azure DevOps pull request to draft, which clears its reviewer votes.
- Changing a task's budget, raising its priority, or replacing a priority someone else set.
- Changing a repository's sync settings, or adding, replacing, or deleting one of its Run commands.
- Starting a Run command in a new terminal, when the repository is not trusted or the command is set to ask first, or stopping a terminal you opened.
- Changing the prompt of one of your custom Actions.
- Starting a session in a more permissive mode than the asking session's own.
- Syncing a branch with its target, or rewriting its commits.
- Overwriting a theme file.
- Changing a Kepler setting that affects your accounts, your privacy, other tools, what runs, or where files go. Only **Ask Kepler** can change settings. See [Ask Kepler](/kepler/ask-kepler#finding-and-changing-settings).

Agents can create, edit, close, and reopen pull requests and issues on your connected hosts and trackers as one of your accounts without asking, except declining a Bitbucket Cloud pull request. That includes Linear issues, Trello cards, Asana tasks, and pull requests on GitHub Enterprise. Marking a GitHub draft ready for review, converting a GitHub pull request to draft, and publishing an Azure DevOps draft for review also run without asking. Deleting a Linear issue, a Trello card, or an Asana task always asks. So does merging a GitHub Enterprise pull request or adding it to the merge queue. A deleted Trello card is gone for good. A deleted Linear issue or Asana task goes to its trash, where it can be restored for 30 days.

Kepler tells the agent that the request is waiting, and the agent can keep working; your answer reaches the agent's inbox later. Meanwhile, the session reads **Approval needed** or **Approval needed, destructive**.

The request is pinned above that session's composer as a card. The card names the action, such as deleting a worktree and its branch, and shows what is at risk, with **Approve** and **Deny**. A card for an action that can lose work is amber; other cards are blue. If several requests are waiting, page through them. A setting change names the setting and its old and new values. A card for an action that would stop agents names them.

<figure style="text-align:center">
  <a href="/wp-content/uploads/approval-card-oct-2026-v3@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/approval-card-oct-2026-v3@2x.png" class="help-center-img img-bordered" alt="An amber approval card pinned above the session composer, Delete worktree acme-web@kepler/cart-total-spike and its branch, At risk: 2 uncommitted files, with the Approve menu open on Approve all worktree deletes from this session and Always approve worktree deletes….">
  </a>
  <figcaption style="text-align:center; color:#888">An approval card for deleting a worktree, with the Approve menu open.</figcaption>
</figure>

The **Approve** chevron offers 2 broader answers:

- **Approve all {label} from this session**: approves this kind of request for the rest of the session.
- **Always approve {label}**: adds a standing rule for every session. For an action that can lose work, the item reads **Always approve {label}…** and asks you to confirm first, naming what is at risk.

These requests offer neither answer, and each one asks on its own:

- A setting change, including an Action's prompt.
- Adopting a task.
- Deleting a pull request, an issue, a Linear issue, a Trello card, or an Asana task, declining a Bitbucket Cloud pull request, or replacing a GitHub issue's parent.
- Merging a GitHub Enterprise pull request or adding it to the merge queue, or merging a GitLab Self-Hosted merge request or adding it to the merge train.
- Submitting, replying to, resolving, reopening, or dismissing a GitHub pull request review, or changing its review requests.
- Converting an Azure DevOps pull request to draft.
- Changing a task's budget, raising its priority, or replacing a priority someone else set.
- Adding, replacing, or starting a Run command.
- Starting a session in a more permissive mode.

A card for a Run command that is set to ask first also offers **Always allow**, which lets agents start that command without asking from then on.

An approved request shows **Running** while Kepler carries it out. A request that fails says what was not done, with **Dismiss**. A waiting request expires when its session is archived. The agent that asked can also withdraw a request that is still waiting, and its card goes away.

To review your standing rules, open **Settings → Approvals**. Anything a rule does not cover still asks. Each rule under **Always approved** says when and where it was added and how often it has been used, with **Remove**. See [Approval Settings](/kepler/settings-approvals).

<figure style="text-align:center">
  <a href="/wp-content/uploads/settings-approvals-oct-2026-v3@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/settings-approvals-oct-2026-v3@2x.png" class="help-center-img img-bordered" alt="Settings › Approvals, which explains that these rules approve agent actions for you and anything not covered still asks. Under Always approved, one rule, Changes to other tasks, added from the Discount codes break the cart total session on Fix the cart total and not used yet, with Remove.">
  </a>
  <figcaption style="text-align:center; color:#888">Standing approval rules, in Settings → Approvals.</figcaption>
</figure>

## Reports from other agents

Agents that work together report to each other through Kepler. Each session has an inbox, which collects the following:

- Reports and messages other agents send to the session.
- A change in the state of a session this one started.
- The answer to one of its approval requests.

When an item arrives for an idle session, Kepler wakes the session to read its inbox, and the conversation shows a row such as **2 new items to read**. Kepler wakes a busy session once its turn ends.

When a session has unread reports, the band above its composer says how many, such as *OpenCode hasn't read 3 reports from other agents*. To have the agent read them, click **Have it read them**. If [Usage Saver](/kepler/kepler-agent-accounts#usage-saver) put the session on standby, the band reads *On standby. The reports will be read when it's back.*, with **Resume and read**.

<figure style="text-align:center">
  <a href="/wp-content/uploads/agent-reports-oct-2026-v3@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/agent-reports-oct-2026-v3@2x.png" class="help-center-img img-bordered" alt="The task page for Fix the cart total, with the Discount codes break the cart total session selected and the Review the discount fix session it started listed as Unread. Above the composer, a band reads OpenCode hasn't read 3 reports from other agents, with Have it read them.">
  </a>
  <figcaption style="text-align:center; color:#888">A session with unread reports from other agents.</figcaption>
</figure>

To stop agents from waking each other without end, Kepler pauses wakes after 20 turns in a row that agents started without a prompt from you. The band then reads **Reports from other agents are paused**, and the session's tab and its row in the context panel show a reports badge with the count. To let reports wake the session again, click **Resume reports** or send your next prompt.

In Terminal mode, Kepler wakes an idle Claude Code, Codex, GitHub Copilot, OpenCode, Pi, or Auggie session that has Kepler's tools. For Codex, GitHub Copilot, and Auggie, and for the others when their own wake does not answer, it types a one-line note into the agent's input and sends it, only once the input is empty. To turn this off, clear **Settings → Agents → Idle agents → Type a note to wake idle terminal agents for new reports**. See [Kepler's tools in Terminal mode](/kepler/agent-integrations#supported-agents).

### Offers to show you something

A task's agent can offer to show you a task, session, note, or setting. The offer appears as a banner in its session, *{agent} wants to show you: {label}*, with **View** and **Dismiss**, and as a short alert that names the task. Kepler never moves your screen until you click **View**.

***

## Notifications

Kepler notifies you when a session replies, needs you, fails, or reaches a usage limit, and when a task's budget, Usage Saver, or fast spending needs your attention. A session's notification has one of these statuses:

| Status | When |
|---|---|
| **Reply** | An agent finished replying, and it is your turn |
| **Question** | The agent asks you something and waits for your answer |
| **Permission** | The agent wants permission to do something |
| **Plan** | The agent proposed a plan and waits for your review. It follows your **Questions** choices in **Settings → Notifications** |
| **Approval** | An agent asks Kepler to do something only you can approve, like deleting a worktree. A destructive request reads **Destructive approval** |
| **Error** | The session stopped because something went wrong |
| **Usage limit** | An agent reached an account's usage limit, such as *{account} reached its weekly limit*. The notification says what happens next |

A Terminal or external session blocked on a prompt in its own CLI also notifies you, for every agent. Sessions started outside Kepler notify you only once they are on a task.

A notification's title reads **{status}: {task}**, with the agent and the repository or branch beneath (*{agent} on {repo}/{branch}*). A permission request for a shell command the agent described is titled with that description instead, and shows the command beneath it. Click the notification to go to the session. Beneath an approval notification's title are the action, what a destructive action would put at risk, and *Asked by {session}*.

You can answer an approval request from its alert. The in-app alert has **Approve** and **Deny** for every request, destructive ones included, followed by **View**, which opens the request in its session. On macOS, the desktop notification also has **Approve** and **Deny** buttons, which answer the request without opening a window. Windows and Linux notifications have no buttons.

**A paired phone can notify you too.** When a session needs you and you are away from your computer, Kepler can notify a phone paired through Remote Access. To turn it on, open **Settings → Notifications** on the phone and turn on **Notify this phone**. From the phone's notification, even on the lock screen, you can answer a permission request for a short shell command, or an approval that cannot lose work. See [Approve Coding Agent Requests from Your Phone](/kepler/kepler-approve-agent-requests-from-your-phone#how-to-get-notifications-on-your-phone).

<figure style="text-align:center">
  <a href="/wp-content/uploads/approval-alert-oct-2026-v2@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/approval-alert-oct-2026-v2@2x.png" class="help-center-img img-bordered" alt="An in-app alert with an amber edge and shield, Approval needed for a destructive action, for the task Fix the cart total: Delete worktree acme-web@kepler/cart-total-spike and its branch, At risk: 2 uncommitted files, and Asked by Discount codes break the cart total on Fix the cart total, with Approve, Deny and View buttons and a close button.">
  </a>
  <figcaption style="text-align:center; color:#888">An approval alert, answered in place with Approve or Deny.</figcaption>
</figure>

By default, Kepler sends no notification for the task open in the window you are using. To be notified about that task too, turn on **Notify even for the task you're looking at**.

While you are working in any Kepler window on a computer, that computer posts no desktop notifications. The window you are in shows them in Kepler instead, and several windows on one computer post a single alert.

To choose which events notify you, and whether each one appears as a **Desktop** notification, **In Kepler**, or both, open **Settings → Notifications**. The same page has **Play a sound with desktop notifications**. The **Usage limits** row covers usage-limit notifications. Three rows cover tasks and chats: **Budgets** (a task has nearly spent its budget, or stopped to report), **Usage Saver** (Usage Saver put a lower-priority task on standby, or brought it back), and **Spending fast** (a task or chat is spending fast, or Kepler stopped it for that). Until you set them, these 3 rows follow **Approval requests**. See [Task Budgets](/kepler/kepler-task-budgets).

In the desktop app, every event except **Replies** and **Offers** notifies on the desktop until you change it. In a browser, desktop notifications start off. After your first session starts, the desktop app sends a one-time **Notifications are on** notification. Click it to open **Settings → Notifications**. See [Settings](/kepler/settings-app#notifications).

<figure style="text-align:center">
  <a href="/wp-content/uploads/ade-settings-notifications-01-01-v7@2x.png" target="_blank" rel="noopener noreferrer">
    <img src="/wp-content/uploads/ade-settings-notifications-01-01-v7@2x.png" class="help-center-img img-bordered" alt="Settings › Notifications, What to notify you about, at the desktop app's defaults: Replies, Questions, Permission requests, Approval requests, Budgets, Usage Saver, Spending fast, Errors, Usage limits and Offers against Desktop and In Kepler, with every box selected except both Replies boxes and Offers' Desktop box. Below the grid, Play a sound with desktop notifications and Show a count on the app icon are selected, and Notify even for the task you're looking at is not.">
  </a>
  <figcaption style="text-align:center; color:#888">What to notify you about, in Settings → Notifications, at the desktop app's defaults.</figcaption>
</figure>

### Notifications from terminal programs

A plain terminal can also notify you. When the program in a terminal waits on you, or finishes or fails after working, Kepler sends a notification that names the terminal and its task. Its title leads with the kind, such as **Permission**, **Sign-in**, **Done**, or **Failed**, and the text says what to do. For example:

- *Approve it in {terminal}*
- *Answer it in {terminal}*
- *Sign in from {terminal}*
- *Finished in {terminal}*
- *Failed in {terminal}*

Click **View** to open that terminal. Terminal notifications follow the same **Settings → Notifications** choices as agent sessions. Kepler skips a terminal notification only while that terminal is on screen in the focused window.

In-app notifications show a close button when you hover them, and **Clear all ({count})** dismisses all of them.

---
