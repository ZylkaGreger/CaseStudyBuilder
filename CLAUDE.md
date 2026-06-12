# CLAUDE.md — CaseStudyBuilder

Guidance for Claude Code working in this repo. Keep this current; it's loaded every session.

## What this is
A markdown-native hiring-assessment toolkit, shipped as a **Claude Code plugin**: the repo root *is*
the plugin (`.claude-plugin/plugin.json` + `agents/` + `skills/`). No app, no runtime, no build.
"Logic" lives in agent prompts + skill knowledge; "data" is markdown + YAML frontmatter on the
filesystem. Sibling of [LetPeopleWorkShop](https://github.com/LetPeopleWork/LetPeopleWorkShop) —
same architecture, hiring use case.

**Developing here:** test with `claude --plugin-dir .` (loads this repo as a plugin).

## Architecture in one breath
Document-oriented, ports-and-adapters. **Agents are stateless transformers** over two things: the
**library** (read-only knowledge, bundled in the plugin) and a **`case-studies/<slug>/` folder**
(the user's work-in-progress). Agents never call each other — they compose by reading/writing files
in the shared folder.

## Two path worlds (important)
- **Toolkit files** (bundled in the plugin) are read via **`${CLAUDE_PLUGIN_ROOT}/...`** — e.g.
  `${CLAUDE_PLUGIN_ROOT}/skills/assessment-practices/practices/*.md`, `${CLAUDE_PLUGIN_ROOT}/templates/*.md`.
  Resolves both when installed and under `--plugin-dir`.
- **User content** is **project-relative** (in the user's workspace, not the plugin):
  `case-studies/<slug>/`, `lessons-learned/`. Never read/write user content via `${CLAUDE_PLUGIN_ROOT}`.

## Directory roles
| Path | Role |
|---|---|
| `.claude-plugin/plugin.json` | plugin manifest (no `version` → commit-SHA auto-versioning) |
| `.claude-plugin/marketplace.json` | single-plugin marketplace (source `.`) for direct `/plugin marketplace add` |
| `agents/` | the agents (`designer`, `evaluator`, `debrief`) — driving ports |
| `skills/assessment-practices/` | the practices **library** as a skill |
| `templates/` | `brief`/`case`/`rubric`/`scorecard`/`debrief`/`lesson` scaffolds (schemas) |
| `case-studies/` | user content (gitignored; real cases live in the **user's** workspace) |
| `lessons-learned/` | user content (gitignored; only README committed) |

## Conventions (hold these)
- **Cite practices by slug**, never by path — `work-sample-simulation`, not a file path. A design is
  grounded only if every cited slug resolves to a practice in the `assessment-practices` skill.
- **Grounded, never generic** — every format/scoring method traces to a real practice; if none fits,
  flag a library gap. Don't invent un-backed practices.
- **Status lifecycle** on a brief: `draft → designed → in-use → run → retired`. Designer advances
  `draft→designed`, debrief advances to `run`; the hiring team owns `in-use`/`retired`.
- **Rubrics freeze before the first candidate**; mid-round edits invalidate comparison. Changes go
  to the NEXT round via lessons-learned.
- **Frontmatter is the index, prose is the detail.**
- **Candidate-facing vs. internal is sacred** — `case.md` separates the candidate pack (between the
  `CANDIDATE PACK` markers, sanitized) from the interviewer guide. The sanitization map records what
  was changed from the raw challenge.
- **Fairness is structural, not aspirational** — job-related competencies only (max 5), BARS anchors
  on behavior not demeanor, evidence-before-score, independent-then-calibrate, no protected-attribute
  inference ever. Scores support a human decision; they never make it.
- **Assistant, not autopilot.** Propose; the hiring team decides.

## Schemas (quick reference)
- **Practice** — fm: `slug,name,type(format|scoring|principle),source,source_url,modes,candidate_time_min/max,tags`; body: Purpose · What it reveals · When to use · Candidate time · Mode fit · Steps · Scoring hooks · Pitfalls. Template: `skills/assessment-practices/practices/_TEMPLATE.md`.
- **Brief** — fm: `slug,status,created,role,seniority,mode,candidate_time_max,candidates_expected`; body: role, ranked competencies, raw challenge, what good thinking looks like, constraints, logistics. Template: `templates/brief.md`.
- **Case** — fm: `slug,status,designed,format,scoring,competencies,candidate_time_total,grounding,lessons_applied`; body: design stance, candidate pack, interviewer guide (sanitization map, scripted elements, signal map, what-good-looks-like), pilot check, grounding check. Template: `templates/case.md`.
- **Rubric / Scorecard / Debrief / Lesson** — `templates/{rubric,scorecard,debrief,lesson}.md`.

## Extending
- **Add a practice:** copy `skills/assessment-practices/practices/_TEMPLATE.md` → `<slug>.md`, fill
  frontmatter + body. No code change.
- **Add an agent:** drop a file in `agents/`. It composes via the `case-studies/<slug>/` folder;
  reference bundled toolkit files via `${CLAUDE_PLUGIN_ROOT}`.
