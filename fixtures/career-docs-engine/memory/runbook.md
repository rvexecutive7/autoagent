# Runbook — career-docs-engine

## Outputs

- All **generated files** go under **`outputs/`** (use clear, dated filenames when multiple versions exist).

## Task hygiene

- Every completed task should update **`tasks_done.json`** and **`current_state.md`** (and remove or update **`tasks_todo.json`** as appropriate).

## Resume package (target)

A full **JD-tailored package** should eventually include:

- Tailored resume **`.docx`**
- Tailored resume **`.pdf`**
- Tailored cover letter **`.docx`**
- Tailored cover letter **`.pdf`**

## Delivery

- **Email** (or other delivery channels) will be added **after** document generation is reliable.

## Inputs (source of truth)

- Project context: **`memory/project_brief.md`**, **`brain.md`**
- Templates: **`templates/`**
- Master profile: **`memory/master_resume_profile.md`**
- Structured experience (Professional Experience source): **`memory/experience_master.md`**
- Achievement bank: **`memory/achievement_bank.md`** (enriches experience bullets)

## Markdown generation (v1)

```bash
python3 scripts/generate_documents.py --jd "Paste full job description here..." \
  --role_title "Optional title" \
  --company_name "Optional company"
```

Writes **`outputs/resume_<timestamp>.md`** and **`outputs/cover_letter_<timestamp>.md`** (no DOCX/PDF yet).
