# cursor/plugins

[https://github.com/cursor/plugins](https://github.com/cursor/plugins) · list: [Coding like an engineer](README.md) · captured 2026-12-17

## What it is for

The Cursor plugin specification plus the official Cursor plugins marketplace. Each plugin is a directory with a `.cursor-plugin/plugin.json` manifest bundling skills, agents, rules or MCP config. The bundles cover team workflows (CI, review, shipping), thermo-nuclear code review, the Ralph loop, continual-learning memory for `AGENTS.md`, agent-compatibility audits, the pstack engineering-principles set, and third-party integrations (Google Workspace, Redocly, Tailscale, X and others).

**Use it when:** You want ready-made engineering workflows (fix CI, review and ship a PR, harsh code-quality review, verify a claim) or you are writing a Cursor plugin of your own.

Skill counts exclude the per-tool duplicate under `harness/pstack/claude-code/`. Descriptions marked "not captured" were not in the cached frontmatter.

## How it works

```mermaid
flowchart LR
  M["Marketplace + plugin.json manifests"] --> TK["cursor-team-kit"]
  M --> TH["thermos"]
  M --> PS["pstack + dyl-stack"]
  M --> OT["ralph-loop, teaching, continual-learning"]
  M --> TP["third_party integrations"]
  TK --> CI["fix-ci / loop-on-ci"]
  TK --> SH["review-and-ship"]
  TH --> RV["Parallel thermo-nuclear review subagents"]
  PS --> PR["principle-* skills + tdd, arena, swarm"]
  CP["create-plugin"] --> M
```

## Skills (126)

| Skill | What it does / when to use |
|---|---|
| [`advisor`](https://github.com/cursor/plugins/blob/HEAD/advisor/skills/advisor/SKILL.md) | Advisor mode: consult a stronger or different model at key checkpoints (major decisions, when stuck, before declaring done). Only on `/advisor` or explicit request. |
| [`check-agent-compatibility`](https://github.com/cursor/plugins/blob/HEAD/agent-compatibility/skills/check-agent-compatibility/SKILL.md) | Run the full repository compatibility pass: scanner score, startup path, validation loop and docs reliability, using four review subagents. |
| [`cli-for-agents`](https://github.com/cursor/plugins/blob/HEAD/cli-for-agent/skills/cli-for-agents/SKILL.md) | Design or review CLIs so coding agents can run them reliably: non-interactive flags, layered `--help` with examples, stdin, actionable errors, idempotency, dry-run. |
| [`continual-learning`](https://github.com/cursor/plugins/blob/HEAD/continual-learning/skills/continual-learning/SKILL.md) | Orchestrate continual learning by delegating transcript mining and `AGENTS.md` updates to `agents-memory-updater`. |
| [`create-plugin-scaffold`](https://github.com/cursor/plugins/blob/HEAD/create-plugin/skills/create-plugin-scaffold/SKILL.md) | Create a new Cursor plugin scaffold with a valid manifest, component directories and marketplace wiring. |
| [`review-plugin-submission`](https://github.com/cursor/plugins/blob/HEAD/create-plugin/skills/review-plugin-submission/SKILL.md) | Audit a Cursor plugin for marketplace readiness: manifests, component metadata, discovery paths, submission quality. |
| [`cursor-sdk`](https://github.com/cursor/plugins/blob/HEAD/cursor-sdk/skills/cursor-sdk/SKILL.md) | Guide building apps, scripts, CI pipelines or automations on the Cursor TypeScript SDK (`@cursor/sdk`). |
| [`check-compiler-errors`](https://github.com/cursor/plugins/blob/HEAD/cursor-team-kit/skills/check-compiler-errors/SKILL.md) | Run compile and type-check commands and report failures, fixing the highest-confidence issues first. |
| [`control-cli`](https://github.com/cursor/plugins/blob/HEAD/cursor-team-kit/skills/control-cli/SKILL.md) | Build or adapt a local harness to drive, inspect and profile an interactive CLI or TUI (UX checks, startup regressions, leaks, hangs). |
| [`control-ui`](https://github.com/cursor/plugins/blob/HEAD/cursor-team-kit/skills/control-ui/SKILL.md) | Build or adapt a local browser/CDP harness to drive and inspect a web, IDE or Electron UI: screenshots, accessibility snapshots, perf profiles, visual diffs. |
| [`deslop`](https://github.com/cursor/plugins/blob/HEAD/cursor-team-kit/skills/deslop/SKILL.md) | Check the diff against main and remove AI-generated slop: needless comments, abnormal defensive checks, `any` casts. |
| [`fix-ci`](https://github.com/cursor/plugins/blob/HEAD/cursor-team-kit/skills/fix-ci/SKILL.md) | Find failing PR checks, inspect logs or external check links, and apply focused fixes. |
| [`fix-merge-conflicts`](https://github.com/cursor/plugins/blob/HEAD/cursor-team-kit/skills/fix-merge-conflicts/SKILL.md) | Resolve merge conflicts non-interactively, validate build and tests, and finalize. |
| [`get-pr-comments`](https://github.com/cursor/plugins/blob/HEAD/cursor-team-kit/skills/get-pr-comments/SKILL.md) | Fetch and summarize review comments from the active PR into a concise action list. |
| [`loop-on-ci`](https://github.com/cursor/plugins/blob/HEAD/cursor-team-kit/skills/loop-on-ci/SKILL.md) | Monitor PR checks and fix failures until green, using `gh pr checks` as the source of truth. |
| [`make-pr-easy-to-review`](https://github.com/cursor/plugins/blob/HEAD/cursor-team-kit/skills/make-pr-easy-to-review/SKILL.md) | Prepare a PR for review: clean noisy history, improve the description, add reviewer guidance without changing behavior. |
| [`new-branch-and-pr`](https://github.com/cursor/plugins/blob/HEAD/cursor-team-kit/skills/new-branch-and-pr/SKILL.md) | Create a fresh branch from latest main, complete the work and open a pull request. |
| [`pr-review-canvas`](https://github.com/cursor/plugins/blob/HEAD/cursor-team-kit/skills/pr-review-canvas/SKILL.md) | Generate an interactive PR review walkthrough as HTML: core vs mechanical files, annotations, moved-code detection. |
| [`review-and-ship`](https://github.com/cursor/plugins/blob/HEAD/cursor-team-kit/skills/review-and-ship/SKILL.md) | Review the branch for bugs, intent fit and test coverage; run or write tests; commit; open or update a PR. |
| [`run-smoke-tests`](https://github.com/cursor/plugins/blob/HEAD/cursor-team-kit/skills/run-smoke-tests/SKILL.md) | Run Playwright smoke tests, debug failures and verify fixes. |
| [`thermo-nuclear-code-quality-review`](https://github.com/cursor/plugins/blob/HEAD/cursor-team-kit/skills/thermo-nuclear-code-quality-review/SKILL.md) | Extremely strict maintainability review of abstraction quality, giant files and spaghetti-condition growth. |
| [`verify-this`](https://github.com/cursor/plugins/blob/HEAD/cursor-team-kit/skills/verify-this/SKILL.md) | Verify a claim with fresh local evidence: restate it falsifiably, capture baseline and treatment, return VERIFIED / NOT VERIFIED / INCONCLUSIVE. |
| [`weekly-review`](https://github.com/cursor/plugins/blob/HEAD/cursor-team-kit/skills/weekly-review/SKILL.md) | Weekly synthesis of your authored commits with highlights by bugfix, tech debt and net-new work. |
| [`what-did-i-get-done`](https://github.com/cursor/plugins/blob/HEAD/cursor-team-kit/skills/what-did-i-get-done/SKILL.md) | Summarize your authored commits over a chosen period into a concise update. |
| [`workflow-from-chats`](https://github.com/cursor/plugins/blob/HEAD/cursor-team-kit/skills/workflow-from-chats/SKILL.md) | Extract durable working preferences from recent chats and turn them into skills, rules or workflow docs. |
| [`docs-canvas`](https://github.com/cursor/plugins/blob/HEAD/docs-canvas/skills/docs-canvas/SKILL.md) | Render a documentation-style Cursor Canvas (architecture notes, API references, walkthroughs) with sections, TOC and cross-references. |
| [`build-figma`](https://github.com/cursor/plugins/blob/HEAD/dyl-stack/skills/build-figma/SKILL.md) | Implement a Figma design URL in the repo: Figma MCP intake, map nodes to the repo's own design system, then a visual judge. |
| [`dyl-mode`](https://github.com/cursor/plugins/blob/HEAD/dyl-stack/skills/dyl-mode/SKILL.md) | A personal agent style on top of pstack: concise verified delivery, root causes over patches, live UI proof, hard merge gates. |
| [`dyl-ready-pr`](https://github.com/cursor/plugins/blob/HEAD/dyl-stack/skills/dyl-ready-pr/SKILL.md) | Get one PR merge-ready: deep review until green, mark ready, resolve conflicts, babysit CI and comments. |
| [`dyl-review`](https://github.com/cursor/plugins/blob/HEAD/dyl-stack/skills/dyl-review/SKILL.md) | Draft a PR review in a personal style: up to 7 copy-pasteable asks and one green/yellow/red call. Never posts to the PR. |
| [`principle-the-algorithm`](https://github.com/cursor/plugins/blob/HEAD/dyl-stack/skills/principle-the-algorithm/SKILL.md) | Before designing a non-trivial change: question the requirement, delete, optimize, accelerate, automate, in that order. |
| [`add-dictation`](https://github.com/cursor/plugins/blob/HEAD/grok-voice/skills/add-dictation/SKILL.md) | Add Grok speech-to-text to an app: mic dictation, live captions, or transcribing files with timestamps and diarization. |
| [`add-read-aloud`](https://github.com/cursor/plugins/blob/HEAD/grok-voice/skills/add-read-aloud/SKILL.md) | Add Grok text-to-speech to an app: read-aloud button, auto-speak, voice output, narration. |
| [`add-voice`](https://github.com/cursor/plugins/blob/HEAD/grok-voice/skills/add-voice/SKILL.md) | Add Grok realtime two-way voice to an app, including replacing an STT-LLM-TTS cascade. |
| [`debug-voice`](https://github.com/cursor/plugins/blob/HEAD/grok-voice/skills/debug-voice/SKILL.md) | Install a dev-only log pipeline for a Grok voice session and run the fix loop from the logs. |
| [`orchestrate`](https://github.com/cursor/plugins/blob/HEAD/orchestrate/skills/orchestrate/SKILL.md) | Description not captured in the cache. |
| [`origin-api`](https://github.com/cursor/plugins/blob/HEAD/origin-apps/skills/origin-api/SKILL.md) | Build on the Cursor Origin API: fetch the live spec first, then follow the rules for credentials, scopes, webhooks, paging and errors. |
| [`port-github-app-to-origin`](https://github.com/cursor/plugins/blob/HEAD/origin-apps/skills/port-github-app-to-origin/SKILL.md) | Description not captured in the cache. |
| [`pr-review-canvas`](https://github.com/cursor/plugins/blob/HEAD/pr-review-canvas/skills/pr-review-canvas/SKILL.md) | Render PR diffs as review canvases grouped by importance (standalone plugin version). |
| [`reproduce-and-fix-issues`](https://github.com/cursor/plugins/blob/HEAD/pstack/automations/benny/skills/reproduce-and-fix-issues/SKILL.md) | Part of the "benny" issue-handling automation. Description not captured in the cache. |
| [`setup-benny`](https://github.com/cursor/plugins/blob/HEAD/pstack/automations/benny/skills/setup-benny/SKILL.md) | Part of the "benny" issue-handling automation. Description not captured in the cache. |
| [`triage-issue-reports`](https://github.com/cursor/plugins/blob/HEAD/pstack/automations/benny/skills/triage-issue-reports/SKILL.md) | Part of the "benny" issue-handling automation. Description not captured in the cache. |
| [`architect`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/architect/SKILL.md) | Sketch types, signatures and module structure before code, then stay in the loop while implementation fills in. |
| [`arena`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/arena/SKILL.md) | Spawn N parallel candidates at the same task, pick a base, graft the strongest parts of the losers into it. |
| [`automate-me`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/automate-me/SKILL.md) | Draft or revise a personal "-mode" skill capturing how you work, optionally from recent transcripts. |
| [`benchmark-checklist`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/benchmark-checklist/SKILL.md) | Vet a performance measurement (limiter, tuning, errors, repeatability, relevance) before reporting or acting on it. |
| [`blast-radius`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/blast-radius/SKILL.md) | Find what a change could break elsewhere before it ships, and prove why it is safe by running real code. |
| [`bro`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/bro/SKILL.md) | Description not captured in the cache. |
| [`correct`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/correct/SKILL.md) | Description not captured in the cache. |
| [`create-formal-verification-skill`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/create-formal-verification-skill/SKILL.md) | Description not captured in the cache. |
| [`create-verification-skill`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/create-verification-skill/SKILL.md) | Description not captured in the cache. |
| [`figure-it-out`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/figure-it-out/SKILL.md) | Description not captured in the cache. |
| [`how`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/how/SKILL.md) | Description not captured in the cache. |
| [`in-your-own-words`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/in-your-own-words/SKILL.md) | Description not captured in the cache. |
| [`interrogate`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/interrogate/SKILL.md) | Description not captured in the cache. |
| [`ketchup-video`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/ketchup-video/SKILL.md) | Description not captured in the cache. |
| [`ketchup`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/ketchup/SKILL.md) | Description not captured in the cache. |
| [`maintain-formal-verification-skill`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/maintain-formal-verification-skill/SKILL.md) | Description not captured in the cache. |
| [`maintain-verification-skill`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/maintain-verification-skill/SKILL.md) | Description not captured in the cache. |
| [`make-bot-ui`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/make-bot-ui/SKILL.md) | Description not captured in the cache. |
| [`no-comments`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/no-comments/SKILL.md) | Description not captured in the cache. |
| [`no-prose`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/no-prose/SKILL.md) | Description not captured in the cache. |
| [`poteto-help`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/poteto-help/SKILL.md) | Description not captured in the cache. |
| [`poteto-mode`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/poteto-mode/SKILL.md) | Description not captured in the cache. |
| [`principle-attack-the-premise`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/principle-attack-the-premise/SKILL.md) | Description not captured in the cache. |
| [`principle-boundary-discipline`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/principle-boundary-discipline/SKILL.md) | Description not captured in the cache. |
| [`principle-build-the-lever`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/principle-build-the-lever/SKILL.md) | Description not captured in the cache. |
| [`principle-encode-lessons-in-structure`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/principle-encode-lessons-in-structure/SKILL.md) | Description not captured in the cache. |
| [`principle-exhaust-the-design-space`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/principle-exhaust-the-design-space/SKILL.md) | Description not captured in the cache. |
| [`principle-experience-first`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/principle-experience-first/SKILL.md) | Description not captured in the cache. |
| [`principle-explain-the-number`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/principle-explain-the-number/SKILL.md) | Description not captured in the cache. |
| [`principle-fix-root-causes`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/principle-fix-root-causes/SKILL.md) | Description not captured in the cache. |
| [`principle-foundational-thinking`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/principle-foundational-thinking/SKILL.md) | Description not captured in the cache. |
| [`principle-guard-the-context-window`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/principle-guard-the-context-window/SKILL.md) | Description not captured in the cache. |
| [`principle-laziness-protocol`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/principle-laziness-protocol/SKILL.md) | Description not captured in the cache. |
| [`principle-make-operations-idempotent`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/principle-make-operations-idempotent/SKILL.md) | Description not captured in the cache. |
| [`principle-migrate-callers-then-delete-legacy-apis`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/principle-migrate-callers-then-delete-legacy-apis/SKILL.md) | Description not captured in the cache. |
| [`principle-minimize-reader-load`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/principle-minimize-reader-load/SKILL.md) | Description not captured in the cache. |
| [`principle-model-the-domain`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/principle-model-the-domain/SKILL.md) | Description not captured in the cache. |
| [`principle-never-block-on-the-human`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/principle-never-block-on-the-human/SKILL.md) | Description not captured in the cache. |
| [`principle-outcome-oriented-execution`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/principle-outcome-oriented-execution/SKILL.md) | Description not captured in the cache. |
| [`principle-prove-it-works`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/principle-prove-it-works/SKILL.md) | Description not captured in the cache. |
| [`principle-redesign-from-first-principles`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/principle-redesign-from-first-principles/SKILL.md) | Description not captured in the cache. |
| [`principle-separate-before-serializing-shared-state`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/principle-separate-before-serializing-shared-state/SKILL.md) | Description not captured in the cache. |
| [`principle-sequence-verifiable-units`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/principle-sequence-verifiable-units/SKILL.md) | Description not captured in the cache. |
| [`principle-subtract-before-you-add`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/principle-subtract-before-you-add/SKILL.md) | Description not captured in the cache. |
| [`principle-test-behavior-not-implementation`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/principle-test-behavior-not-implementation/SKILL.md) | Description not captured in the cache. |
| [`principle-type-system-discipline`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/principle-type-system-discipline/SKILL.md) | Description not captured in the cache. |
| [`recall`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/recall/SKILL.md) | Description not captured in the cache. |
| [`reflect`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/reflect/SKILL.md) | Description not captured in the cache. |
| [`reframe`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/reframe/SKILL.md) | Description not captured in the cache. |
| [`setup-pstack`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/setup-pstack/SKILL.md) | Description not captured in the cache. |
| [`sharpen`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/sharpen/SKILL.md) | Description not captured in the cache. |
| [`show-me-your-work`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/show-me-your-work/SKILL.md) | Description not captured in the cache. |
| [`statechart`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/statechart/SKILL.md) | Description not captured in the cache. |
| [`swarm`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/swarm/SKILL.md) | Description not captured in the cache. |
| [`tdd`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/tdd/SKILL.md) | Description not captured in the cache. |
| [`teach`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/teach/SKILL.md) | Description not captured in the cache. |
| [`technical-writing`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/technical-writing/SKILL.md) | Description not captured in the cache. |
| [`typescript-best-practices`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/typescript-best-practices/SKILL.md) | Description not captured in the cache. |
| [`unslop`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/unslop/SKILL.md) | Description not captured in the cache. |
| [`why`](https://github.com/cursor/plugins/blob/HEAD/pstack/skills/why/SKILL.md) | Description not captured in the cache. |
| [`cancel-ralph`](https://github.com/cursor/plugins/blob/HEAD/ralph-loop/skills/cancel-ralph/SKILL.md) | Cancel a running Ralph loop. (Description not captured; inferred from the name.) |
| [`ralph-loop-help`](https://github.com/cursor/plugins/blob/HEAD/ralph-loop/skills/ralph-loop-help/SKILL.md) | Help for the Ralph loop. (Description not captured; inferred from the name.) |
| [`ralph-loop`](https://github.com/cursor/plugins/blob/HEAD/ralph-loop/skills/ralph-loop/SKILL.md) | Iterative self-referential AI loop using the Ralph Wiggum technique (from the marketplace listing). |
| [`create-learning-path`](https://github.com/cursor/plugins/blob/HEAD/teaching/skills/create-learning-path/SKILL.md) | Skill mapping and practice plans (from the teaching plugin listing). |
| [`run-learning-retrospective`](https://github.com/cursor/plugins/blob/HEAD/teaching/skills/run-learning-retrospective/SKILL.md) | Learning retrospectives (from the teaching plugin listing). |
| [`thermo-nuclear-code-quality-review`](https://github.com/cursor/plugins/blob/HEAD/thermos/skills/thermo-nuclear-code-quality-review/SKILL.md) | Harsh code-quality rubric review (thermos plugin version). Description not captured in the cache. |
| [`thermo-nuclear-review`](https://github.com/cursor/plugins/blob/HEAD/thermos/skills/thermo-nuclear-review/SKILL.md) | Deep security/correctness audit of a branch with parallel subagents (from the plugin listing). |
| [`thermos`](https://github.com/cursor/plugins/blob/HEAD/thermos/skills/thermos/SKILL.md) | Thermos orchestration and optional merge-ready PR flow (from the plugin listing). |
| [`google-docs`](https://github.com/cursor/plugins/blob/HEAD/third_party/google-docs/skills/google-docs/SKILL.md) | Third-party Google Docs integration. Description not captured in the cache. |
| [`google-drive`](https://github.com/cursor/plugins/blob/HEAD/third_party/google-drive/skills/google-drive/SKILL.md) | Third-party Google Drive integration. Description not captured in the cache. |
| [`google-sheets`](https://github.com/cursor/plugins/blob/HEAD/third_party/google-sheets/skills/google-sheets/SKILL.md) | Third-party Google Sheets integration. Description not captured in the cache. |
| [`google-slides`](https://github.com/cursor/plugins/blob/HEAD/third_party/google-slides/skills/google-slides/SKILL.md) | Third-party Google Slides integration. Description not captured in the cache. |
| [`safe-transactions`](https://github.com/cursor/plugins/blob/HEAD/third_party/morpho/skills/safe-transactions/SKILL.md) | Third-party Morpho skill. Description not captured in the cache. |
| [`personalize-with-prosocial`](https://github.com/cursor/plugins/blob/HEAD/third_party/prosocial/skills/personalize-with-prosocial/SKILL.md) | Third-party Prosocial skill. Description not captured in the cache. |
| [`recheck-config`](https://github.com/cursor/plugins/blob/HEAD/third_party/redocly/skills/recheck-config/SKILL.md) | Third-party Redocly skill. Description not captured in the cache. |
| [`recheck-lint`](https://github.com/cursor/plugins/blob/HEAD/third_party/redocly/skills/recheck-lint/SKILL.md) | Third-party Redocly skill. Description not captured in the cache. |
| [`redocly-api-docs`](https://github.com/cursor/plugins/blob/HEAD/third_party/redocly/skills/redocly-api-docs/SKILL.md) | Third-party Redocly skill. Description not captured in the cache. |
| [`redocly-authoring`](https://github.com/cursor/plugins/blob/HEAD/third_party/redocly/skills/redocly-authoring/SKILL.md) | Third-party Redocly skill. Description not captured in the cache. |
| [`redocly-cli`](https://github.com/cursor/plugins/blob/HEAD/third_party/redocly/skills/redocly-cli/SKILL.md) | Third-party Redocly skill. Description not captured in the cache. |
| [`redocly-lint-rules`](https://github.com/cursor/plugins/blob/HEAD/third_party/redocly/skills/redocly-lint-rules/SKILL.md) | Third-party Redocly skill. Description not captured in the cache. |
| [`redocly`](https://github.com/cursor/plugins/blob/HEAD/third_party/redocly/skills/redocly/SKILL.md) | Third-party Redocly skill. Description not captured in the cache. |
| [`tailscale-setup`](https://github.com/cursor/plugins/blob/HEAD/third_party/tailscale/skills/tailscale-setup/SKILL.md) | Third-party Tailscale skill. Description not captured in the cache. |
| [`x-money-guide`](https://github.com/cursor/plugins/blob/HEAD/third_party/x-money/skills/x-money-guide/SKILL.md) | Third-party X Money skill. Description not captured in the cache. |
| [`x-api-mcp-guide`](https://github.com/cursor/plugins/blob/HEAD/third_party/x/skills/x-api-mcp-guide/SKILL.md) | Third-party X API / MCP skill. Description not captured in the cache. |

## Agents (14)

| Agent | What it does / when to use |
|---|---|
| [`advisor-subagent`](https://github.com/cursor/plugins/blob/HEAD/advisor/agents/advisor-subagent.md) | The stronger-model consultant used by the `advisor` skill. Description not captured in the cache. |
| [`compatibility-scan-review`](https://github.com/cursor/plugins/blob/HEAD/agent-compatibility/agents/compatibility-scan-review.md) | Runs the compatibility CLI and captures the raw repository score and main issues. |
| [`docs-reliability-review`](https://github.com/cursor/plugins/blob/HEAD/agent-compatibility/agents/docs-reliability-review.md) | Audits docs against reality (agent-compatibility pass). |
| [`startup-review`](https://github.com/cursor/plugins/blob/HEAD/agent-compatibility/agents/startup-review.md) | Audits the repository's startup path (agent-compatibility pass). |
| [`validation-review`](https://github.com/cursor/plugins/blob/HEAD/agent-compatibility/agents/validation-review.md) | Audits the repository's validation loop (agent-compatibility pass). |
| [`agents-memory-updater`](https://github.com/cursor/plugins/blob/HEAD/continual-learning/agents/agents-memory-updater.md) | Mines prior transcripts and updates `AGENTS.md` with high-signal bullets only. |
| [`plugin-architect`](https://github.com/cursor/plugins/blob/HEAD/create-plugin/agents/plugin-architect.md) | Plans the structure of a new plugin. Description not captured in the cache. |
| [`ci-watcher`](https://github.com/cursor/plugins/blob/HEAD/cursor-team-kit/agents/ci-watcher.md) | Watches PR checks for the team-kit CI skills. Description not captured in the cache. |
| [`thermo-nuclear-code-quality-review`](https://github.com/cursor/plugins/blob/HEAD/cursor-team-kit/agents/thermo-nuclear-code-quality-review.md) | Agent form of the strict maintainability review. Description not captured in the cache. |
| [`dyl-agent`](https://github.com/cursor/plugins/blob/HEAD/dyl-stack/agents/dyl-agent.md) | Agent for the dyl-stack personal-style workflow. Description not captured in the cache. |
| [`comment-sicko`](https://github.com/cursor/plugins/blob/HEAD/pstack/agents/comment-sicko.md) | pstack agent concerned with code comments. Description not captured in the cache. |
| [`poteto-agent`](https://github.com/cursor/plugins/blob/HEAD/pstack/agents/poteto-agent.md) | Agent for the pstack personal-style workflow. Description not captured in the cache. |
| [`thermo-nuclear-code-quality-review-subagent`](https://github.com/cursor/plugins/blob/HEAD/thermos/agents/thermo-nuclear-code-quality-review-subagent.md) | Parallel subagent for the code-quality rubric review. Description not captured in the cache. |
| [`thermo-nuclear-review-subagent`](https://github.com/cursor/plugins/blob/HEAD/thermos/agents/thermo-nuclear-review-subagent.md) | Parallel subagent for the deep security/correctness audit. Description not captured in the cache. |
