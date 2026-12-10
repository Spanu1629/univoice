# Architecture — univoice

<!-- graffino-agentic:begin v1 -->
> How this repo is built, generated from the code at backfill and kept current by
> whoever changes the structure. The code wins: when this page is wrong, fix it.
<!-- graffino-agentic:end -->

## Overview

The repository starts with agent workflows and project documentation.
Application scope and runtime architecture are open in Q-001 and Q-002.

## Parts

| Part | Path | Responsibility |
|---|---|---|
| Agent instructions | `AGENTS.md` | Shared rules and knowledge gates |
| Workflow skills | `.claude/skills/`, `.agents/skills/` | Planning and building |
| Agent roles | `.claude/agents/`, `.codex/agents/` | Scoped planning and building |
| Knowledge ledger | `docs/agents/` | Decisions, patterns, contracts, and open questions |

## Data flow

The ledger lint reads entries in `docs/agents/`. Its fix mode regenerates indexes from those entries.

## Build, deploy, runtime

See sections 2 and 5 in [AGENTS.md](../../AGENTS.md). Project commands and delivery are open in Q-003 and Q-004.
