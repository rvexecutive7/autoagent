# Runbook — linkedin-engine

## Where outputs go
Save all generated content under:

`~/.openclaw/workspace/projects/linkedin-engine/outputs/`

Use **date-based filenames** so drafts are easy to sort and review, for example:
- `2026-03-21_post_short.md`
- `2026-03-21_post_long.md`
- `2026-03-21_article_draft.md`
- `2026-03-21_carousel_outline.md`

## After every completed task
1. **Append or move** the task in `tasks_todo.json` → record completion in **`tasks_done.json`** (with completed date and optional link to the output file).  
2. **Update `current_state.md`** with the new milestone, what shipped, and any blockers.

## Logs (optional)
If you run scripts or automations, keep lightweight logs in:

`~/.openclaw/workspace/projects/linkedin-engine/logs/`

## Source of truth for context
Project memory (brief, voice, state, tasks) lives in:

`~/.openclaw/workspace/projects/linkedin-engine/memory/`

Read those files before generating new content so tone and constraints stay consistent.
