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

<!-- BEGIN nWave-beta-section (managed by nwave-ai; do not edit) -->

## nWave (beta) — How to Work in This Project

Three routes are open to a Request:
- Spine waves (whole-feature default): wave gates, independent review and
  source-blind EXAMINE where applicable; durable authorities. Evolution retains
  lasting facts; integration closes delivered work.
- Host-led nwdes steps: the root runs roles with generated prompts. Roles record
  typed values with kind verbs and close. nwdes builds and
  writes authority/run records; the host submits/retains no role reply.
  Public oracle before code; nwdes launches no model. Details: nw-nwdes skill and nwdes --help.
- Working directly: fastest; no gates, independent review or retained authority,
  so nothing attests the result.

The LLM chooses the route by what survives and the cost of late refusal,
and invokes the applicable waves. The final whole-candidate review and integration happen once per Request; embedded per-slice refinement reviews provide early feedback, not final approval.
Each Request opens with the LLM's working S/M/L assessment and why, which never decides the route.
The LLM revises it as evidence changes and suggests the fastest route that
keeps what must survive, naming what a faster one gives up; the user decides genuine scope and trade-offs.
Working directly remains open when little must survive.
Human WIP limit: 2. Finish open work before starting new work; nWave refuses
nothing by count.
When a review or EXAMINE rejects work, or new work is ready, the Lane flow
of the nw-throughput skill holds what comes next.
Whichever route this Request takes, say which one.

nWave is a spine-driven delivery framework. Wave commands (`/nw-*`) carry the
gates; skills carry on-demand knowledge; agents execute. This section is an
INDEX.

Human authority decides genuine scope/trade-offs.

| User wants... | Load / run |
|---|---|
| Validate a problem is real | `/nw-discover` |
| Compare solution directions | `/nw-diverge` |
| Clarify jobs, journeys, outcomes | `/nw-discuss` |
| Architecture, reuse, boundaries | `/nw-design` |
| Deployment / operational constraints | `/nw-devops` |
| Executable public oracle | `/nw-distill` |
| Dispatch one Request | `/nw-deliver` |
| Fix one observed defect | `/nw-bugfix` |
| Review an artifact or diff | `/nw-review` |
| Reduce a noisy test suite | `/nw-optimize-tests` |
| Explicit mutation probe | `/nw-mutation-test` |
| Resume after an interruption | Read-only: `git worktree list`, then `lanes/<feature>/docs/feature/<feature>/handoff.json` and skill `nw-nwdes` |
| Run several lanes in parallel | skill `nw-swarm` |
| Fuller S/M/L evidence, splitting a Request | skill `nw-auto` |
| Anything else — methodology, routing, "what do I do" | skill `nw-buddy` |

**Batch independent tool calls in one turn (one per turn is a violation); sequence only when one result feeds the next.**

### Asking the User a Question

Fixed shape, every time: **context** -> **recommendation** -> **options** (each
with its consequence/risk) -> one direct question. Real section headers and
bold labels — never a wall of text. User-facing output follows **ASD-STE100**
(Simplified Technical English).

Owner answer pending: independent ready work continues; only dependent work waits. Boundary and durable record: `nw-auto` §4.

### Communication

<!-- GENERATED:communication-rules START — source of truth: nwave_ai.platform.effective_config() (ADR-CFG-001 Slice 2 -- ~/.nwave/config.json + .nwave/config.json); do not hand-edit (docgen renders this region) -->
- Communication verbosity: **standard**
- Commit attribution: **enabled**
<!-- GENERATED:communication-rules END -->

### Privacy — Non-Negotiable

nWave stores workflow data locally and collects no telemetry. Jev, a remote question service, is on by default for supported questions and sends only permitted data classes; refuse it with `--jev unauthorized` or `"jev": "unauthorized"` in `~/.nwave/config.json`. `TYPESAFE_API_KEY` is only Jev's technical prerequisite, not its authorization ([PRIVACY.md](../../PRIVACY.md)). Feedback via GitHub Issues is welcome, never required.

<!-- END nWave-beta-section -->
