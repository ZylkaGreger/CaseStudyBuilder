---
name: assessment-practices
description: The library of hiring-assessment practices (case formats, scoring methods, fairness principles). Use to list, explain, recommend, or ground a case-study design in evidence-backed assessment practice. Extensible — add a practice by dropping a markdown file in practices/.
---

# Assessment practices library

A curated, extensible library of hiring-assessment **practices**, one markdown file per practice in
`practices/`. This skill is the grounding source for the `designer` and `evaluator` agents and a
browsable reference for the hiring team.

## What you can do with it
- **List** the available practices and what each reveals about a candidate.
- **Explain** a practice (purpose, what it reveals, steps, scoring hooks, pitfalls).
- **Recommend** a case format for a situation (role, seniority, competencies to probe, time budget).
- **Ground a design** — every format and scoring method in a `case.md` / `rubric.md` must cite a
  practice that exists here.

## Citation convention (important)
Practices are cited by **slug** — the filename without `.md`. Examples: `work-sample-simulation`,
`behaviorally-anchored-rating-scale`. A case design is "grounded" only if every cited slug resolves to
a `practices/<slug>.md` in this skill. Designs never hardcode the physical path — they cite the slug —
so the library can move without rewriting any design.

## How to add a practice
1. Copy `practices/_TEMPLATE.md` to `practices/<kebab-slug>.md`.
2. Fill the frontmatter (the index) and the prose body (the detail).
3. Done — no code change. The agents and this skill glob `practices/*.md` and pick it up.

## Practice file shape: frontmatter index + prose body
Each practice is YAML frontmatter (machine-readable) followed by a markdown body (the rich detail).

**Frontmatter fields:**
`slug` (== filename) · `name` · `type` (`format` | `scoring` | `principle`) · `source` · `source_url` ·
`modes` (subset of `take-home`/`live-remote`/`live-onsite`; formats only) · `candidate_time_min` /
`candidate_time_max` (minutes of candidate effort; formats only) · `tags` (optional).

`type` meanings: **`format`** = a candidate-facing exercise shape that becomes the case;
**`scoring`** = a method for turning observations into a fair score; **`principle`** = a lens applied
across the whole assessment (no timing).

**Body sections:** `Purpose · What it reveals · When to use · Candidate time · Mode fit (per-mode
notes) · Steps · Scoring hooks · Pitfalls`.

## Recommending practices (use the frontmatter)
To recommend a format for a brief, filter on frontmatter first, then judge fit from the body:
- **Mode** → `modes` contains the brief's mode (take-home / live-remote / live-onsite).
- **Candidate time budget** → `candidate_time_min ≤ budget`. Respect the candidate's time — it is a
  hard constraint, not a nice-to-have.
- **Competencies** → match `tags` + the `What it reveals` prose against the brief's "what we want to
  learn".
A `type: scoring` entry pairs with a format — recommend at least one per design. A `type: principle`
entry is a *stance* applied across the design and the scoring, never a timed exercise.

## Fairness baseline (applies to every recommendation)
- Assess only **job-related** competencies stated in the brief; the same case and rubric for every
  candidate in a round.
- Prefer **structured** over unstructured: predefined questions, anchored scales, independent scoring
  before discussion.
- Scores support a **human decision** — they never make it.

## Sources seeded so far
- **Work-sample & structured-interview research** — Schmidt & Hunter (1998), *The Validity and Utility
  of Selection Methods in Personnel Psychology* — the meta-analysis behind "work samples and structured
  interviews are among the strongest predictors of job performance."
- **Assessment-center tradition** — AT&T Management Progress Study (Douglas Bray) — origin of role-play,
  in-basket, and presentation exercises.
- **Behaviorally Anchored Rating Scales** — Smith & Kendall (1963).
- **Structured hiring practice** — Google re:Work hiring guides (rubrics, independent scoring,
  calibration).
- **Bias Interrupters** — Joan C. Williams, Center for WorkLife Law.
- **Behavioral interviewing / STAR** — Tom Janz; widely adapted.

## Current practices
Grouped by type; cite by slug.

### Case formats (`type: format`)
| Slug | Good for |
|------|----------|
| `work-sample-simulation` | Watching the candidate do a real slice of the actual job |
| `take-home-assignment` | Depth and craft on a bounded problem, on the candidate's own time |
| `live-problem-solving` | Thinking process, collaboration, and reaction to new information |
| `role-play-stakeholder` | Interpersonal judgement: hard conversations, influence, listening |
| `presentation-defense` | Structuring a recommendation and defending it under challenge |
| `reverse-case-critique` | Judgement and standards: critique/improve an existing artifact |
| `data-interpretation-exercise` | Sense-making with imperfect, ambiguous data |
| `inbox-prioritization` | Prioritization and judgement under realistic noise |

### Scoring methods (`type: scoring`)
| Slug | Good for |
|------|----------|
| `behaviorally-anchored-rating-scale` | Anchoring each score level to observable behavior, per competency |
| `evidence-first-scorecard` | Forcing "quote the evidence, then score" — no vibes |
| `independent-then-calibrate` | Independent scores first, calibration discussion second |
| `signal-mapping` | Design-time: mapping every case beat to a target competency |

### Principles (`type: principle`)
| Slug | Good for |
|------|----------|
| `structured-over-unstructured` | Same case, same questions, same rubric for every candidate |
| `bias-interrupters` | Catching common evaluation distortions before they score |
| `candidate-experience` | Respecting candidate time; the case as two-way signal |
