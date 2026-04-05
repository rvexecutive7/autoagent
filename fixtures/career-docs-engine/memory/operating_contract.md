# Career-docs-engine — operating contract (autonomous runner)

This file describes how the **semi-autonomous pipeline** is allowed to behave. It is **not** executed as code; it guides humans and agents.

## Scope

- **Inbound:** Tasks arrive only via the existing **JSON queue** (`memory/tasks_todo.json`) and the existing **Telegram intake** path that appends those tasks. **No inbox reading** is added.
- **Telegram execution:** `/generate_resume` must resolve to **`spawnSync` → `scripts/telegram_intake.py`** (dist patch or equivalent), then **queue + detached `run_next_task.py`**. Generation, export, and email are **never** owned by a generic chat agent improvising shell steps; only `run_next_task.py` and its subprocesses may run the pipeline.
- **Outbound:** Email is **outbound-only**, **fixed sender/recipient**, implemented only in `scripts/send_package.py`. **Do not** weaken password handling or path allowlists there.
- **Generation:** `scripts/generate_documents.py` remains the single generator; `resume_mode` is **`executive_full`** by default, **`executive_compact`** when set on the task.

## Pipeline stages (conceptual planner + gates)

1. **Plan** — Select the next **pending** task with valid `jd_text`, `role_title`, `company_name`.
2. **Source validation** — `scripts/validate_sources.py` must pass before any generation.
3. **Generation** — Run `generate_documents.py` for that task.
4. **QA review** — `scripts/qa_review.py` checks outputs (content + optional export).
5. **Export verification** — If exports are expected, resume/cover **DOCX and/or PDF** must exist for the same timestamp stem as the Markdown outputs.
6. **Delivery** — Run `send_package.py` only if QA passed and email is not skipped.
7. **Report + backlog** — Write runner and QA reports under `outputs/`; append lessons or ideas to `memory/improvement_backlog.json`.

## Failure policy

| Failure | Queue / files | Email |
|--------|----------------|-------|
| Source validation | Task stays **pending** in `tasks_todo.json`. Source-gap report written. | Not sent |
| Generation | Task recorded as failed; no email. | Not sent |
| QA | Task moved to **done** with `delivery_complete: false`. QA report written. | **Not** sent |
| Email | Generated files **kept**. Delivery failure report. `delivery_complete: false`. | Failed |

## Human touchpoints

- Fix source files when validation fails.
- Fix memory or JD when QA fails (or adjust checks if they are wrong).
- Re-queue a **new** task if you need a full re-run after a QA failure (the failed run remains in `tasks_done.json` for audit).
