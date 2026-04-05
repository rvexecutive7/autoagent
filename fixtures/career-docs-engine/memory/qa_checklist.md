# QA checklist (post-generation)

Automated checks live in `scripts/qa_review.py`. This list is the human-readable mirror.

## Content — resume

- [ ] No placeholders (`your name`, `{{…}}`, `lorem ipsum`, `TBD`, etc.)
- [ ] `## Professional Experience` contains `###` role blocks and `-` bullets
- [ ] `## Certifications` has at least one real bullet (e.g. Chartered MCIPD)
- [ ] `## Contact` is non-empty and plausible
- [ ] No exact duplicate bullets under the same role
- [ ] No **near-duplicate** bullets under the same role (high word overlap)

## Content — cover letter

- [ ] No placeholders or unfilled template markers
- [ ] **Target company name** from the task appears in the letter body
- [ ] **Target role title** from the task appears in the letter body
- [ ] Evidence paragraphs or template narrative present (existing generator rules)

## Exports (when expected)

- [ ] For the Markdown timestamp stem, **resume** exists as `.docx` and/or `.pdf` under `outputs/`
- [ ] For the same stem, **cover letter** exists as `.docx` and/or `.pdf`
- [ ] Email, when sent, attaches **only** `.pdf` / `.docx` (never `.md`) — enforced in `send_package.py`

## Override

- Set `CAREER_DOCS_EXPECT_EXPORT=0` (or pass `qa_review.py --no-expect-export`) to skip DOCX/PDF presence checks when dependencies (e.g. `python-docx`, LibreOffice) are not installed.
