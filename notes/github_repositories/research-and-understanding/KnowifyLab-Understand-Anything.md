# KnowifyLab/Understand-Anything

[https://github.com/KnowifyLab/Understand-Anything](https://github.com/KnowifyLab/Understand-Anything) · list: [Research & understanding](README.md) · captured 2026-12-17

## What it is for

Turns any codebase, knowledge base, wiki or Figma file into an interactive knowledge graph you can explore, search and ask questions about (MIT). A multi-agent pipeline scans the project, analyzes files, assigns architecture layers, builds guided tours and reviews the graph, then serves a dashboard. It works with Claude Code, Codex, Cursor, Copilot, Gemini CLI and more. This note uses a separate file name because the earlier note `Egonex-AI/Understand-Anything` already uses `Understand-Anything.md`; the two may be the same project under a new owner.

**Use it when:** You are onboarding to an unfamiliar codebase, want to see what a diff touches, or want business-domain flows or a design/wiki graph.

## How it works

```mermaid
flowchart LR
  P["/understand"] --> S["project-scanner"]
  S --> F["file-analyzer batches"]
  F --> A["architecture-analyzer layers"]
  A --> T["tour-builder"]
  T --> R["graph-reviewer"]
  R --> D["Dashboard"]
  D --> C["/understand-chat, -explain, -diff, -onboard"]
  P2["/understand-domain, -knowledge, -figma"] --> D
```

## Skills (10)

| Skill | What it does / when to use |
|---|---|
| [`understand-chat`](https://github.com/KnowifyLab/Understand-Anything/blob/HEAD/understand-anything-plugin/skills/understand-chat/SKILL.md) | Ask questions about a codebase using ranked, token-bounded knowledge-graph context and source snippets. |
| [`understand-dashboard`](https://github.com/KnowifyLab/Understand-Anything/blob/HEAD/understand-anything-plugin/skills/understand-dashboard/SKILL.md) | Launch the interactive web dashboard (BM25+ search) to visualize the project's knowledge graph. |
| [`understand-diff`](https://github.com/KnowifyLab/Understand-Anything/blob/HEAD/understand-anything-plugin/skills/understand-diff/SKILL.md) | Analyze git diffs or PRs: what changed, affected components and risks, using exact file mapping and one-hop graph impact. |
| [`understand-domain`](https://github.com/KnowifyLab/Understand-Anything/blob/HEAD/understand-anything-plugin/skills/understand-domain/SKILL.md) | Extract business domain knowledge (domains, flows, steps) and generate an interactive domain flow graph. |
| [`understand-explain`](https://github.com/KnowifyLab/Understand-Anything/blob/HEAD/understand-anything-plugin/skills/understand-explain/SKILL.md) | Deep-dive explanation of a file, function, module, business flow, article or design component. |
| [`understand-figma`](https://github.com/KnowifyLab/Understand-Anything/blob/HEAD/understand-anything-plugin/skills/understand-figma/SKILL.md) | Analyze a Figma file via the REST API into a design knowledge graph (pages, screens, components, tokens). |
| [`understand-knowledge`](https://github.com/KnowifyLab/Understand-Anything/blob/HEAD/understand-anything-plugin/skills/understand-knowledge/SKILL.md) | Analyze a Karpathy-pattern LLM wiki into a knowledge graph with entity extraction and topic clustering. |
| [`understand-onboard`](https://github.com/KnowifyLab/Understand-Anything/blob/HEAD/understand-anything-plugin/skills/understand-onboard/SKILL.md) | Generate an onboarding guide for new team members from the architecture and tour. |
| [`understand-publish`](https://github.com/KnowifyLab/Understand-Anything/blob/HEAD/understand-anything-plugin/skills/understand-publish/SKILL.md) | Publish the knowledge graph to Understand Anything Cloud to share with a team or publicly. |
| [`understand`](https://github.com/KnowifyLab/Understand-Anything/blob/HEAD/understand-anything-plugin/skills/understand/SKILL.md) | Analyze a codebase and produce an interactive knowledge graph of architecture, components and relationships. |

## Agents (12)

| Agent | What it does / when to use |
|---|---|
| [`architecture-analyzer`](https://github.com/KnowifyLab/Understand-Anything/blob/HEAD/understand-anything-plugin/agents/architecture-analyzer.md) | Identifies logical architectural layers from file structure, summaries and imports, and assigns every file to one layer. |
| [`article-analyzer`](https://github.com/KnowifyLab/Understand-Anything/blob/HEAD/understand-anything-plugin/agents/article-analyzer.md) | Extracts knowledge-graph nodes and edges (entities, claims, implicit relationships, topics) from markdown. |
| [`assemble-reviewer`](https://github.com/KnowifyLab/Understand-Anything/blob/HEAD/understand-anything-plugin/agents/assemble-reviewer.md) | Reviews the merged graph for semantic issues, recovers dropped nodes/edges and fills cross-batch gaps. |
| [`code-lesson-writer`](https://github.com/KnowifyLab/Understand-Anything/blob/HEAD/understand-anything-plugin/agents/code-lesson-writer.md) | Writes line-range-aligned learning explanations for tour-covered files in the dashboard code viewer. |
| [`container-namer`](https://github.com/KnowifyLab/Understand-Anything/blob/HEAD/understand-anything-plugin/agents/container-namer.md) | Groups files in large layers into small named feature groups instead of "Cluster A". |
| [`design-analyzer`](https://github.com/KnowifyLab/Understand-Anything/blob/HEAD/understand-anything-plugin/agents/design-analyzer.md) | Adds summaries, tags and screen purpose to Figma structural nodes without inventing nodes or edges. |
| [`domain-analyzer`](https://github.com/KnowifyLab/Understand-Anything/blob/HEAD/understand-anything-plugin/agents/domain-analyzer.md) | Extracts business domains, flows and process steps into a `domain-graph.json`. |
| [`file-analyzer`](https://github.com/KnowifyLab/Understand-Anything/blob/HEAD/understand-anything-plugin/agents/file-analyzer.md) | Analyzes batches of source files into graph nodes and edges (structural script plus LLM semantics). |
| [`graph-reviewer`](https://github.com/KnowifyLab/Understand-Anything/blob/HEAD/understand-anything-plugin/agents/graph-reviewer.md) | Validates the knowledge graph for correctness and completeness and approves or rejects it. |
| [`knowledge-graph-guide`](https://github.com/KnowifyLab/Understand-Anything/blob/HEAD/understand-anything-plugin/agents/knowledge-graph-guide.md) | Helps users understand and query the graph: structure, layers, tours and dashboard use. |
| [`project-scanner`](https://github.com/KnowifyLab/Understand-Anything/blob/HEAD/understand-anything-plugin/agents/project-scanner.md) | Scans a codebase for files, languages, frameworks, import maps and estimated complexity. |
| [`tour-builder`](https://github.com/KnowifyLab/Understand-Anything/blob/HEAD/understand-anything-plugin/agents/tour-builder.md) | Designs 5-15 step guided learning tours through the architecture. |
