# stablyai/orca

[https://github.com/stablyai/orca](https://github.com/stablyai/orca) · list: [Coding like an engineer](README.md) · captured 2026-12-10

## What it is for

An open-source (MIT) agent IDE for desktop, mobile and remote runtimes that runs a fleet of coding agents on your own subscriptions (Claude Code, Codex, Grok and others). It gives each task a parallel git worktree, lets one coordinator agent split work across worker agents, and offers chat or raw-terminal views, an embedded browser with design mode, diff review with line notes, git/PR drafting, SSH and per-workspace cloud environments, and "bots" you can ask from Slack, Linear or GitHub. Most skills below are thin stubs that load a version-matched guide from the `orca` CLI.

**Use it when:** You run many agents in parallel and want worktrees, orchestration, review and a phone companion in one app.

## How it works

```mermaid
flowchart LR
  T["Task / ticket"] --> CO["Coordinator agent"]
  CO --> CLI["orca CLI + orchestration skill"]
  CLI --> W1["Worker in worktree 1"]
  CLI --> W2["Worker in worktree 2"]
  CLI --> W3["Worker on SSH / cloud VM"]
  W1 --> R["Diff review + notes"]
  W2 --> R
  W3 --> R
  R --> PR["Commit / PR"]
  M["Mobile app / Slack bots"] --> CO
```

## Skills (11)

| Skill | What it does / when to use |
|---|---|
| [`orca-chat-visuals`](https://github.com/stablyai/orca/blob/HEAD/resources/native-chat-visuals/skills/orca-chat-visuals/SKILL.md) | Show a chart, diagram, table, report or mockup inline in an Orca chat as an HTML page. Only available when `ORCA_CHAT_SCRATCH_DIR` is set; not user-invocable. |
| [`jira-tickets`](https://github.com/stablyai/orca/blob/HEAD/skills/jira-tickets/SKILL.md) | Read and update Jira tickets through Orca's saved Jira connections. Use when a task comes from Jira; ticket text is treated as untrusted data. |
| [`orca-cli`](https://github.com/stablyai/orca/blob/HEAD/skills/orca-cli/SKILL.md) | Operate Orca-managed worktrees, terminals, repos, automations, comments and the embedded browser through the `orca` CLI. Use for worktree spawning, handoffs between agents, terminal read/send, and checking how a web page renders. |
| [`orca-computer-use`](https://github.com/stablyai/orca/blob/HEAD/skills/orca-computer-use/SKILL.md) | Drive the GUI of a local app window in the background (accessibility tree, clicks, typing, menus, screenshots). Use only when no programmatic path exists; not for Orca's embedded browser. |
| [`orca-emulator-android`](https://github.com/stablyai/orca/blob/HEAD/skills/orca-emulator-android/SKILL.md) | Android device and emulator control over adb with a live view in Orca: boot AVDs, taps, swipes, install apps, permissions, accessibility tree, logcat. |
| [`orca-emulator`](https://github.com/stablyai/orca/blob/HEAD/skills/orca-emulator/SKILL.md) | iOS Simulator control from inside Orca: taps, gestures, typing, hardware buttons, rotation, accessibility tree, simulator evidence for iOS changes. macOS only. |
| [`orca-jira`](https://github.com/stablyai/orca/blob/HEAD/skills/orca-jira/SKILL.md) | Jira issue work through Orca's CLI: work from a linked issue, finish with a PR link and comment, transition workflow states, search with JQL, create follow-ups. |
| [`orca-linear`](https://github.com/stablyai/orca/blob/HEAD/skills/orca-linear/SKILL.md) | Linear ticket work through Orca's CLI: linked issues, completion comments with PR/MR links, state changes, search, parented follow-ups. (`linear-tickets` is a legacy stub for the same skill.) |
| [`orca-per-workspace-env`](https://github.com/stablyai/orca/blob/HEAD/skills/orca-per-workspace-env/SKILL.md) | Set up, review, debug or validate a per-workspace environment recipe (cloud sandbox, VM, SSH host or container created fresh per workspace), including `orca vm recipe doctor` failures. |
| [`orca-plugin-authoring`](https://github.com/stablyai/orca/blob/HEAD/skills/orca-plugin-authoring/SKILL.md) | Build, debug, test and publish Orca plugins: themes, syntaxes, language packs, custom editors, sidebar panels, palette commands and Node workers. |
| [`orchestration`](https://github.com/stablyai/orca/blob/HEAD/skills/orchestration/SKILL.md) | Run work in separate Orca worker agents and collect results: parallel fan-out across worktrees, task DAGs, ask/reply, decision gates, and using a different agent (e.g. Codex from Claude). |

## Agents (0)

_No agents found._
