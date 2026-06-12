---
slug: <kebab-case, must equal the filename without .md>
name: <Display Name>
type: format                 # format (candidate-facing exercise) | scoring (evaluation method) | principle (a lens, no timing)
source: <source-slug, e.g. schmidt-hunter-1998 | assessment-center | google-rework | other>
source_url: <link>
modes: [take-home, live-remote, live-onsite]   # formats only — the subset this works well in
candidate_time_min: <int minutes>   # formats only — minimum candidate effort
candidate_time_max: <int minutes>   # formats only — keep candidate time humane
tags: [<freeform>, <e.g. problem-solving, stakeholder-management, prioritization>]   # optional, aids recommendation
---

# <Practice Name>

- **Purpose:** <what it achieves in one or two sentences>
- **What it reveals:** <the competencies/signals this surfaces — be specific>
- **When to use:** <the role/seniority/situation that calls for it>
- **Candidate time:** <typical effort> (<how to trim / expand>)
- **Mode fit:**
  - Take-home: <notes>
  - Live remote: <notes>
  - Live onsite: <notes>
- **Steps:**
  1. <step>
  2. <step>
- **Scoring hooks:** <which observable behaviors map to rubric criteria — what evaluators should
  capture verbatim>
- **Pitfalls:** <the non-obvious failure modes — where this format leaks signal, advantages insiders,
  or burns candidate goodwill>

<!--
To add a practice: copy this file, rename to kebab-case (e.g. work-sample-simulation.md), fill it in.
The agents and the `assessment-practices` skill pick it up automatically — no code change.
- Frontmatter is the machine-readable INDEX (used to recommend/filter by mode and candidate time).
- The prose body is the DETAIL the designer leans on — keep `Scoring hooks` and `Pitfalls` rich.
- `slug` MUST equal the filename without `.md`; that's how case designs cite the practice.
-->
