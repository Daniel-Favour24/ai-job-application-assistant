# AI Job Application Assistant (Claude Code + LaTeX)

A simple, AI-driven workflow for tailoring CVs, cover letters, and tracking job
applications — built so a **non-technical person never has to touch the terminal**.

You paste a job posting and say "apply"; Claude Code reads your profile, checks the fit,
writes a tailored CV and cover letter (in English or German), turns them into PDFs, and
keeps a record of every application. Designed here for an **International Business
Administration** student applying to working-student, internship, trainee, and junior
business roles in Germany — but easy to adapt to any field.

> Based on the original pipeline by [dalyl-zero](https://github.com/dalyl-zero/ai-job-applications),
> reworked to be Claude Code-driven and beginner-friendly.

## How it works

The brain of the system is **`CLAUDE.md`**, which Claude Code loads automatically. You
just talk to Claude Code in plain language (French, English, or German). It runs every
script and compiles every PDF for you — no commands to type.

- **`profile.md`** — your background (Claude Code can fill this in by interviewing you).
- **`job_description.md`** — the posting you're targeting.
- **`references/`** — optional supporting documents.
- Status updates like "I applied", "interview", "rejected", "offer".

It produces:

- `resumes/resume.tex` → CV PDF
- `cover_letters/cover_letter.tex` → cover letter PDF
- `tracker.md` — your application history
- Archived PDFs after you confirm a submission.

Templates (`template_en.tex`, `template_de.tex`, …) are read-only seeds.

## Getting started

See **[DEMARRER.md](DEMARRER.md)** for the plain-language quickstart (Windows).

One-time tools to install: Claude Code, MiKTeX (LaTeX), Python, and Git. After that,
just open the folder in Claude Code and talk to it.

## Privacy

This repo holds personal data once in use (your profile, applications, PDFs). **Keep it
private.** Only publish a sanitized, data-free copy if you want to share the system itself.

## License

Apache-2.0 (inherited from the original project).
