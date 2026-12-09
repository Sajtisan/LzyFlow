# ADR-0002: Research questions

**Status:** Accepted
**Date:** 2026-12-08
**Supersedes:** the open research-question list in technical-design §24 (which
remains a catalogue; this ADR selects the assessed set)

## Context

Technical-design §24 lists six candidate research questions and requires that
hypotheses, measurable targets, and the selected comparison be declared before
final testing. The author's priorities (adaptive grouping, low-resource
viability, correct placement, logical naming; ADR-0001) and the
written-thesis-dominates grading weight determine the selection.

## Decision

The thesis is guided by **one primary and one secondary research question**
(Set A, grouping-first):

**Primary.** Under what evidence, confidence, and naming policies can a
local, resource-bounded organizer create, name, and adaptively subdivide
folder groups so that placement is correct, names are recognizable, and the
hierarchy remains stable without fragmentation — trading automatic action
against review?

**Secondary.** Does a learned scorer (frozen encoder + compact trained head)
improve automatic precision at maintained coverage over rule-based and
generic-similarity baselines for these decisions?

Resource use (latency, memory, model size) is a **measured dimension running
through both questions**, not a separate research question. The remaining
§24 catalogue items stay as related-work discussion, not assessed questions.

## Consequences

- Placement, group creation, naming, and uncertainty each need their own
  measurable correctness definition in the corpus and metrics (ADR-0004,
  ADR-0005).
- The study must report the automatic-precision/coverage trade-off curve, not
  a single operating point.
- A negative result on the secondary question (learned scorer not beating
  baselines) is a legitimate thesis outcome; the product default then falls
  back to the measured-best variant.
