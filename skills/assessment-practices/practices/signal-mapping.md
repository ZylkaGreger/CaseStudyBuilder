---
slug: signal-mapping
name: Signal Mapping
type: scoring
source: other
source_url: https://rework.withgoogle.com/
tags: [case-design, coverage, competency-mapping, design-time]
---

# Signal Mapping

- **Purpose:** At design time, map every beat of the case (each task, question, planted ambiguity,
  curveball) to the competency it is supposed to surface — and every competency in the brief to at
  least one beat that surfaces it.
- **What it reveals:** Design gaps before they cost a candidate slot: competencies the case never
  actually probes, and case beats that produce no scoreable signal (entertainment, not assessment).
- **When to use:** Every case design, before it's frozen. The designer agent emits a signal map as a
  mandatory section of `case.md`; the round debrief checks predicted signal against what evaluators
  actually captured.
- **Steps:**
  1. List the brief's competencies down one axis, the case's beats across the other.
  2. For each beat, name the competency it probes and the observable behavior that would count as
     evidence ("the curveball at minute 40 probes Adaptability — evidence: revises vs. defends").
  3. Check row coverage: a competency with no beat → add a beat or cut the competency from the
     rubric (don't score what you don't probe).
  4. Check column utility: a beat probing nothing → cut it; candidate time is precious.
  5. Check redundancy: the most important competency should have ≥2 independent beats (one
     observation is an anecdote).
- **Scoring hooks:** The map becomes the evaluator's capture sheet — interviewers know in advance
  WHICH moments to capture verbatim, instead of transcribing everything and hoping.
- **Pitfalls:** Many-to-many mush ("every beat probes everything" = the map is decorative);
  competencies kept in the rubric "because the brief listed them" with no probing beat; treating the
  map as fixed truth in the debrief — when evaluators consistently capture different signal than
  predicted, the map (or the case) needs fixing.
