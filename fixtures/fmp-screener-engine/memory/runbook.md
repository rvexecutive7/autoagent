# Runbook — fmp-screener-engine

## Screener path (source of data)
The live FMP screener project lives here (do not edit it from this lane unless you intend to):

`/Users/ralstonvaz/Desktop/fmp-screener`

This **fmp-screener-engine** project only holds **memory, scripts, logs, and reports** under the OpenClaw workspace.

## Where outputs go
Save reports and generated insights under:

`~/.openclaw/workspace/projects/fmp-screener-engine/outputs/`

Use **date-based filenames**, for example:
- `2026-03-21-daily-top5.md`
- `2026-03-21-deep-dive-AAPL.md`
- `2026-03-21-market-signals.md`

## After each completed task
1. Append a record to **`memory/tasks_done.json`** (id, title, completed_at, output_file, summary).  
2. Update **`memory/current_state.md`** (milestone, last output, known issues).  
3. Remove or update **`memory/tasks_todo.json`** as appropriate.

## Logs
Optional automation or script logs:

`~/.openclaw/workspace/projects/fmp-screener-engine/logs/`

## Source of truth for context
Project brief, voice, and state live in:

`~/.openclaw/workspace/projects/fmp-screener-engine/memory/`
