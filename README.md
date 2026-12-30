<div align="center">

<img src="assets/switchboard-logo.png" alt="Switchboard" width="128">

# Switchboard

**🚦 Stop running one coding agent at a time.**

Switchboard is a macOS cockpit for a whole team of coding agents. Claude Code,
Codex, and OpenCode each work in parallel, on their own branch, in their own git
worktree, and take their work all the way to a merged pull request.

[**⬇️ Download the latest release**](https://github.com/Recombix/switchboard-releases/releases/latest) ·
[📦 Install](#-install) · [✅ Requirements](#-requirements)

</div>

---

## 🐢 One agent is a bottleneck

You give an agent a task. You wait. You give it the next one. Meanwhile four
other things on your list sit untouched, because a second agent in the same
checkout would trample the first.

Switchboard fixes the checkout problem, and then builds a cockpit around it.
Every task gets a real git worktree on a real branch. Five agents can be
mid-refactor at once, and none of them can see or break each other's work.
When they finish, Switchboard carries each one through review, CI, and merge.

## ✨ What you get

🌳 **Genuine isolation.** One branch, one worktree, one agent. No stashing, no
"wait, who changed this file?", no half-finished work bleeding between tasks.
If an agent wanders onto the wrong branch, Switchboard puts it back.

🤖 **Your choice of agent.** Pick Claude Code, Codex, or OpenCode for each task,
and set how hard it thinks. Give each project its own named Claude Code, Codex,
or OpenCode account, so work and personal logins never mix. Start a task to build, debug, propose solutions,
answer a question, file issues, review a PR, or start blank on any PR's branch.
Start a Spike to investigate an issue: the agent answers with a comment on the
issue and opens no pull request. Drop files on the New Task form to attach them.

👀 **The whole fleet at a glance.** Live status on every agent: which are working,
which are asking you something, which are blocked, and which have finished and
want reviewing. See each agent's subagents and to-do list, what each task has
cost, and how much of your Claude and Codex usage is left, right in the menu bar.
One shortcut jumps to the next task that needs you, and the status bar counts
how many are waiting.

🎧 **One agent that sees every project.** Start the Operator, a Claude Code
session that belongs to the window and not to a repository. Ask it how your
tasks are doing or how your projects fit together. It reads the code, history,
issues, pull requests and failed check logs of every project in the window,
opens documents in the full document viewer, and starts tasks for you once you
approve the project, mode and brief it shows you. It can ask for spikes, short
tasks that answer one question with a command, and you choose in Settings
whether each one needs your approval. For bigger goals it proposes a plan of
Build, Debug, and Spike tasks across your projects. Nothing starts until you
approve the plan, and then each step starts when the steps it waits for are done.
Build and Debug tasks in a plan ask the Operator their questions first, and it
answers them or passes them on to you. Any task can send the Operator a one-off
message, and the Operator replies to that task once you approve the reply. It can file issues and comment on them,
and always asks before it posts. It follows your Permission Mode, has no shell
and cannot change your code.

🎯 **From issue to merged PR.** Start a task from a GitHub or GitLab issue, or a
batch of them. Give a task a queue of issues and it works through them one PR at
a time. Set up a Dispatcher and labelled issues turn into running tasks on their
own, held back by queue and usage limits. Schedules start recurring work at the
time you choose, in any task mode, and only a run with something to report
asks for your attention. A dispatcher lane or a schedule can start Spikes, so
labelled issues get an answer and not a PR. An agent can even hand an ordered queue of issues to a fresh task
that runs beside it.

🔀 **Pull requests that look after themselves.** Choose Draft Only, Manual Merge,
or Auto Merge for the whole app, a project, or one task. Agents open a draft
pull request early, so you can follow along, and mark it ready once the tests
and checks pass. The Work tab shows each
task's issues, PRs, review threads, and CI checks, with a countdown to green.
A conflicted branch gets a one-click rebase, a PR that has fallen behind gets an
Update button, and a failed merge goes straight to the agent to fix. The Pull
Requests tab shows the base branch's merge queue or merge train, and where your
PR sits in it. Turn on Auto Fix and an idle task starts its own Fix CI or review
round, then stops after three in a row so it never loops.

💬 **Review in both directions.** Select text in a diff, a file, or a document, or
pin a comment to a point on an image, and send it all to the agent as one
review. Select a line the agent wrote and choose Reply to Agent to answer it
with the text quoted. Approve a spec or pick between proposed options with buttons under the
document. Point a review agent at any PR and it checks the diff, threads, CI,
dependencies, security, and your repo's `principles.md`, then posts its findings
if you allow it. Turn on Auto-Review for a project and Switchboard starts a
review task for each PR that asks for your review, up to a limit you set, then
closes the task when its review is posted or the PR merges or closes. Act on a
review task and it becomes yours to keep. You start the review of a PR from
a fork yourself. Run `switchboard` with a PR or MR URL on the command line to
open a Review task for it. The Changes tab remembers which files you have viewed, so
Changes Since Viewed shows only what is new. Review Cadence lets you decide
when an agent stops for your review, or leave that call to the agent.

🖼️ **See the work, not a transcript.** Agents open their plans, screenshots, PDFs,
and live previews as tabs beside the session, and add Mermaid diagrams and
charts where a picture makes the point. A Compare tab shows a before and after
side by side or inline, so the agent never pastes both versions. Preview tabs
keep their state when you switch away, sign-in popups work inside them, and
Page Appearance flips a page between light and dark. Markdown renders with
focus mode, find, text zoom, and PDF export, and its issue and PR links open in
the built-in forge viewer. Split any pane on any edge to keep it all in view.

✍️ **Edit beside the agent.** Any text file in a worktree opens in an Editor tab
that saves as you type and merges the agent's changes with yours. Switch to
Suggesting and you and the agent propose edits to each other as tracked text,
so nothing reaches the file until the other side accepts it. Markdown edits in
a rendered form, with a format bar, pictures and diagrams in place, and table
cells you edit directly.

⚙️ **Worktrees that arrive ready.** Drop a `.switchboard/config.json` in your repo
and every new worktree sets itself up the same way: install commands, the
`.env` files git never tracked, dev-server tabs already running, the
architecture doc already open, plus the project's merge mode, branch prefix,
and thinking effort. Run commands put Run, Stop, Restart, and Open Preview for
each dev server in the tab bar, and agents drive the same commands and read
their output instead of starting a second server. Agents can read a task's
terminal tabs too, so they see a command's result or a dev server's log. Every task gets its own block
of ports, so parallel worktrees never fight over `localhost:3000`. If a setup
fails, Fix With Agent starts an agent that repairs it and runs the setup again.
A Skills tab
on each project picks which installed skills its tasks load, and shows what
each one costs in context.

🧹 **Cleans up after itself.** Close a task and Switchboard stops the background
processes left in its worktree, removes the worktree, and deletes the branches
that task merged. Orphaned Worktrees finds the leftovers no task owns and tells
you when they hold 1 GB or more, and Settings lists old task branches you can
delete.

🧭 **Agents that know where they are.** Switchboard hands each session its own MCP
tools and built-in skills, so an agent can look up its task and pull request,
see what its siblings are touching, message other tasks, ask for a review, and
show you its work, instead of guessing from the branch name. Its step list stays
with the task, so you see how far it has got even after a restart.

🔐 **Secrets that stay out of the chat.** When an agent needs an API key, a
certificate, or another secret, it asks through a secure Secrets form. The value goes to a
private file and never appears in the conversation.

🌐 **Run it somewhere else.** Send a task to a remote SSH host, Tailscale
included. The agent runs in tmux so a dropped connection never kills it, and
diffs and previews stream back to your Mac. A running task can move there in
place.

☕ **Built for long days.** Switchboard keeps your Mac awake while agents work,
with a battery floor. A Work Report sums up what you shipped today or this week.
A command palette reaches almost everything, Back and Forward retrace your
steps in each window, and keyboard shortcuts move between tabs, tasks, and
split panes, with one window that lists them all. A hotkey
terminal drops down over any app, and `switchboard://new-task` links start a
task from a script or doc.

## 📦 Install

🍺 **Homebrew.** The easy path, and you get updates with it:

```sh
brew tap recombix/tap
brew trust recombix/tap   # newer Homebrew requires trusting third-party taps
brew install --cask switchboard
```

💾 **Direct download.** Grab the `.dmg` from the
[latest release](https://github.com/Recombix/switchboard-releases/releases/latest),
open it, and drag Switchboard to Applications.

Either way, the app keeps itself up to date from there.

## ✅ Requirements

- 🍎 macOS 12 or later on Apple Silicon
- 🤖 At least one agent CLI: Claude Code, Codex, or OpenCode (2.6.0 or later)
- 🐙 Optional: the `gh` or `glab` CLI for issues, pull requests, and reviews on
  GitHub or GitLab (self-hosted GitLab included)
- 🔐 Optional: an SSH host for remote tasks
