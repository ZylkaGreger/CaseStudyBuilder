# CaseStudyBuilder — GitHub Copilot instructions

This repo is a hiring case-study toolkit. It works in **GitHub Copilot (VS Code)** via the three
custom agents in `.github/agents/` — a Copilot port of the original Claude Code plugin. Same content,
different packaging.

## The three agents (chain via handoffs)
1. **`casestudy-designer`** — a role + a real challenge → a fair candidate case (`case.md`) + a frozen
   BARS rubric (`rubric.md`). → hands off to →
2. **`casestudy-evaluator`** — interviewer notes → an evidence-first `scorecard.md`. → hands off to →
3. **`casestudy-debrief`** — scorecards + brain-dump → a `debrief.md` rating the case + reusable lessons.

Invoke an agent from the Copilot Chat agent picker, or type `/` and its name.

## Where things live (all repo-relative)
- **Assessment-practices library** (the ONLY source of case formats + scoring methods, cite by slug):
  `skills/assessment-practices/practices/*.md`
- **Templates** (schemas the agents fill): `templates/{brief,case,rubric,scorecard,debrief,lesson}.md`
- **User work** (your real cases): `case-studies/<slug>/` — real candidate data; keep it private.
- **Lessons loop:** `lessons-learned/*.md`

## Principles the agents hold (apply these in any chat about hiring here)
- **Grounded, never generic** — every format/scoring method traces to a real practice file; if none
  fits, flag a library gap.
- **Fairness is structural** — job-related competencies only (max 5); BARS anchors on behavior not
  demeanor; evidence-before-score; no protected-attribute inference, ever.
- **Decision support, never the decision** — scores inform; a human makes the hire.
- **Sanitize** — candidate-facing material carries no confidential detail; deliverables are never free
  consulting.

## Note on the two packagings
The canonical tool is the Claude Code plugin (`agents/`, `skills/`, `.claude-plugin/`). This `.github/`
port mirrors it for Copilot users. If you change an agent's rules, update **both** the `agents/*.md`
(Claude) and `.github/agents/*.agent.md` (Copilot) copies so they don't drift.
