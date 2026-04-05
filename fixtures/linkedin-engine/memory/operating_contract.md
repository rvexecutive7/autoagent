# Operating contract — linkedin-engine

1. **Outputs** land in `outputs/`; tasks tracked in `memory/tasks_todo.json` / `tasks_done.json`.
2. **Telegram:** `/add_linkedin_post` is **deterministic** — `spawnSync` → `scripts/telegram_intake.py` → queue → detached **`run_next_task.py`**. Draft generation is not delegated to an open-ended agent path.
3. **QA** — run global `scripts/qa_review.py --project linkedin-engine` after substantive runs; extend rules in `memory/qa_checklist.md`.
4. **Safety** — do not embed API keys, tokens, or private DMs in markdown outputs; do not change Telegram/email routing from this lane without human review.
5. **Self-improvement** — failures and themes go to `memory/improvement_backlog.json`; proposals live under workspace `outputs/improvements/linkedin-engine/`.
