# deep-research-skill

> OpenClaw skill for recursive, parallel, deep research.

Runs a **breadth × depth** research loop using parallel sub-agents — searches, scrapes, extracts findings, accumulates state, then synthesizes a final markdown report.

## How It Works

```
Query
  └── Orchestrator
        ├── spawns N workers in parallel (breadth)
        │     each: web_search → web_fetch → extract learnings → write JSON
        ├── merges workers → updates state (checkpoint)
        ├── depth > 1? → recurse with top follow-up direction, breadth/2
        └── depth == 1? → synthesize final report
```

## CLI

```bash
node scripts/deep-research.mjs "query here"      # start a run
node scripts/deep-research.mjs --list            # list all runs
node scripts/deep-research.mjs --status <id>     # check progress
node scripts/deep-research.mjs --report <id>     # print report
```

Options: `--breadth N` (default 4) · `--depth N` (default 2) · `--no-vault` · `--no-discord` · `--resume`

## State

All state is persisted to disk after every merge — survives crashes and is resumable:

```
research/
  active/      ← in-progress (checkpoint JSON)
  workers/     ← ephemeral worker outputs
  reports/     ← final markdown reports
  completed/   ← archived state
```

## Fleet Dispatch

Any OpenClaw agent can dispatch a research job:

```
RESEARCH_DISPATCH:
query: "what to research"
breadth: 4
depth: 2
notify_channel: #general
requestedBy: claw
```

## Based On

- [dzhng/deep-research](https://github.com/dzhng/deep-research) — breadth/depth loop pattern
- [GPT Researcher](https://github.com/assafelovic/gpt-researcher) — parallel fetch + "LLMs summarize, never recall"
- [LangGraph open_deep_research](https://github.com/langchain-ai/open_deep_research) — checkpointing pattern

## Part of [OpenClaw](https://github.com/openclaw/openclaw)
