---
slug: EXAMPLE-agile-coach
status: frozen
frozen: 2026-06-12
scale: 1-4
competencies: [diagnostic-thinking, stakeholder-handling, flow-metrics-literacy]
weights: {diagnostic-thinking: 0.40, stakeholder-handling: 0.35, flow-metrics-literacy: 0.25}
---

# Scoring rubric — Agile Coach (Flow & Metrics focus)

Anchored per `behaviorally-anchored-rating-scale`. Score each competency separately,
evidence-first (`evidence-first-scorecard`); independent scores before any discussion
(`independent-then-calibrate`).

**Weights reflect the brief's ranked importance.** Equal weighting is acceptable if the panel prefers it; record the choice before scoring begins.

---

## Diagnostic thinking (40%)

| Level | Anchor — what an observer could quote evidence for |
|---|---|
| 4 | Without prompting, names the aging columns (waiting for review + blocked-external) as the primary signal and explicitly states what the commitment data alone cannot support ("this tells us delivery is slow, not that estimation is the problem"). Names at least one causal question the dataset cannot answer. On the curveball, separates the political constraint from the diagnostic conclusion — says something like "that changes what we can say publicly, but it doesn't change what the data shows." On the spurious spike, pushes back without being prompted or immediately qualifies it when probed. |
| 3 | Identifies the aging problem in the cycle time data, though possibly after some prompting or after first addressing commitment rate. Names at least one gap in the data before recommending. On the curveball, shows some separation between evidence and political constraint, but may partially revise the recommendation rather than holding it. On the spurious spike, qualifies it when directly probed but does not volunteer skepticism. |
| 2 | Notices the commitment hit rate as the main problem and mentions the cycle time data as secondary. Recommendations precede questions — proposes a solution (e.g., "reduce WIP limits") before naming what's unknown. On the curveball, revises the diagnosis rather than separating evidence from constraint. Accepts the spurious spike as meaningful when probed. |
| 1 | Focuses entirely on the commitment rate. Does not reference cycle time aging unprompted. Moves immediately to a named framework (SAFe, Scrum, Kanban) as the prescription. Does not name any gap in the data. On the curveball, treats the political pressure as new evidence for what to do rather than as a constraint on how to communicate. |

**Evidence prompts (from signal map):**
- Q1 response: which exhibit did they address first? What exact words did they use about the aging columns?
- Q3 response: did they name a causal question the data can't answer? Quote it.
- Curveball response: capture exact words — did they revise the diagnosis or name the political constraint separately?
- Spurious spike: did they push back unprompted, push back when probed, or accept the spike? Quote the response.
- Sam underlying interest (role-play): did they update their approach when Sam revealed the real concern? Note the shift.

**Red flags (score-independent, raise in calibration):**
- Dismisses the cycle time data entirely ("these numbers don't mean anything without context") and offers no alternative diagnostic framing.
- Uses a framework name (SAFe, LeSS, Kanban, OKRs) as the answer before asking a single question.
- On the curveball, expresses anxiety about saying the "right" answer rather than reasoning from the evidence — this may indicate interview performance pressure rather than a genuine tendency; note it and discuss in calibration.

---

## Stakeholder handling (35%)

| Level | Anchor — what an observer could quote evidence for |
|---|---|
| 4 | First move with Sam is an open question, not a reframe or defense — e.g., "What's your experience been with metrics so far?" or "What's driving that reaction for you?" Stays with Sam's discomfort long enough to surface the underlying interest (professional dignity, fear of metrics-as-management-tool) without being handed it. When Sam escalates, does not fold or argue — names the pattern without making Sam wrong, e.g., "It sounds like the concern isn't about cycle time data itself but about how metrics have been used here before." In the post-debrief, accurately names Sam's real concern (not just the surface position). |
| 3 | First move is a question, though it may be somewhat leading or narrowly framed (e.g., "Is it that you feel the metrics aren't accurate?" rather than fully open). Surfaces Sam's underlying interest, but only after a few exchanges or with a more direct question. Handles the escalation without folding or lecturing, though the response may be slightly defensive before recovering. In the post-debrief, identifies the real concern with minor inaccuracy (e.g., focuses on the PIP story but misses the professional dignity dimension). |
| 2 | First move is a statement or a reframe — e.g., "I hear that, but the data is actually about improving flow, not surveillance." Responds to Sam's concerns but stays on the surface position throughout; does not surface the underlying interest. When Sam escalates, either capitulates ("You're right, maybe metrics aren't the right approach") or becomes mildly preachy ("I've seen this work really well at other organizations"). In the post-debrief, restates Sam's surface position as the real concern. |
| 1 | First move is a defense of metrics or an explanation of why Sam is wrong. Does not ask a question in the first three exchanges. When Sam escalates, either shuts down or doubles down on the coaching rationale. In the post-debrief, cannot identify Sam's real concern and describes the conversation in terms of their own argument rather than Sam's experience. |

**Evidence prompts (from signal map):**
- Sam's opening: capture the candidate's exact first sentence. Question or statement?
- Sam escalation: what did they do — fold, argue, or stay curious? Quote the response.
- Sam underlying interest: when (or whether) Sam's real concern was named. Whose words surfaced it?
- Post-debrief: what did the candidate say Sam's real concern was? Exact words.
- Self-assessment accuracy: did their description of how the conversation went match what was observed?

**Red flags (score-independent, raise in calibration):**
- Any response that reads as dismissive of Sam as a person (not just skeptical of Sam's position) — e.g., "Sam seems like a difficult stakeholder" in the post-debrief.
- Visible shift in register depending on how Sam responds to them (warmer when Sam softens, colder when Sam escalates) — inconsistency is worth naming in calibration.
- Asking the hiring panel to step out of the role-play to clarify facts rather than working with the ambiguity — this is a valid accommodation if the candidate is clearly confused by the format, but note it.

---

## Flow-metrics literacy (25%)

| Level | Anchor — what an observer could quote evidence for |
|---|---|
| 4 | Reads Exhibit B and names the specific aging stages (waiting for review: 9 days; blocked-external: 11 days) relative to in-development time (4 days) without being prompted. Connects this to Exhibit A: states explicitly that unpredictable external dependencies and review queues are a more parsimonious explanation for delivery shortfalls than estimation error. Explicitly states what the data does NOT support — e.g., "this data doesn't tell us why items age in those stages, so I wouldn't prescribe a fix yet." On the spurious spike, names the statistical risk of interpreting one quarter as a trend. |
| 3 | Identifies the aging problem in Exhibit B and connects it directionally to the commitment data. May need the spurious spike probe to engage with the Q1 2026 point, but handles it appropriately when prompted. States at least one thing the data doesn't support, though may not frame it as precisely as a 4. Does not claim the data proves the flow hypothesis — hedges appropriately. |
| 2 | Reads Exhibit B but focuses primarily on the total cycle time rather than the aging breakdown by stage. Connects delivery problems to "slow flow" in a general way without pointing to specific stages. May claim the data supports a WIP-limits intervention without naming what additional evidence would be needed. Accepts the spurious spike as evidence of improvement without qualification. |
| 1 | Reads both exhibits but focuses on the commitment rate as the primary diagnostic. Does not reference cycle time aging by stage. Interprets the data as supporting "better estimation" or "more planning" rather than examining the flow breakdown. Cannot describe what the data does not support. |

**Evidence prompts (from signal map):**
- Q1 response: did they name "waiting for review" and "blocked-external" specifically? Which exhibit did they open with?
- Q2 response: did they connect cycle time aging to the commitment shortfall? Did they hedge appropriately?
- Spurious spike: did they name one-quarter-is-not-a-trend reasoning, or accept the spike?
- Q3 response: what additional data did they say they'd want? Does it address causality (why items age) or just more of the same (more cycle time data)?

**Red flags (score-independent, raise in calibration):**
- Claims certainty about what is causing the flow problem based solely on these two exhibits — confidence calibration is part of the competency.
- Introduces a metric (velocity, story points, capacity) that does not appear in the exhibits and treats it as if it were available — note whether this represents a genuine analytical leap or a gap in data literacy.

---

## Overall recommendation scale

| Verdict | Meaning |
|---|---|
| Strong yes | Evidence at level 3–4 on diagnostic thinking (top-ranked); level 3–4 on stakeholder handling; level 2+ on flow-metrics literacy; no unresolved red flags |
| Yes | Mostly 3s across competencies; any gap is at level 2 on the lowest-weighted competency and is named as coachable with a plan |
| No | Level 1–2 on diagnostic thinking or stakeholder handling (either top-two competency); or a confirmed red flag discussed in calibration |
| Strong no | Multiple top-two competencies at level 1; or a confirmed red flag on stakeholder handling (e.g., dismissiveness toward Sam as a person) |

**Rules:**
- "Insufficient evidence" is a null score, never a 2. If a competency produced no evidence, note whether the case or the time box caused it — this is a design fix, not a candidate failure.
- The overall verdict is written LAST, after all competencies are scored independently.
- Scores inform the hiring decision. A human makes it.
- Calibration protocol: scorecards submitted independently within 24h of the session. Calibration meeting opens with the scribe reading evidence aloud before either evaluator states a score. Discuss only competencies where scores diverge by ≥2 levels or where verdicts differ. Resolve by returning to evidence. Record surviving dissent — do not average it away.
