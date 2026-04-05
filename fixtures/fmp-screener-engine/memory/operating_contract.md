# Operating contract — fmp-screener-engine

## Deterministic pipelines (not open-ended agent work)

1. **Queue path** — `/add_stock_task` → `scripts/telegram_intake.py` → `memory/tasks_todo.json` → detached **`scripts/run_next_task.py`**. The LLM agent does **not** plan or execute the screener; only these scripts do.
2. **Live screener path** — `/run_screener_now` (Telegram dist patch) → **`scripts/run_screener_now.py`** → runs **`/Users/ralstonvaz/Desktop/fmp-screener/main.py`** with **`.venv/bin/python`** when present → report in **`outputs/`** → subprocess exit code matches `main.py` (failures are visible).
3. **Stages** — `run_next_task.py` logs **six pipeline stages** (repo validation, Python selection, execution, output discovery, structured parse, delivery/status). **`run_screener_now.py`** logs the same six stages for instant runs.
4. **Honest completion** — If `main.py` exits non-zero on a **daily_report** task, stderr and the markdown report state **failure**; `tasks_done.json` includes **`screener_run_ok`** and **`screener_exit_code`**.
5. **Artifacts** — `outputs/` for reports; `logs/` for runners, email, and Telegram-spawned worker logs.
6. **Read-only to real repo** — Engine scripts do **not** edit `/Users/ralstonvaz/Desktop/fmp-screener` source; the screener’s own `main.py` writes `out/` as designed.
7. **Email** — Outbound-only via `send_task_report_email.py`; fixed allowlisted from/to; failures do not roll back completed reports.
8. **No live trades** — Outputs are analytical; actions outside this repo are operator-only.
