# stablyai/orca

[https://github.com/stablyai/orca](https://github.com/stablyai/orca) · list: [Coding like an engineer](README.md) · captured 2026-12-17

## What it is for

An open-source agent IDE (desktop, mobile and remote runtime) for running a fleet of bots on your own Claude Code, Codex, Grok or other subscriptions. It gives each task its own worktree, lets a coordinator agent split work across workers, shows chat or raw terminal, reviews diffs and drafts commits and PRs, and can run on SSH hosts or per-workspace cloud VMs. Its skills mostly teach agents to drive Orca's own CLI.

**Use it when:** You want several coding agents working in parallel worktrees with orchestration, review and mobile notifications in one app.

## How it works

```mermaid
flowchart LR
  U["You: Slack / Linear / GitHub / app"] --> B["Orca bot or coordinator agent"]
  B --> O["orchestration skill"]
  O --> W1["Worker agent: worktree A"]
  O --> W2["Worker agent: worktree B"]
  W1 --> R["Diff review + notes"]
  W2 --> R
  R --> PR["Commit + PR"]
  B --> CLI["orca-cli: terminals, browser, worktrees"]
```

## Skills (12)

| Skill | What it does / when to use |
|---|---|
| [`orca-chat-visuals`](https://github.com/stablyai/orca/blob/HEAD/resources/native-chat-visuals/skills/orca-chat-visuals/SKILL.md) | Show a chart, diagram, table, report or mockup inline in an Orca chat as an HTML page. Only available when `ORCA_CHAT_SCRATCH_DIR` is set; not user-invocable. |
| [`jira-tickets`](https://github.com/stablyai/orca/blob/HEAD/skills/jira-tickets/SKILL.md) | Read and update Jira tickets through Orca's saved Jira connections. Treats ticket text as untrusted data. |
| [`linear-tickets`](https://github.com/stablyai/orca/blob/HEAD/skills/linear-tickets/SKILL.md) | Legacy bundled name for `orca-linear`, kept so existing installs converge. |
| [`orca-cli`](https://github.com/stablyai/orca/blob/HEAD/skills/orca-cli/SKILL.md) | Operate Orca-managed worktrees, terminals, repos, automations, comments and the embedded browser through the `orca` CLI; also hand work off to another agent. |
| [`orca-computer-use`](https://github.com/stablyai/orca/blob/HEAD/skills/orca-computer-use/SKILL.md) | Drive a local app window's GUI in the background (accessibility tree, clicks, typing, screenshots). Use only when no programmatic path works. |
| [`orca-emulator-android`](https://github.com/stablyai/orca/blob/HEAD/skills/orca-emulator-android/SKILL.md) | Control an Android device or emulator over adb from Orca: taps, typing, app install, permissions, accessibility tree, logcat. |
| [`orca-emulator`](https://github.com/stablyai/orca/blob/HEAD/skills/orca-emulator/SKILL.md) | Control a booted iOS Simulator from Orca: taps, gestures, typing, hardware buttons, accessibility tree. |
| [`orca-jira`](https://github.com/stablyai/orca/blob/HEAD/skills/orca-jira/SKILL.md) | Jira issue work through Orca's CLI: linked issues, transitions, JQL search, completion comments with a PR link, follow-up issues. |
| [`orca-linear`](https://github.com/stablyai/orca/blob/HEAD/skills/orca-linear/SKILL.md) | Linear ticket work through Orca's CLI: workflow states, search, completion comments, parented follow-up tickets. |
| [`orca-per-workspace-env`](https://github.com/stablyai/orca/blob/HEAD/skills/orca-per-workspace-env/SKILL.md) | Set up, review, debug or validate a per-workspace environment recipe (disposable cloud sandbox, VM, SSH host or container) in `orca.yaml`. |
| [`orca-plugin-authoring`](https://github.com/stablyai/orca/blob/HEAD/skills/orca-plugin-authoring/SKILL.md) | Build, debug, test and publish Orca plugins: themes, syntaxes, custom editors, sidebar panels, palette commands and worker commands. |
| [`orchestration`](https://github.com/stablyai/orca/blob/HEAD/skills/orchestration/SKILL.md) | Run work in separate Orca worker agents and get results back: task DAGs, ask/reply, decision gates, fan-out across worktrees or a different agent. |

## Agents (0)

_No agents found._
